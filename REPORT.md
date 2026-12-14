# DP-SHADOW-RC-DEPLOY-01 — 只读 Shadow 生产部署执行报告

- 工单：`DP-SHADOW-RC-DEPLOY-01`（部署主控已批准的 `DP-SHADOW-RELEASE-CANDIDATE-01` RC）
- 日期（本地 CST / UTC+8）：2026-12-14
- 目标服务：`dp-shadow.service`（HK VPS `root@45.152.65.188:53227`，hostname `C20250911656124`，Debian 13）
- 性质：**已批准的生产落地**；本轮允许 SSH、备份、上传校验、注入指纹环境变量、单次重启、上线只读检查、本地镜像同步。
- 证据等级约定：`[已实测]` = 本轮在目标机/本地实际命令采集；`[推断]` = 由源码或既有证据推导；`[未验证]` = 本轮未执行或未能采集。

## 0. 授权边界遵守情况

本轮**未**做：未启动/修改 `dp-live`；未解除 Kill Switch；未加载交易凭据；未提交/取消真实订单；未改策略、成交价、手续费、PnL 公式；未改 13 项运行参数；未改 BTC 5m 运行范围；未删除/迁移/覆盖旧历史账本；未改其他 systemd 服务；未做无关清理；未 `add/commit/push` 主项目；未覆盖用户既有未提交改动。

## A. Git / 工作区真值（本地，只读采集）

| 项 | 值 | 标记 |
|---|---|---|
| HEAD | `af7eaa08c3b99247fe9927ec971bd3ed86daee04` | [已实测] |
| branch | `main`（tracking `origin/main`） | [已实测] |
| ahead / behind | **34 ahead / 0 behind** | [已实测] |
| staged | 0 | [已实测] |
| tracked modified | 57 | [已实测] |
| untracked | 458 | [已实测] |
| dirty | yes | [已实测] |
| 本轮 git 动作 | 无（未 add / commit / push / clean） | [已实测] |

原始快照见 `logs/git-status.txt`。RC 二进制由该工作树当前内容构建；生产 `source_dirty=true` 与该状态一致，未伪造为 clean。

## B. 部署前只读核查（[已实测]，Step 1）

- `dp-shadow.service`：`active/running`，旧 MainPID **2183157**（自 2026-12-12 04:05:52 起）。
- 旧二进制：`/usr/local/bin/deep-prediction-shadow`，大小 31,531,064 B，SHA256 `f72311110d3545c70919867bb52229d9b55bdf0ec897965d5103a93c7a521809`。
- 资源限制：`MemoryHigh=100663296`(96M)、`MemoryMax=134217728`(128M)、`MemorySwapMax=67108864`(64M)；`ReadWritePaths=/var/lib/deep-prediction-shadow`。
- ExecStart（13 项参数，逐字保留）：
  ```
  /usr/local/bin/deep-prediction-shadow shadow --out-dir /var/lib/deep-prediction-shadow \
    --stake-usdc 1.00 --t-start 240 --t-end 294 --min-edge 0.12 --pl 0.55 --ph 0.88 \
    --min-sigma-1s 0.00007 --max-book-stale-ms 5000 --vol-lookback 12 --delays-ms 250,1000 \
    --virtual-max-loss-usdc 2.00 --ref-source synthetic-usd --settlement-mode gamma
  ```
- Kill Switch：`/var/lib/deep-prediction-live/kill.json` `engaged=true`（checksum `20e1f18652bd9d5a735349fc433367df0c88753ff656175e434490a1f08e3b69`，actor main-brain）。
- `dp-live.service`：`ActiveState=failed / SubState=failed / MainPID=0`（未运行）。
- 旧账本（扁平三文件，无 `runs/` 目录）：`shadow_state.json` 103,105 B、`shadow_status.json` 11,515 B、`shadow_trades.jsonl` 842,627 B / **655 行**。

## C. 备份（[已实测]，Step 1；备份成功才继续）

备份目录：`/var/backups/dp-shadow-20261214-224413/`

| 备份文件 | SHA256 | 说明 |
|---|---|---|
| `deep-prediction-shadow.prev` | `f72311110d3545c70919867bb52229d9b55bdf0ec897965d5103a93c7a521809` | 旧二进制回滚副本 |
| `dp-shadow.service.orig` | `2978f85159c585665cc9b70769a547be3aeb0acb6c938e9a278cce33b1de0aa4` | 原 systemd unit |
| `deep-prediction.env` | `e7576ca9965a88a649d74f665d877becf0040b21c5cdec5b73c5449e53633941` | Shadow 环境配置（只读拷贝） |
| `deep-prediction-live.env` | `3884d9e8bf1262522d9d8782831088f3cbe5b941fdf99175bd325f88db73ead0` | Live 环境配置（只读拷贝，未改） |
| `ledger-baseline.txt` | — | 旧账本计数/大小基线 |
| `no-drop-in.txt` | — | 确认无 drop-in 目录 |

> 备份缺口（如实标注）：备份脚本只固化了旧账本的**大小与 trades 行数**，未拷贝 `shadow_state.json` / `shadow_status.json` / `shadow_trades.jsonl` 的内容快照，因此本轮无法对旧账本内容做 SHA256 前后对照。源码侧 `[推断]`：新 runner 的 `ledger_dir()` 指向隔离目录 `runs/<run_id>/`，旧扁平账本不在其写入路径（`crates/core/src/shadow.rs` `ledger_dir()` / `run_id.rs`）。

## D. RC 上传与哈希 / ELF 校验（[已实测]，Step 2）

- 暂存件：`/tmp/deep-prediction-shadow.rc`。
- 远端 SHA256：`483d38f27c00f6755b57b186ca4c3f0c061bfa883cb28e88aad7f323fa22dd4f` —— **严格等于批准值**。
- 字节数：**31,965,792**。
- ELF 复核（目标机无 `binutils`/`readelf`，用本地 `python3` 解析 ELF64 头与程序头/动态段）：
  - `ei_class=ELF64`，`e_machine=62`（x86-64）✅
  - `PT_INTERP` **不存在**（无 INTERP）✅
  - `DT_NEEDED` 计数 **0**（无 NEEDED）✅
  - `file(1)`：`ELF 64-bit LSB pie executable, x86-64, static-pie linked`，BuildID `6388a888d2894c23e80d172d0d8056c1ec40da11`。
  - `ldd`：`statically linked`。
- 同字节二进制在 WSL Alpine 构建机已 `readelf -l/-d` 复核无 INTERP / 无 NEEDED（RC 报告 D 节）。

## E. unit 指纹注入（[已实测]，Step 3）

- 安装前守卫：现网 unit SHA256 必须等于备份原件 `2978f851…`；不一致则中止。实测两边一致。
- 仅新增两行 `Environment=`，`ExecStart`、13 项参数、资源限制、`ReadWritePaths`、`PM_SHADOW_DIAG=1` 全部保留；脚本内对 `ExecStart` 整行做了逐字守卫，被改动则拒绝安装。
- 差异（原件 → 新 unit，唯一实质改动）：
  ```diff
  Environment=PM_SHADOW_DIAG=1
  +Environment=DP_GIT_COMMIT=af7eaa08c3b99247fe9927ec971bd3ed86daee04
  +Environment=DP_SOURCE_DIRTY=true
  ```
  （另一处差异：原文件无末尾换行，新文件补一个换行；systemd 接受，无功能影响。）
- `systemd-analyze verify` 无告警输出。新 unit SHA256 `029278a716eeec6bcfc14ecbd458505333c4278874d70836b84d1da7cd625a23`。

## F. 安装与单次重启（[已实测]，Step 4）

- 安装前复核暂存件哈希 = 批准值；安装到 `/usr/local/bin/deep-prediction-shadow`（0755，root:root）。
- 安装后复核目标哈希 = `483d38f2…2dd4f`（不匹配则自动回滚 `.prev`）。
- `systemctl daemon-reload`；**本轮唯一一次** `systemctl restart dp-shadow.service`。

| 项 | 重启前 | 重启后 |
|---|---|---|
| MainPID | 2183157 | **2210016**（与旧 PID 不同） |
| ActiveState / SubState | active / running | active / running |
| NRestarts | — | **0**（无重启环） |
| 安装二进制 SHA256 | f7231111…a21809 | `483d38f2…2dd4f` |
| 二进制大小 | 31,531,064 | 31,965,792 |

## G. 上线验证（[已实测]，Step 5）

### G.1 新 run 身份指纹（manifest）

新 run 目录：`/var/lib/deep-prediction-shadow/runs/20261214-144804-082badaa045b/`

```json
{
  "run_id": "20261214-144804-082badaa045b",
  "binary_sha256": "483d38f27c00f6755b57b186ca4c3f0c061bfa883cb28e88aad7f323fa22dd4f",
  "git_commit": "af7eaa08c3b99247fe9927ec971bd3ed86daee04",
  "source_dirty": true,
  "strategy_version": "twap-fair-d37198606cb5",
  "config_hash": "1417bdb18b60",
  "schema_version": 1,
  "started_at": "2026-12-14T14:48:04.706+00:00",
  "ended_at": null,
  "status": "running"
}
```

- `binary_sha256` = 批准 RC 哈希 ✅
- `git_commit` = `af7eaa08…daee04` ✅
- `source_dirty=true`（未伪造 clean）✅
- `started_at` / `strategy_version` / `config_hash` 可读 ✅

### G.2 资源与健康

| 项 | 实测值 | 限制 / 判定 |
|---|---|---|
| MemoryCurrent | 34,983,936 B（≈33.4M） | 低于 MemoryMax 128M ✅ |
| 内存峰值（cgroup `memory.peak`） | 44,212,224 B（≈42.2M） | 低于 128M ✅ |
| MemoryHigh / Max / SwapMax | 96M / 128M / 64M | 与原值一致 ✅ |
| NRestarts | 0 | 无崩溃/重启环 ✅ |
| journal panic/oom/segfault/fatal | 无标记 | `[已实测]` ✅ |

### G.3 旧账本隔离（[已实测] 部分）

- 旧 `shadow_trades.jsonl`：**655 行**、842,627 B，与备份基线一致；未继续追加。
- 旧 `shadow_state.json` 103,105 B、`shadow_status.json` 11,515 B，大小与基线一致。
- 新 run 使用独立目录 `runs/20261214-144804-082badaa045b/`，自带 `shadow_state.json` / `shadow_status.json`。
- `[未验证]`：旧 state/status 内容哈希未在备份中留存，无法做字节级前后对照（见 C 节备份缺口）。

### G.4 受保护对象未被触碰

| 对象 | 实测状态 | 判定 |
|---|---|---|
| `dp-live.service` | `failed / failed / MainPID=0` | 未运行，未改动 ✅ |
| Kill Switch | `engaged=true`，checksum `20e1f186…b69` | 仍 engaged，未解除 ✅ |
| 5m 范围 | status `current_window_slug=btc-updown-5m-…`；ExecStart 逐字未改 | BTC 5m 不变 ✅ |

## H. 本地镜像同步（Step 6，[已实测]）

### H.1 工具与路径

- 同步工具：仓库 CLI 子命令 `sync-shadow`（`crates/core/src/shadow_sync.rs`，CLI `crates/cli/src/main.rs`）。
- 本地镜像根：`data/local-shadow/`（默认；可被 `DEEP_PREDICTION_SHADOW_MIRROR` 覆盖）。
- 只读拉取落点：Agent workspace `staging-shadow/runs/20261214-144804-082badaa045b/`（不回写源端）。
- 本地 release CLI 由当前工作树构建（Windows MSVC）：SHA256 `e0f9f46eab84f6ba8d3319fde495e2fcba3c55eea14a555d6281fcaef79757b6`，大小 25,259,008 B（与 Linux musl RC 为不同目标，体积不同属预期）。

### H.2 拉取快照与源端一致性（[已实测]）

| 文件 | 本地 staging SHA256 | 远端 SHA256 | 一致性 |
|---|---|---|---|
| `manifest.json` | `7075c537d750241926c335fd80b9555a02b27fcc83d800bde4755d1ff6af9887` | `7075c537…af9887` | 一致（manifest 为静态身份记录）✅ |
| `shadow_state.json` | `da881351…e24f4`（拉取时刻快照） | 拉取后远端继续增长（warmup 锚点） | 快照为某一时刻；state 是运行期可变锚点，非身份记录 |
| `shadow_status.json` | `769ce8ea…0541` | 拉取后远端时间戳刷新 | 同上，status 为运行期可变快照 |

### H.3 同步结果（[已实测]）

`sync-shadow --source <staging-shadow> --json` 返回：

```json
[
  {
    "run_id": "20261214-144804-082badaa045b",
    "status": "failed",
    "last_synced_at": null,
    "previous_good_at": null,
    "record_count": 0,
    "last_record_time": null,
    "manifest_started_at": "2026-12-14T14:48:04.706+00:00",
    "strategy_version": "twap-fair-d37198606cb5",
    "config_hash": "1417bdb18b60",
    "error": "records 文件缺失（shadow_trades.jsonl）"
  }
]
```

镜像目录实测内容：仅有 `sync-manifest.json`（525 B）；**无** `runs/` 已发布目录、**无** `.incoming/` 残留半成品目录。失败候选的 `started_at` / `strategy_version` / `config_hash` 已按设计保留。

### H.4 阻断点（如实标注，本轮未改代码）

- 实测：新生产 run 启动至今 **0 笔已结算成交**，远端 run 目录尚无 `shadow_trades.jsonl`（`recent_trades` 空；`warmed_up=false`、`warmup_windows=0`，策略仍在预热窗口累积阶段）。
- 源码：`shadow_sync.rs::parse_trades` 在记录文件缺失时直接 `bail!("records 文件缺失（shadow_trades.jsonl）")`（`crates/core/src/shadow_sync.rs:96-97`），即当前校验器要求存在成交记录文件。
- 结论：**当前版本下，一笔成交都还没有的新 run 无法通过校验发布到镜像**。这是既有校验行为，本轮按授权边界**未放宽**、未改策略/PnL/Desktop 业务逻辑。
- 候选处置（待主控决策，二选一）：
  1. **等待首笔结算成交**：run 产生 `shadow_trades.jsonl` 后，重新只读拉取并跑 `sync-shadow`，三哈希校验通过后原子发布；届时本地镜像才会出现该 run 的已发布目录与统计。
  2. **显式批准放宽校验**：允许 `validate_run` 把缺失/空成交文件按 0 记录处理（需单独评审，不属本轮授权）。
- 失败路径行为符合设计：未发布半成品；无 last-good 镜像时不冒充实时数据；失败候选身份被保留，Desktop 选择逻辑据此阻断把旧 run 当成最新 VPS 统计。

## I. 测试结果（本轮实测）

| 套件 | 命令 | 结果 | 日志 |
|---|---|---|---|
| Core `shadow_sync`（串行） | `cargo test --lib shadow_sync -- --test-threads=1` | **9 passed / 0 failed / 0 ignored** | 本包 `logs/`（命令见下） |

`shadow_sync` 覆盖用例：新 run 记录更少仍发布、追加成交可吸收、manifest 损坏不发布、JSONL 尾行截断不发布、首次失败保留候选溯源、失败保留 last-good、复制中途源端追加被拒且旧镜像不动、不同策略版本隔离、暂存目录永不被当成已发布 run。

- `[未验证]` Desktop GPUI 本轮未重新编译/启动，未做界面视觉与最新 run 选择实测；按既定安排，GUI 验证推迟到真实新生产 run 产生可发布记录后。前序基线 Desktop 162 passed / 0 failed / 1 ignored（[前序实测，本轮未重跑]，见 RC 报告 F 节）。

## J. 回滚说明（本次未触发，保留预案）

- 回滚副本：`/var/backups/dp-shadow-20261214-224413/deep-prediction-shadow.prev`（旧二进制 `f7231111…a21809`）。
- 原 unit：`…/dp-shadow.service.orig`（`2978f851…`）；相关 env 只读拷贝同目录。
- 触发条件（任一即回滚）：上传/安装哈希不符；systemd 无法正常启动；新 manifest 缺失或指纹不符；新 run 未正常创建；OOM 或持续崩溃；旧账本被意外修改；`dp-live` 状态变化；Kill Switch 状态变化。
- 回滚步骤：停止新版本服务 → 用 `.prev` 恢复二进制 → 恢复原 unit / drop-in → `daemon-reload` → 恢复 `dp-shadow` → 核对旧版本正常。**不删除任何新旧 run 数据**；回滚只替换可执行文件与 unit，不回滚数据目录。

## K. 未验证 / 限制清单

- `[未验证]` 旧 `shadow_state.json` / `shadow_status.json` 内容字节级未被改动（备份未留存内容快照；仅核对大小与 trades 行数）。
- `[未验证]` Desktop 界面最新 run 选择、PnL/成交展示（本轮未启动 GPUI）。
- `[未验证]` 该新 run 在首笔成交后的镜像发布与统计一致性（等待记录产生后重跑同步）。
- `[未验证]` 目标机未装 `binutils`，INTERP/NEEDED 以 ELF 解析脚本 + 构建机 `readelf` 双重确认；未在目标机跑 `readelf`。
- 本包**不含**生产账本载荷、密钥、token、session key 或私钥。

## L. 证据清单

| 路径 | 角色 | 证据等级 |
|---|---|---|
| `REPORT.md` | 本报告 | CODE_REVIEW |
| `MANIFEST.json` | 包清单与元数据 | UNIT |
| `SHA256SUMS` | 证据包逐文件 SHA256 | UNIT |
| `logs/collect-remote.txt` | 远端只读采集原始输出（服务/二进制/manifest/账本/dp-live/kill/journal/备份） | UIA_LIVE / LIVE_VENUE |
| `logs/sync-manifest.local.json` | 本地镜像 `sync-manifest.json` 副本（失败候选记录） | UNIT |
| `logs/cli-build.log` | 本地 release CLI 构建原始日志 | UNIT |
| `logs/git-status.txt` | HEAD / ahead-behind / 计数快照 | UNIT |
