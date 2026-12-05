# superagent-platform 五问审计（full 级，2026-12-04，只审不改）

> 审计对象：`superagent-platform`（TypeScript Trigger 评估/抢占调度平台，Fastify + SQLite + Router/Executor/Watchdog 三件套）。
> 基线 HEAD：`a28665b91394`（开工）→ 审计过程中外部 push 到 `ef4ef3515449`（`fix(router): tokenBudget 截断后剩余 Trigger 留在 pending`），见 §0.3。
> 工作目录名含字面反斜杠，Node ESM 无法解析 → 所有 TS 探针在 /tmp 拷贝副本上跑（§0.2），不复用本仓 `node_modules`。
> 纪律：只审不改（源码/数据/配置零改动）；探针 ≤50MB 用完即删；未起真服务占端口（Fastify `inject` 内存路由）；每命令 `nice -n 10 timeout`。

## 0. 取证与基线（先测量）

### 0.1 资源与仓库状态
```text
$ python3 scripts/resource-guard.py --check ; echo EXIT=$?
EXIT=0
$ python3 scripts/resource-guard.py --check --once --json
{"ok":"ok","level":"ok","metrics":{"cpu_temp_c":78.75,"fan_rpms":[],"gpu_mem_free_pct":64.21,"mem_avail_pct":18.3,"mem_avail_bytes":2938425344,"load1":0.18,"disks":{"path":"/","total_gb":612.1,"avail_gb":20.54,"used_pct":95.62}}}
$ df -h /home | tail -1
/dev/nvme1n1p5 613G 586G 21G 97% /
$ git -C superagent-platform rev-parse --short=12 HEAD  → a28665b91394（开工）
$ git -C superagent-platform status --porcelain
?? eval/__pycache__/      ← pytest 运行时字节码（审计副作用）
?? tests/__pycache__/
```
<!-- 来源: python3 scripts/resource-guard.py --check 与 --once --json 实测输出；df -h /home；git 命令实测 -->

### 0.2 干净副本重跑（绕开反斜杠路径的 Node ESM 解析缺陷）
```text
# 本仓路径下（失败，可复现）
$ npx vitest run
sh: 1: vitest: not found ; npm warn run-script Path contains delimiter (":")
$ ./node_modules/.bin/vitest run
TypeError [ERR_INVALID_MODULE_SPECIFIER]: Invalid module "/home/liuzewen/F:%5Cdeepseek/superagent-platform/node_modules/vitest/vitest.mjs" must not include encoded "/" or "\" characters
$ npx tsc --noEmit   → TSC_EXIT=1（只打 help 文本）
$ npx tsc --noEmit -p tsconfig.tests.json
error TS18003: No inputs were found in config file '/home/liuzewen/F:/deepseek/superagent-platform/tsconfig.tests.json'

# /tmp/sapfq-vt 干净副本（src+tests+dist+tsconfigs，node_modules 用 `cp -al` 硬链接，du 94M）
$ ./node_modules/.bin/vitest run
Test Files 2 passed (2)
Tests 15 passed (15)
Duration 1.21s
$ npx tsc --noEmit                       TSC_CLEAN_EXIT=0
$ npx tsc --noEmit -p tsconfig.tests.json   TSC_TESTS_CLEAN_EXIT=0

# 本仓内 Python 侧（与路径无关，可跑）
$ nice -n 10 timeout 120 python3 eval/run_cases.py
20/20 cases passed
wall=4.79 s user=1.45 sys=1.13 maxrss=50688 KB            EVAL_EXIT=0
$ python3 -m pytest -q
4 passed in 1.55s                                           PYTEST_EXIT=0
```
<!-- 来源: 上述命令原始输出；`make eval` 自带 skip 分支（Makefile 检测 chr(92) 就跳过 vitest），说明作者已知该缺陷 -->

### 0.3 外部改动记录（不还原）
审计中途 HEAD 从 `a28665b91394` → `ef4ef3515449`（2026-12-05 01:28:03 -0800）。`git diff a28665b..HEAD` = 3 文件 23+/6-：`src/core/router.ts` 引入 `let leftover: Trigger[] = []`，`thread.pending = thread.pending.slice(budget)` 改为 leftover 回填、末尾 `thread.pending = leftover`（原 :206 无条件 `= []` 会静默丢弃 12→5 时剩下的 7 个 Trigger）；`tests/router.test.ts` +1 例；README 范围声明改写。审计探针跑的是 **a28665b 的 dist**，tokenBudget 截断后 pending 行为只对旧 HEAD 成立（下文已逐处标注）。
<!-- 来源: git rev-parse / git log -1 / git diff --stat 实测；未还原（硬约束：外部改动只记录 diff+sha+mtime） -->

## 1. 性能 ×100

### 基线（本轮全部在 /tmp 副本上跑，dist 与 src 同步）
```text
$ /usr/bin/time -f 'wall=%e s user=%U sys=%S maxrss=%M KB' python3 eval/run_cases.py
20/20 cases passed
wall=4.79 s user=1.45 sys=1.13 maxrss=50688 KB
$ /usr/bin/time -f 'wall=%e s' node -e ""   ×20
wall=1.22 s   → 进程启动 ≈61 ms/次
$ rsync -a --delete dist/ /tmp/sapfq2/dist-case/
rsync_1x wall=0.17 s            （run_cases.py 每条 expr case 都做一次，共 20 次）
$ node bench2.mjs   (100k Trigger，submit/evaluate 拆开并预热，三组中位数)
submit_ms 337.2 / 291.3 / 302.6
evaluate_ms 19 / 48.1 / 28.5
batch:100000  → 合并 100k 约 0.3 s ≈ 300 ns/Trigger；单次 evaluateDue 约 20–50 ms
$ node bench3.mjs   （空闲泵成本）
threads=2000_evals=2000 med_like_ms 0.03
threads=5000_evals=5000 med_like_ms 0.371
```
<!-- 来源: 上述命令与 bench2.mjs/bench3.mjs 原始输出；bench1（merge_1000 8.1ms → merge_100000 496.5ms）因重复调用 evaluateDue 造成 O(n²) 测量假象，已作废不采用 -->

### 真实可达倍数与瓶颈
- **eval 套件墙钟 4.79 s**：其中 ≈1.2 s 是 20 次 Node 进程启动，≈0.85 s 是每 case 的 rsync 拷贝（折半计 0.17×5）。改成「一次启动 + 单进程内跑 20 条」可把这两个固定成本压掉，**实测上限 ≈ 2.5–3×**；再往上需要并发（每进程再起一次 61 ms）。`eval/run_cases.py` 的每-case `rsync` 是主要可省项。
- **Router 合并路径**：300 ns/Trigger（100k 批 0.3 s），单次 evaluateDue 20–50 ms。瓶颈不在合并（`src/core/router.ts:178-210` 是线性数组操作），而在 `evaluateDue` 每 500 ms 扫全部 threads + 全部 evals（`src/index.ts:189-204`；`src/core/router.ts:123-141`）。5000 线程空转泵 0.371 ms/次，10 万线程时线性放大到 ≈7.4 ms/次，**这是 O(threads) 的空转成本，不是 O(evals)**。
- **×100 的判据**：本机没有 100 倍空间。真实可达 **2.5–3×**（eval 套件）与 **O(n)→O(活跃) 的常数级**（泵），剩余瓶颈在「每个 case 一个 Node 进程」与「全量扫描 + 进程内 Map 只增不删」。写 100 倍就是造假（通用约束 1）。

## 2. 删掉一半代码，保留功能

### 功能面证据（先证明没少）
```text
$ (干净副本) ./node_modules/.bin/vitest run   → Test Files 2 passed (2) / Tests 15 passed (15)
$ python3 eval/run_cases.py                    → 20/20 cases passed
$ python3 -m pytest -q                         → 4 passed in 1.55s
```
<!-- 来源: §0.2 原始输出 -->

### 前后行数
```text
$ wc -l src/**/*.ts eval/run_cases.py tests/*.py tests/*.ts
  2711 total   （src 单列 2249 + tests 319 + eval 160；后续重取一次为 2728 total，差异来自 tests 新增 1 例与 dist 复算口径）
$ wc -l dist/*/*.js src/*/*.ts
  3479 total
```
<!-- 来源: wc -l 原始输出 -->

### 可删清单（按类，均给调用者判据）
1. **死配置**（声明 + 赋值，零消费分支）：
   - `humanSlot`：`src/core/types.ts` 声明、`src/index.ts:63` 赋 true、`src/executor/executor.ts:101-120` 从未读取。实测 `human_slot_starts_ms [{n1,t=1},{h1,t=303}]`——maxConcurrent=1 且 worker 忙时人消息仍排队 303 ms，配置无效。
   - `retryBackoffMs`：`src/executor/executor.ts:23` 声明，零读取。
   - `schedulingMode`：`src/core/types.ts:225`，只进 `src/index.ts:172` 日志；实测三种模式 batch 全 =3（no-merge 未实现）。
   - `computePriority`：`src/core/types.ts:312-316`，全仓 0 调用（Router 用自己的 `preemptionScore`，`src/core/router.ts:414-419`）。**保留**：`eval/cases.jsonl` SA-02 与 tests 依赖它作为行为契约。
2. **死方法**：`getSetting`/`setSetting`（`src/store/db.ts:175-185`）、`getRecentEvals`（`:202-206`）、`getCount` — grep 全仓零调用。约 35+19 行 = 54 行。
3. **语义死分支**：`src/core/router.ts:160` 的 `budget === Infinity` 不可达（`PolicySchema` 用 `int().positive()`，实测 `tokenBudget_Infinity_parse=false`、`_2_5_parse=false`、`_0_parse=false`）。
4. **看不见的死循环体**：`src/core/router.ts:130-134` 的「恢复中断 Ticket」for 循环**只有注释无语句**。
5. **过度抽象/冗余**：`src/store/db.ts` 五张表中 assignments 与 tickets 字段高度重叠（tickets 已有 status/priority/contextUsed/contextBudget/watchdog 双列，assignments 再存一遍 worker/status/watchdog）；`src/monitor/dashboard.ts:99-115` 手写 innerHTML 模板——这是「更优雅」不是「可删功能」，不计入。

**裁决：不采纳「删一半」**。可删证据集（死配置 4 项 + 死方法 3 个 + 死分支 1 处 + 空循环 1 处 + 表重叠）合计约 **70–80 行**（`src/store/db.ts:152-186` 35 行 + `:188-206` 19 行 + `src/core/types.ts:312-316` 5 行 + `src/executor/executor.ts:19-23` 5 行 + `src/core/router.ts:130-134` 4 行 + schedulingMode 分支若干），占 2711 行的 **≈2.7%**，距离 50% 差一个数量级。要凑到 50% 只能删功能（dashboard / 缓存层 / tests）——违反通用约束 2，作废。「删一半」= 做不到。

## 3. 边界与漏洞（六类枚举）

### 输入域
- **空轨迹**：`evaluate({states:[]})` → `TypeError: Cannot read properties of undefined (reading 'progressScore')`（`src/watchdog/semantics.ts:72` 取 `states[length-1]`、`:91` 直接读字段）。**真漏洞 A**。复现：`node p1.mjs`（/tmp 副本）。作者已知：`eval/cases.jsonl` SA-20 把「空 states 必须抛 TypeError」固化成题——它被当成契约，但在生产路径上被触发（见失败注入类）。
- **payload 体积**：1 MB payload → `413`（Fastify 默认 `bodyLimit` 1MiB 兜住）。实测 `payload_1MB_status 413`、`thread_pending_after null`。**非漏洞**（判据：服务端先于业务层拒绝）。
- **非法 gate**：`POST /api/triggers` 无论客户端传什么一律 `admissible:true, fastPath:true`（`src/api/server.ts:52-58`）——客户端传 `fastPath:false` 无效。**契约漂移**（非崩溃），记录不修。
- **tokenBudget 小数**：`PolicySchema` 拒绝（`_2_5_parse=false`），config 文件里写 `2.5` 会整体回落默认值（`src/config/config.ts:41-48` 只 warn），用户期望的 2.5 静默变成 50。**配置静默失配**，记录不修。

### 并发
- **REQUEUES 上限失效**：`RequeueTracker` 按 **evalId** 计数（`src/core/router.ts:34-43`），而 `handleExpired` 每轮生成 **新 evalId** 再 `record`（`:359-385`）。实测 `rounds_with_started_eval: 6`——policy.requeues=2 时 6 轮全部重新启动 Eval，永远从 0 开始，**反复超时的线程可无限循环**。**真漏洞 B**（最严重：资源泄漏 + 饥饿）。复现 `node p1.mjs`。（p1 在 a28665b 的 dist 上跑；旧代码 budget 截断后 `pending=[]` 所以每轮需重新 submitTrigger，ef4ef35 后 leftover 留在 pending，同一条 thread 无需再 submit 即触发同循环——机制不变。）
- **抢占不生效于生产路径**：`preempt()` 只在 `tests/router.test.ts:110` 被调用，`src/index.ts:189-204` 的 500 ms 循环从不抢占（grep `preempt(` src 内 0 命中，tests 1 命中）。**机制二（抢占调度）整体未接线**。
- **schedulingMode 三态未实现**：`no-merge`/`merge-with-priority` 实测与 `merge-pending` 同 `batch:3`。
- **人消息不优先**：见 §2 死配置 humanSlot（303 ms 实测）。
- **Map 只增不删**：`retained {threads:2000, evals:2000, rss_delta_mb:3.6}`——2000 thread/2000 eval 常驻 3.6 MB，Router 的 threads/evals/tickets 与 `Executor.completed` 四个 Map 无 TTL/GC；空闲泵 5000 线程 0.371 ms/次随线程数线性增长。

### 失败注入
- **空轨迹经 Executor**：runner 合法返回 `trajectory` 缺省时 `src/executor/executor.ts:164` 传 `[]` → 空轨迹 TypeError → `ticket.failed` / `Cannot read properties of undefined (reading 'progressScore')`。**真漏洞 C**：Worker 少给一个字段就把「跑完的 Ticket」打成 failed。复现 `node p3.mjs`：
  ```text
  no_traj_event "ticket.failed"
  no_traj_error "Cannot read properties of undefined (reading 'progressScore')"
  ```
- **后台 abort 语义错**：`maxBackendRunMs` 到点 `controller.abort()` 后 catch 落为 `{type:"ticket.failed", status:"failed", error:"AbortError"}`（`src/executor/executor.ts:195-204`），不是 `expired`——超时与真失败在落库/告警上不可区分。
- **PUT /api/config 的 watchdog 不传播**：复刻 `src/index.ts:154-156` 的 `setPolicy` 闭包（只设 `policy` 与 `router.setPolicy(p)`，缺 `watchdog.setPolicy`）：`put_ok_status 200`、`get_watchdog_after_put {form:"agentic",enabled:false}` 但 `watchdog_live_policy_form "stepwise"`、`supervise_returns "STALLED"`。**真漏洞 D**：关掉监督后仍在判 STALLED，且 `GET /api/watchdog` 报的 enabled 与实际不符（`src/index.ts:155` vs `:139-143`）。
- **`offTrack` 统计恒 0**：`getStats` 先判 `verdict==='STALLED'` 再判 `extended==='off-track'`（`src/watchdog/watchdog.ts:93-95`），而 off-track 的记录 verdict 也是 STALLED → 实测 `wd_stats {total:2,stalled:2,advanced:0,offTrack:0}`，`offtrack_verdict "STALLED/off-track"`。**真漏洞 E**。
- **404 语义缺失**：`GET /api/threads/nope` → `missing_thread_status 200` + `{error:"not_found"}`（`src/api/server.ts:86`、`:120`）。监控系统会把「不存在」读成「健康空响应」。

### 资源上限
- **contextWindowBudget 从不强制**：`contextWindowBudget`/`contextBudget` 全仓只出现在声明（`src/core/types.ts:232-233`）、赋值（`src/core/router.ts:402`）、落库（`src/store/db.ts`）、展示（`src/monitor/dashboard.ts:114`）、回写（`src/executor/executor.ts:177`）。实测 `context_budget_50000_of_10000 {type:"ticket.completed",used:50000,budget:10000}`——Ticket 用 5 倍预算仍 completed。**真漏洞 F**。
- **tokenBudget 单位混用**：`src/core/router.ts:160-166` 把 `tokenBudget` 当 **Trigger 条数**截断；`WorkerState.context.tokensUsed += 100/步` 是 **token 数**；同名不同义，SA 与 tests 都用「≤5 条 Trigger」验证。实测 `tokenBudget2_batch {batch:2, remaining:0}`（旧 HEAD）。
- **Threads/evals 无限保留**（同并发类第 5 条）。

### 时序
- **Recovery for 循环空体**（`src/core/router.ts:130-134`）——注释承诺「恢复中断的 Ticket」，实际 0 语句；进程重启后中断 Ticket 永不恢复。**真漏洞 G**。
- **无 shutdown 钩子**：`src/index.ts:206-219` 只 `app.listen` 回调，SIGTERM 时 db 不 close、`setInterval` 不 clear。
- **pump 无背压**：`src/executor/executor.ts:113-120` 只判 idle worker + queue.length，队列可无限增长。

### 权限
- **全 API 无鉴权**：`src/api/server.ts` 无任何 auth 中间件（grep `auth|token|apikey` 0 命中），`0.0.0.0:3081` 监听（`src/index.ts:168`）；`PUT /api/config` 任意人可改调参、`POST /api/triggers` 任意人注入任务。同网段任何人可改调度策略。**判为设计缺口（单机 demo 级），不修。**
- **dashboard innerHTML 注入**：`src/monitor/dashboard.ts:99-115` 用模板字符串直接插值 `t.key`/`t.threadKey`，`GET /api/threads` 实测原样返回 `<img src=x onerror=alert(1)>`（`api_returns_raw_key true`，`node p7.mjs`）。dashboard 路由在 `src/index.ts:116` 组装，渲染函数零转义 + `innerHTML` 赋值 → **存储型 XSS**。判据：API 原样返回 + 零转义 + innerHTML 三处同时成立；未跑浏览器 DOM 执行验证，标「静态+API 双证」。

## 4. 无限时间重审方案

- **最贵的决定**：把「调度语义（合并/抢占/预算/超时/恢复）」与「执行器」写成**两套各自记账的状态**——Router 持有 threads/evals/tickets 内联 Map，Executor 持有 `completed` Map，SQLite 再落一遍（tickets + assignments 双表）。同一状态三处写、四处读，导致：超时/失败/占用三类判定散落（`src/executor/executor.ts:164-204`、`src/core/router.ts:359-385`、`src/index.ts:66-97`）、恢复路径写成空循环、`offTrack` 统计错、Token 单位混用。**迁移成本**：Ticket 作为唯一聚合根（状态机 + 结果 + 审计列），Executor 只发事件、Router/SQLite 只投影，约 **2–3 天** 改 4 文件（`src/core/router.ts`/`src/executor/executor.ts`/`src/store/db.ts`/`src/index.ts`），代价是 15 个既有测试要改断言（tests 目前按内部 Map 直接断言）。**回滚点**：`ef4ef3515449` / `a28665b91394` 都可回退；DB 加列可空删除即可，删列需重建表（回滚成本中等）。
- **其他该改**：①恢复循环必须真实现（否则重启即丢在途）；②`contextWindowBudget` 要么删要么强制；③鉴权层（哪怕一个静态 token）。
- **只是更优雅**：`schedulingMode` 三态、`humanSlot` 参数化、dashboard 换框架——不值得单独迁移，随聚合根重构顺手删/补。
- 与第 1/2 条交叉：聚合根重构会让「删死代码」自然发生，**不会让 ×100 结论失效**——性能瓶颈在 Node 进程启动与全量扫描，与状态聚合无关。

## 5. 顶级工程师打磨（只列有判据的差距）

| 维度 | 现状证据 | 改法 | 验证 |
|---|---|---|---|
| 可测试性 | 本仓路径下 vitest/tsc 全部 `ERR_INVALID_MODULE_SPECIFIER`（§0.2）；`make eval` 自带跳过分支 | 文档写明 `make eval` 只覆盖 Python 侧；CI 在 Linux runner 跑 TS | 干净副本 `./node_modules/.bin/vitest run` 15/15 绿 |
| 错误处理 | 空轨迹 TypeError 打穿到 `ticket.failed`（漏洞 C）；abort 落 failed；404 返 200 | ①`evaluate` 空 states 显式返回 `STALLED/insufficient-data`；②abort 单独 `timed-out` 状态；③不存在返 404 | 新增 3 条断言；`run_cases.py` +3 case |
| 命名与边界 | `tokenBudget`（条数）vs `context.tokensUsed`（token 数）同名不同义；`humanSlot` 死参数 | 重命名 `maxTriggersPerEval`；删死参数 | tests 全绿 + `grep -w tokenBudget` 只剩 1 处 |
| 依赖与配置 | `PolicySchema` 拒绝非法值后**静默回落默认**（`src/config/config.ts:41-48` 只 warn） | 启动时 fail-closed：非法配置直接 exit 1 | 造一个 `tokenBudget:2.5` 的 config，期望进程 exit 1 |
| 文档与复现 | `README.md:3` 写 "Express + dashboard on :3081"，`README.md:134` 写 "Fastify REST"——同一 README 自相矛盾；README 说 14/14，实测 15/15 | 统一为 Fastify；测试数改成实测值 | `grep -n "Express" README.md` 0 命中；README 数字与 vitest 输出一致 |
| CI | `ci.yml` 跑 `tsc --noEmit` + vitest；`pr-checks.yml` 只 `compileall + pytest`（Python 侧），**PR 门不覆盖 TS 测试** | pr-checks 增加 TS job（或 ci.yml 加 `pull_request` 触发） | 造一个破坏 router 的 PR，期望 pr-checks 红 |

## 6. 待办 / 未做

- **未修任何漏洞**（只审不改是本轮硬约束）：A–G 共 7 条真漏洞全部只给复现与 `path:line`。
- **未做 DOM 级 XSS 验证**：dashboard 渲染函数未在浏览器执行，只有「API 原样返回 + 零转义 + innerHTML」三处静态证据。
- **未做真实压测**（100 万 Trigger / 多 Worker 并发）：100k 批 0.3 s 是本机单进程上限，未测 10 万线程以上的泵放大（bench3 只到 5000）。
- **未复测 ef4ef35 之后的行为**（tokenBudget leftover 修复）：p1/p3/p4 的 dist 是 a28665b 的构建产物，报告中已逐处标注。
- **未跑 fake timer 化**：`tests/watchdog.test.ts` 的 slow 假阳性用例用真实计时，存在 flaky 风险。
- **未验证 SQL 注入面**：`src/store/db.ts` 每个 SQL 都带 `?` 且 grep `+ "` 拼接 0 命中，但未做注入用例。

**一句话总结**：最值得先做的一件事是**把 REQUEUES 从「按 evalId 计数」改成「按 threadKey 累计」**（漏洞 B）——它让「反复超时」从有限重试退化成无限循环，是本项目唯一会自己把自己拖死的缺陷，改动一行判据（`src/core/router.ts:34-43` + `:359-385` 传 threadKey），成本最低、收益最大。
