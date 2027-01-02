# superagent-platform 五问审计（第二遍，2026-12-05，只审不改）

> 对象：`superagent-platform`（TS：Router 批处理合并 + Executor 并发 + Watchdog 监督 + Fastify + SQLite）。
> 基线：HEAD `47b2174`（已含 `ef4ef35` tokenBudget leftover 修复与 12-04 报告）；本报告数字全部本轮重跑，不复用 12-04 的 `a28665b` dist。
> 前序：`notes/five-questions-2026-12-04.md`（182 行，漏洞 A–G）。本轮 = 第二遍：复验前序、找新缺陷、纠正一条误判；新缺陷标 `NEW-n`。
> 方法：源码只读；TS 探针在 `/tmp/fq-sap` 干净副本（`rsync` + `cp -al node_modules`）重建 `dist` 后跑（本仓路径含反斜杠，Node ESM 直接失败）；未改源码/未提交/未登记；跑前 `python3 scripts/resource-guard.py --check` → `GUARD_EXIT=0`。

## 0. 基线与取证

| 项 | 命令 | 结果 |
|---|---|---|
| vitest | 副本 `./node_modules/.bin/vitest run` | 2 files / **15 tests passed**，2.78 s（总 4.90 s） |
| 本仓内 vitest | `./node_modules/.bin/vitest run` | **exit 1**，`ERR_INVALID_MODULE_SPECIFIER`（反斜杠根，同 12-04 §0.2） |
| tsc 源码 | `npx tsc --noEmit` | exit 0，11.37 s |
| tsc 测试 | `npx tsc --noEmit -p tsconfig.tests.json` | exit 0，12.10 s |
| 构建 | `npx tsc` | exit 0，13.59 s |
| 验收题 | `python3 eval/run_cases.py` | **20/20**，6.60 s |
| 题库反证 | `python3 eval/run_cases.py --selftest` | 19/20（SA-01 变红）→ 题库会红，非装饰 |
| 仓库卫生 | `python3 -m pytest -q` | 4 passed，1.27 s |
| 启动/CLI | `node dist/index.js --help` | **exit 1，0.07 s**，`Error: Could not locate the bindings file`（NEW-7：better-sqlite3 11.10.0 无 Node v24 / ABI node-v137 原生绑定；`data/` 为空目录） |

## 1. 性能 ×100

基线（/tmp 副本，Node v24.20.0，`dist` 由当前 src 重建）：

- `submitTrigger` 40,000 条 = **339.1 ms → 117,968 条/s**；200 线程×200 Trigger 一次合并 = 200 Eval / **5.03 ms**；单批 5,000 条 = 1.61 ms。
- 空转泵随**历史 Eval 数**线性增长：1k=**0.021 ms** / 50k=**5.49 ms** / 100k=**7.36 ms** / 400k=**32.27 ms**（max 57.11），占 500 ms tick **6.45%**，heap **520.3 MB**（≈1.3 KB/Eval）。
- 固定 4 个线程、10k 历史 Eval：泵 **0.098 ms** → 成本由历史 Eval 决定，不只是活跃线程（12-04 只测到 5,000 线程，未做此分离）。
- 增量式（一事件一泵）：2k=**105 ms** / 10k=**1305 ms** / 20k=**15117 ms**，单 Eval 52.5→755.9 µs，**O(N²)**——突发流量下每 tick 都扫全史。
- Executor 出队 `Array.shift`：20k 队列 **37.5 ms**（1.88 µs/op，二次）。
- Watchdog 单次判定 0.37 µs（2.7M/s，不是瓶颈）；API `GET /api/health` p50 **0.153 ms**、`POST /api/triggers` **4,001/s**（Fastify `inject`，无网络）。

瓶颈 `path:line`：`src/core/router.ts:123-141` 每 tick 遍历全部 evals；`src/index.ts:189` `setInterval(…, 500)` 决定端到端调度延迟中位 ≈250 ms；`src/executor/executor.ts:116` `queue.shift()`。
**裁决：不采纳 100×**。真实可得 = 泵路径 32.27 ms→≈0.01 ms（>3000×，仅在 400k 历史这一条路径）；端到端吞吐已 O(1)（118k/s），剩余瓶颈是 Node 进程启动（≈61 ms）与 500 ms 轮询，二者都到不了 100×。

## 2. 删掉一半代码，保留功能

功能面证据：副本 vitest **15/15** + `eval/run_cases.py` **20/20** + pytest **4 passed**（均在上表，未放宽任何断言）。
行数（`wc -l` 实测）：`src/**/*.ts` **2249**（其中注释 399、空行 241、有效代码 1609，注释占 17.7%）；tests 249；eval 160。

可删清单（每项均 grep 全仓确认零消费）：

1. 死字段：`recentEvalDurations`（`src/core/router.ts:62,78`，注释称「最近 100 次」但全仓无写入点）；`humanSlot`（`src/executor/executor.ts:19` 声明、`src/index.ts:63` 赋 true、执行器从不读取）；`retryBackoffMs`（`src/executor/executor.ts:23`，零读取）。
2. 死方法：`getSetting`/`setSetting`（`src/store/db.ts:175-185`）、`getRecentEvals`（`src/store/db.ts:202-206`）、`getRecords`（`src/watchdog/watchdog.ts:80-82`）——grep 全仓各 1 次命中（仅定义）。
3. 语义死分支/空体：`src/core/router.ts:160` `budget === Infinity` 不可达（`PolicySchema` 为 `int().positive()`，实测 `tokenBudget:0/2.5` 均 400）；`src/core/router.ts:130-134`「恢复中断的 Ticket」for 循环**只有注释、0 语句**。
4. 空目录：`scripts/`、`docs/`（0 文件，仍被 README 架构图引用）。
5. `computePriority`（`src/core/types.ts:312-316`）src 内 0 调用，但 `eval/cases.jsonl` SA-02 与测试把它当契约 → **保留**。

合计约 **30–80 行**，占 2249 行的 **1.3–3.6%**。距「一半」= 1125 行差一个数量级；要凑到 50% 只能删 dashboard/测试/错误处理，违反通用约束 2。**裁决：不采纳（做不到）**。

## 3. 边界条件与逻辑漏洞（六类枚举）

**输入域**
- `NEW-1`（P0，最严重）**`requeues` 触顶即死锁**：`requeues:0` 下提交→`evaluateDue`→`markAllExpired` 后 `{status:"evaluating", evaluating:true, pending:0, decision:"unavailable"}`；再提交新 Trigger，`startedAfterNewTrigger=0`、`pending=1` 永久滞留（thread 再也拿不到 Eval）。根因 `src/core/router.ts:360-368` 上限分支只落 decision + emit 就 `return`，不清 `thread.evaluating`、不回填 pending；而 `start()` 与 `evaluateDue` 都在 `thread.evaluating` 为真时直接跳过（`:155`、`:138`）。
- `NEW-2`（P1）**tokenBudget=0 活锁**：程序化 `{tokenBudget:0}` 时 `toProcess = slice(0,0)`、`strongest=undefined`，每 tick 记一次 `ignore` 且 pending 永不消费（实测 `started=0, pending=1`）。API/Schema 拒 0（400），故仅程序化可达（`src/core/router.ts:160-166`）。
- 复验（12-04 A）**空轨迹 TypeError**：`watchdog.supervise('t','a',[])` → `TypeError: Cannot read properties of undefined (reading 'progressScore')`（`src/watchdog/semantics.ts:72,91`）；`src/executor/executor.ts:164` 的 `trajectory ?? []` 让它进生产路径。
- 复验（12-04）**gate 字段客户端无效**：`POST /api/triggers` 硬写 `admissible:true/fastPath:true`（`src/api/server.ts:52-58`），契约漂移、非崩溃。

**并发 / 状态机**
- 复验（12-04 B）**REQUEUES 计数永不超限**：`RequeueTracker` 以 **evalId** 为键（`src/core/router.ts:30-44`），`handleExpired` 每轮生成新 evalId，`requeues:2` 时 6 轮全部重启（12-04 实测）。与 NEW-1 同根：上限分支与重排分支**各错一半**。
- `NEW-3`（P1）**热加载 requeues 静默失效**：`router.setPolicy` 只换 `this.policy`（`src/core/router.ts:333-335`），`RequeueTracker` 在构造期固定（`:85` `new RequeueTracker(policy.requeues)`）→ 实测 `configured:5 / trackerMax:2`。
- 复验 **Map 无 GC**：threads/evals/tickets/`Executor.completed` 四张 Map 无 TTL；400k Eval 常驻 heap 520.3 MB。

**失败注入 / 恢复**
- `NEW-4`（P0）**STALLED 恢复是空操作**：runner 返回 3 点零增量轨迹 → ticket `expired`；`router.resumeTicket()` 返回 true、ticket 变 `pending`，但 `queue=0`、`running=0`、`getResult` 仍 `expired`（`src/index.ts:94` 只调 resumeTicket，无 `enqueue`）。README 声称的 I4 修复未闭环。
- `NEW-5`（P1）**后台时限不硬杀**：`maxBackendRunMs:50` + 忽略 AbortSignal 的 runner（sleep 300 ms）→ 实测 **401 ms 后 `status:"completed"`**；`src/executor/executor.ts:158` 只 `controller.abort()`，无 kill、无 `waiting`。
- 复验（12-04 D）**watchdog 热加载不传播**：`src/index.ts:155` 闭包只有 `policy`+`router.setPolicy`，缺 `watchdog.setPolicy`；`GET /api/watchdog` 报的 enabled 与实际判定不一致。
- 复验（12-04 E）**`offTrack` 恒 0**：off-track 记录 `verdict` 也是 STALLED，`src/watchdog/watchdog.ts:93-95` 先命中 STALLED 分支 → 实测 `{total:1, stalled:1, offTrack:0}`。

**资源上限**
- 复验（12-04 F，本轮未重跑，引用其 `used:50000 / budget:10000` 实测）**contextWindowBudget 从不强制**：只声明/赋值/落库/展示，无任何 compare-and-reject。
- `tokenBudget` 语义 = **Trigger 条数**（`src/core/router.ts:160-166`），而 `context.tokensUsed` 是 token 数（`src/executor/executor.ts:177` 回写 `contextUsed`）——同名不同义。

**时序**
- 500 ms 轮询 + 全量扫描 → 中位调度延迟 250 ms、突发时 O(N²)（§1）；无 SIGTERM 钩子（`src/index.ts:206-219`：db 不 close、interval 不 clear）；pump 无背压（`src/executor/executor.ts:113-120`）。

**权限**
- 复验 **全 API 无鉴权**、`0.0.0.0:3081`（`src/index.ts:168`）；`PUT /api/config` 任意人可改调参（`src/api/server.ts:154-163`）。判为单机 demo 级设计缺口，记录不修。
- 复验 **存储型 XSS 三证**：`POST /api/triggers` 的 `threadKey=<img src=x onerror=alert(1)>` → 201 且 `GET /api/threads` 原样返回；`src/monitor/dashboard.ts:109-116` 直接插值进 `innerHTML`。未做浏览器 DOM 执行验证（标「静态+API 双证」）。

**API 契约**
- `NEW-6`（P1）**`PUT /api/config` 丢 `version`**：`PolicySchema`（`src/core/types.ts:264-286`）无 `version` 字段，zod 默认 strip → 实测 `versionBefore:"1.0.0" / versionAfter:undefined`，`keysAfter` 8 键无 version；后续 Eval `policyVersion:"undefined"`（`src/index.ts` 的 `policyVersion: this.policy.version`）。
- 复验 **404 语义缺失**：`GET /api/threads/nope`、`/api/tickets/nope` 均 **200** + `{"error":"not_found"}`（`src/api/server.ts:86,120`）→ 监控把「不存在」读成健康。

## 4. 无限时间重审方案

- **最贵的一个决定**：把「调度语义」拆成三处各自记账——Router 内存 Map、Executor `completed` Map、SQLite 落库——且调度器本身是「500 ms 轮询 + 全量扫 + 全内存」。代价直接体现为：恢复无闭环（NEW-4）、上限分支死锁（NEW-1）、热加载半截（NEW-3）、统计错（offTrack 恒 0）、停机丢在途。
- **今天重做会怎么设计**：`Ticket` 作为唯一聚合根（显式状态机 `pending→assigned→running→completed|failed|expired`），Router 只做「判定→建 Ticket」，Executor 只消费 Ticket 并回事件，SQLite 作为**事件日志**（WAL 追加）而非第二份状态；每线程活跃 Eval 用 `Map<threadKey, Eval>` 或最小堆索引，500 ms 轮询退化为兜底定时器。
- **真该改**：①恢复闭环（NEW-4）②超时硬语义（NEW-5）③活跃索引（§1 的 32 ms→0.01 ms）。**只是更优雅**：`schedulingMode` 三态实现、`humanSlot` 参数化、dashboard 换框架——随聚合根重构顺手做，不单独立项。
- **成本/回滚**：4 文件（`src/core/router.ts`/`src/executor/executor.ts`/`src/store/db.ts`/`src/index.ts`）约 2–3 天；7 条 router 断言按内部 Map 写需改断言（不改语义）；回滚点 `ef4ef35` / `47b2174`，DB 加列可空删、删列需重建表（中等）。
- **与 1/2 条交叉**：索引化让 §1 的「3000× 单路径」成立且不影响吞吐；重构会把死代码自然清掉，但删一半仍不可达（死代码只有 1.3–3.6%）。

## 5. 顶级工程师打磨（只列有判据的差距）

| 维度 | 现状证据 | 改法 | 验证方式 |
|---|---|---|---|
| 依赖与配置 | `NEW-7`：`node dist/index.js --help` exit 1 / 0.07 s（better-sqlite3 11.10.0 无 ABI v137 绑定）；`package.json` 无 `engines` | 升 better-sqlite3 或 `npm rebuild`，并写 `engines.node` | `node -e "new (require('better-sqlite3'))(':memory:')"` exit 0 |
| 构建可复现 | `NEW-8`：`Makefile:8-10` 的 `eval` 只跑 `run_cases.py`，无 build 依赖；移走 `dist/` 后实测 **0/20 passed, exit 1** | `eval: build` 前置或脚本内先 `tsc` | `rm -rf dist && make eval` → 20/20 |
| 错误处理 | 空轨迹 TypeError（`semantics.ts:72`）；NEW-5 超时不杀；404 返 200 | 空轨迹返回 `STALLED/insufficient-data`；超时独立状态；不存在返 404 | 各加 1 条 eval case + vitest 断言 |
| 文档与复现 | `README.md:3` "Express" vs `README.md:134` "Fastify"；README 的 TL;DR 写 14/14、文末新增段写 15/15（同一 README 两个数）；「快速开始」的 `npm start` 在本机不可用 | 统一 Fastify、改成一个实测数、补 Node 版本前提 | `grep -n Express README.md` 0 命中；数字与 vitest 输出一致 |
| CI | **纠正 12-04 §5**：`ci.yml:3-7` 的 `pull_request` 无过滤，PR 上确实跑 vitest+tsc，不存在「PR 门不覆盖 TS」；真差距是 `pr-checks.yml` 只在 Python 侧重复 `compileall+pytest` | 删掉重复 workflow 或给它加 TS job | 造一个破坏 router 的 PR，两个 workflow 各红一次 |
| 命名与边界 | `tokenBudget`=Trigger 条数 vs `context.tokensUsed`=token 数；`humanSlot` 死参数 | 重命名 `maxTriggersPerEval`；删死参数 | tests 全绿 + `grep -w tokenBudget` 仅剩 1 处 |

## 6. 待办 / 未做

- **未修任何代码、未登记**（本轮硬约束只审不改）：8 条新缺陷（`NEW-1`…`NEW-8`，其中 P0 = NEW-1/NEW-4）全部只给复现与 `path:line`；12-04 的 A–G 复发 5 条（A/B/D/E/F）只做复验不重复计数。
- **未测量**：400k 以上/多 Worker 端到端压测（`/tmp` 探针在 200k 增量构造上超时，已杀；400k 只测空转泵）；DOM 级 XSS 执行；真实 `npm start` 的启动耗时（绑定缺失，起不来）；12-04 的 C（空轨迹经 Executor 落 failed）与 F（contextBudget 不强制）本轮未重跑，引用其输出。
- **最小修复建议（按性价比）**：①`NEW-1` `src/core/router.ts:360-368` 上限分支补 `thread.evaluating=undefined; thread.status='idle'`（~3 行）；②`NEW-4` `src/index.ts:94` 改为 `router.resumeTicket(id)` 后 `executor.enqueue(ticket)`（~2 行）；③`NEW-6` `src/core/types.ts:264-286` 补 `version: z.string().default('1.0.0')`（1 行）。

**五条裁决**：①不采纳（无 100×，实测见 §1）②不采纳（1.3–3.6%，做不到）③采纳（9 条新缺陷，全有复现）④采纳（3 条真该改 + 迁移成本/回滚点）⑤部分采纳（6 项中 5 项给出可验证改法，XSS 仅双证）。
**一句话**：最值得先做的是 `NEW-1 + NEW-4`——「超时上限一触发就死锁」和「恢复了却不重跑」让调度器在真实故障下不可用，合计约 5 行代码。
