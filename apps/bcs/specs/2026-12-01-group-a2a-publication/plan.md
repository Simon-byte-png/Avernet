# Group as an Agent 第一期 Implementation Plan：发布 HTTP Card，不启动 FSM

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 管理员通过已有 Group PATCH 独立设置 public 协作群的 `supportA2A`；不安装执行运行时也能向通用 Fuse v2 注册最终接口，operator 以已知 ID 核对，Bot 或应用系统从 Gateway 读卡，用 BCS 扩展传必填 `caller.id`、可选 `caller.name`，发送时可选择 `includeProgress`，得到未受理的明确答复。

**Architecture:** Group 事务同时提交群变更和可恢复的目录发布意图。公开读卡和目录写入从同一权威快照、同一投影生成；群 HTTP 操作走独立 application 入口，透传调用方声明的上下文；一期不认证、不授权。普通 BCS 注入不执行的实现，二期替换它，而不是替换协议、群配置或目录记录。

**Tech Stack:** Rust / Axum / Serde、仓库锁定的 A2A SDK、BCS DbPlugin（Memory 仓库对照、SQLite、MySQL）、Fuse 通用 v2 Card API、Python Gateway/Fuse 合同测试。

**Spec:** [第一期 spec（含审阅修订）](spec.md)；`77f584f137` 是修订前文稿，代码基线 `8dcb2cfdf3`。本计划不表示实现或验收已完成。

## Global Constraints

- 协议基线：[A2A 1.0.1](https://a2a-protocol.org/v1.0.1/specification/)；wire `1.0`，消息按 proto、HTTP 按 §11、错误按 §5.4/§11.6，优先于 #3979、#4285 与 SDK 实现。`contextId` 原样映射 BCS `Session.id`，不另发 ID。

- `supportA2A=true` 要求 normal 且 public，与执行策略无关（Chat / ManagerWorker / StateMachine，DM 除外）。历史 public normal 一次性回填 true；其他历史行、新建省略均为 false。PATCH 省略保持，但转 private 同事务清位；`private + true`、`null` 拒绝。有效发布还要求部署处于持久的 `serving` 模式、群 ID 匹配 `[A-Za-z0-9_-]{1,64}`、`public`、`record_status=active` 以及 `Active` / `Completed`，不看 Runner 或 Fuse 健康度。
- 唯一绑定 `HTTP+JSON` / `1.0`，`G=/api/v1/collaboration/a2a/groups/{group_id}`；卡地址 `G/agent-card.json`，接口基址为对外基址加 `G`。Group 原 ID、`resource_type=group` 不变。不保留对外 LOCAL Card。Bot/Agent 的 wire 合同不变，v2 写者新增与 Group 共用的永久 ID 所有权校验。生产只公布 HTTPS；明文仅限显式测试 profile 的 loopback。
- 公开读卡无需凭据或身份参数。群调用不要求 Bot/Bearer/ACL，只认 `group-caller/v1` 扩展中的自报 `caller`，不按调用方租户区分，不作授权依据。只有该调用面延期鉴权；管理 PATCH、Fuse operator、既有协议不变。未配置执行服务的合法调用返回 **503 / `UNAVAILABLE`**，无 200 SSE、无 Task/Session/Inbox/去重记录和下游请求。
- 管理/发布覆盖三种协作策略；二期 FSM 只承接 StateMachine，其他无执行器的策略继续 503，不入队。本期不引入 Worker、Connector、Runner、协调 provider、旧单机执行回退或 D0 前置条件；不改既有 Direct JSON-RPC、Provider-admin 端点或外层 Gateway 的身份模型。
- 事务不跨 HTTP；核对每批至多 **100** 个轻量 ID。迁移只追加，不改历史 SQL 或校验和。不跑全局 `cargo fmt`。示例数据和凭据仅在临时测试环境生成。

---

可在未挂载任何业务路由时先运行 `python3 -m pytest -q tests/group_a2a_contract`（从 `apps/bcs/` 执行）；它检验两个扩展的机器可读 Schema 和请求示例，不替代 T3/T4/T7 的真 HTTP 测试。

## 交付顺序和代码地图

除以 `apps/` 开头的路径外，以下文件与命令均相对 **`apps/bcs/`**。表内和任务中标为“新增”的文件、接口、测试入口是待实现设计，不是在 `dev` 上已存在的东西。代码示例固定合同或关键断言，不是把测试替身带入生产的实现。

| 任务 | 主改动位置 | 依赖 / 可单独评审的结果 |
| --- | --- | --- |
| T1 开关与持久意图 | `migrations/`、`crates/services/bcs-db-migrations/`、`bcs-group-store`、`bcs-service-api` | 不依赖运行时；先对齐 #4285 的不可变 schema，再验两条升级路径及 Group/意图原子性 |
| T2 管理入口 | V1 `bcs-app-group` / `bcs-api-http`、原生 `bcs-http` / `bcs-group`、OpenAPI | T1；真实管理身份可写可读，无权限不能改 |
| T3 读卡与投影 | Group Core、`bcs-protocol`、普通宿主 `bcs` / `bcs-api-http` | T1；匿名 fetcher 可选中正式 HTTP 接口 |
| T4 操作与执行接缝 | `bcs-service-api::application`、`bcs-api-http`、bootstrap | T3；声明参数和六类操作，无执行器也能启动 |
| T5 唯一目录写者 | `bcs-group-store`、`bcs-fusion`、`bcs-fuse-client`、bootstrap lifecycle | T1、T3；可判定故障的恢复、未知写隔离与源卡读回 |
| T6 历史切换 | `bcs-admin`、`bcs-group-store`、发布 runbook | T5；停止旧写者、全量有界核对、回退路径 |
| T7 端到端与二期交接 | BCS 宿主、Gateway 转发、通用 Fuse 夹具、合同索引 | T2–T6；真实客户端与实际出口联合验收 |

## T1 · 在 Group 提交点保存开关和发布意图

**文件。** 修改 `crates/contracts/bcs-domain/src/group.rs`、`crates/service-api/bcs-service-api/src/{types/mod.rs,core/group.rs,port/repo/group.rs}`；新增 `types/group_publication.rs`（同一 `src/` 下）。修改 `crates/services/bcs-group-store/src/{memory.rs,memory_mutation.rs,store_mapping.rs,store_repo.rs,store_writes.rs,store_eventful.rs}`，新增同目录 `publication.rs`。新增 `migrations/sqlite/052_group_a2a_publication.sql`、`migrations/mysql/055_group_a2a_publication.sql`，更新 `crates/services/bcs-db-migrations/src/lib.rs`、`crates/tools/bcs-admin/src/{migrate.rs,migrate_mysql_chain_tests.rs}` 与 `crates/bootstrap/bcs/src/migrations.rs`。这两个新号取自两条历史的并集，并非当前分支的下一号。

**接口。** T1 在 `bcs-group` 的 `crates/services/bcs-group/src/core/group_core.rs` 实现向 repo 的委托；新增读方法若为旧宿主保留 trait 默认，默认返回「未配置」错误而非 `Ok(None)`。`Group.support_a2a: bool`；`GroupMutableFieldsPatch.support_a2a: Option<bool>`。新增 Group repo/core 读取 `read_publication_snapshot(&self, id: &str) -> ServiceResult<Option<GroupPublicationSnapshot>>`：`None` 只表示权威记录不存在；快照含环境、群 ID、kind/strategy、status/record_status、visibility、开关、展示名、catalog labels 和发布修订，不含旧模板、正文或凭据。

- [ ] **RED：** 新增 `crates/services/bcs-group-store/tests/group_publication_atomic.rs`。在 Memory/SQLite 共用场景：旧 public normal 三种策略读 true（含 Chat 无模板）、旧 private 和 DM 读 false；新 public 默认 false；private 单独开启失败。public 开关竞争转 private：CAS 胜者只产生对应意图，失败写不能留下 private/true。遗漏字段维护不重置；逐个触发 finalize provisioning、update_status、visibility、rename、标签、两条 delete 路径。让事务最后一步失败，断言 Group 与意图都没变；删除后同 ID 重建不能接受旧写者的 ACK。运行 `cargo test -p bcs-group-store --test group_publication_atomic`，应先因新字段/仓库能力缺失而失败，补接口后还应看到行为断言变红。
- [ ] **先对齐不可改写的历史。** 提取 `6b95acbe2b` 已提交的 SQLite 048–051 / MySQL 050–054 为共用的 schema-only 准备提交，保留名称、SQL 字节、SQLite 注册/校验和，以及 MySQL 054 为 052 建表的既有执行前置顺序（`bcs-admin` 的 `archive_listing::order_prerequisite`）。不引入运行角色或工作流实现。用 `git ls-tree` 比较两线迁移清单、逐文件比较 blob，保持两方言连续版本的门禁；不得用跳号、空 SQL 或伪造已应用记录填洞。开始实施及合并前重新核对 dev 与二期实际分支尾号；若 052/055 已被其他已提交迁移占用，先协调共同历史再分配**新**尾号。
- [ ] **迁移：** `bcs_groups` 增加非空、默认 false 的开关。启用 Fuse v2 Group 写入时，每个环境显式绑定一个可信目录目标；未配 Fuse 的宿主仍能独立管理和读卡。禁止静默改绑或用另一目录的回执确认。新增按 `(env, group_id)` 唯一的 `bcs_group_publication`，不以 Group 外键级联删除；保存单调 `desired_rev`、`verified_rev`、删除标记、writer claim 身份/到期、在途操作及其修订、恢复步骤、重试时间；对 `(env,next_attempt_at,group_id)` 建索引。同批新增 `bcs_catalog_id_owner`（唯一键为稳定目录 namespace + ID，绑定 deployment/env/kind，永久保留，不随 Bot/Group 删除）、`bcs_group_publication_control`（按 deployment/env 唯一、持久模式 `serving|withdrawn`、generation、可信基址指纹；不因重启默认开启）及按 attempt 保存结算证据的审计记录。归属库须覆盖所有共享该目录的写者；唯一键要覆盖目标目录的 ID 相等语义，大小写/排序规则不明或两个原始 ID 在目标会折叠时拒绝，不重写公开 ID。新增 `bcs_group_publication_scan` 保存目录目标、核对代次、基址指纹、输入清单摘要和分来源游标，供 T6 使用。SQLite 注册版本、分语句事务执行和**新**校验和；MySQL 测全链、历史升级及尾号断言。DDL 默认值只服务新写入，历史行按下面的一次性步骤初始化。
- [ ] **可恢复升级与开写条件：** 对新增的 052/055 使用专用协调器，不改变旧版本的执行语义。既有库由 `bcs-admin migrate --apply` 在维护窗口执行；SQLite 新库启动也调用同一实现。先排空旧写者，数据库级串行化迁移进程，未封账的普通宿主不接收 Group 写。持久状态以目标数据库、方言、版本和冻结校验和绑定：`ddl → backfill(cursor) → sealed`。协调器按固定清单逐项检查列、表、约束及索引（包括 `idx_groups_publication_scan(env, group_id)`；SQLite PRAGMA / MySQL INFORMATION_SCHEMA）：缺失才执行 DDL；存在且类型、长度、nullability、默认值、键列及顺序等匹配才跳过；存在但不匹配则失败并保持停闸。首次创建进度表本身也遵循同一规则。不得吞掉 duplicate-column 错误或用 `IF NOT EXISTS` 掩盖漂移。
- [ ] **版本与封账原子交接：** 每批数据、意图和迁移专用游标同事务；最终核验成功后，`sealed` 与 `bcs_schema_migrations` 名称/版本/校验和在**同一数据事务**登记（MySQL DDL 已在此前完成，不与 DML 混用）。SQLite 不再让通用 `apply_sqlite_migration` 为 052 二次插入记录；MySQL 055 的 `apply_mysql_migration` 同理。宿主须同时看到相符的版本和封账证据才开写；任一缺失/冲突不能把“没有 pending 版本”当作就绪。重跑已封账库只验记录/结构，不做历史值核验或再次回填。故障注入：加列已落地但未记步骤、首批已提交、末批已提交但最终事务前，以及最终事务返回丢失，各从新进程重跑；验证只有一行迁移记录、同页不重复推进修订、误建同名错类型列/错序索引拒绝开闸。
- [ ] **一次性回填（两方言同语义）：** 停止并排空所有旧 Group 写入方（含原生可见性更新、后台写和建群），新 Group 写入口未放行，目录 writer 暂停。以此为升级切点：仅对当时已有 `bcs_groups.group_kind='normal' AND visibility='public'` 置 `support_a2a=1`；其他行由新列默认 0。按 env 和稳定 group_id 做 keyset 分页，每批先读至多 100 个该环境的连续原始 ID（T6 的环境前导索引在 052/055 建成后使用），再挑选 public normal；包括没有命中的页也推进到本页最后一个原始 ID。在同一数据事务内更新选中行、登记其发布意图并推进迁移专用游标。扫描不 JOIN 卡表，无 strategy/status/ID 过滤。校验各环境 public normal 的数量与 true 行数一致且没有 private/DM 为 true 后持久封账，再开放新写入；DDL、数据事务和完成标记分清（MySQL DDL 不假设可回滚）。中断只在写入栅栏保持期间续跑；未完成则不开放管理写。空库也封账，后续新群不参与。把封账与 `052`/`055` 的升级交接绑定，不能通过普通启动扫表或 `reconcile` 再回填。

  ```sql
  -- 迁移封账前的只读核验；结果应为 0。封账后 public/false 是合法状态，不再跑此断言。
  SELECT COUNT(*) FROM bcs_groups
  WHERE support_a2a <> CASE WHEN group_kind = 'normal' AND visibility = 'public' THEN 1 ELSE 0 END;
  ```

- [ ] **写入与读取：** 以 `store_writes.rs` 和 `store_eventful.rs` 为清单逐条追到实际事务；部分旧 update 是单语句、并不推进 Group.version，因此**不借用 Group.version 当发布修订**。把有效变更与 intent upsert 放进同一事务，版本前置条件失败、重复创建或 no-op 不产生新可执行意图；只因标签更新才需要推进发布的情形也不能漏记。更新 `desired_rev` 不覆盖尚待结算的旧 I/O 记录或释放其占用；所有存储写路径在锁定/版本匹配的候选行上强制 `support_a2a ⇒ normal && public`；包括 `store_eventful.rs`、`update_visibility_sql`、原生 `PUT` visibility、upsert 和 Memory。普通 upsert/省略 PATCH 保留开关，但变 private 时清零并登记撤卡，不能只在 HTTP handler 修补。正常更新不得依赖迁移时的写入栅栏。显式开关/可见性请求绕过 `GroupCore::mutate_snapshot_impl` 的缓存 no-op 捷径：同一主库事务锁定 Group 与该群意图行并重算候选（Memory 持同一写锁）；no-op 的线性化点也是该次权威读取。仅在最终值合法且确实未变时从该快照返回成功，不写意图；有冲突或非法不得从旧缓存回包。删除保留同一个修订序列的墓碑，重建继续递增但开关重新默认 false。Memory 用同一锁区提交。Group 开关与部署 control/generation、目录 labels、发布修订在一个主库快照读取；存储错误不得隐式变成 serving 或“无资格”。不读 participants、definition 或旧模板 JSON。

  ```text
  (private, false) -> PATCH public alone -> (public, false)
  (public, false, rev=7) -> PATCH supportA2A=true -> (public, true, rev=8)
  fail before intent commit on the same PATCH -> rollback -> (public, false, rev=7)
  (public, true) -> PATCH private alone -> (private, false) + withdraw intent
  A caches public/true; B legacy PUT private commits private/false (Group.version can be unchanged)
  A PATCH true -> sees private/false under lock, rejects; no new intent; B stays private/false
  two A instances PATCH false on public/true -> one withdrawal revision, two authoritative false receipts
  delete rev=9 -> recreate rev=10 -> acknowledge(claim_at_8, rev=8) affects 0 rows
  ```

- [ ] **GREEN：** 重跑 RED；再跑 `cargo test -p bcs-db-migrations -p bcs-group-store`、`cargo test -p bcs-admin mysql_v20_prefix_upgrade_reports_the_complete_pending_tail`。扩展真实 MySQL 入口 `full_mysql_migration_chain_applies_and_preserves_history` 来调用同一组场景；仅用 `BCS_TEST_MYSQL_URL` 指定**隔离空库**执行 `cargo test -p bcs-admin full_mysql_migration_chain_applies_and_preserves_history -- --ignored`。同一 SQLite / 真 MySQL 测试矩阵分别从 **dev 库 → 一期 → 两期合并版** 和 **已用 #4285 建库并写入节点记录 → 合并版** 跑升级，迁移前各置入三种 public normal、private normal、DM、已结束群及无模板/非法 ID 的 public 群；另用 101 条历史群验证分页中断续跑。回填后手动关闭一个仍为 public 的群、新建一个 public 群并省略字段，再次升级、重启和目录核对，两者必须仍为 false。比对既有 `(version,name,checksum)`、节点记录与 Group 设置，对照升级前的版本清单验收，原有记录丢失、名称或校验和变化均不得通过；新增的 pending 版本应正常应用。不得只把合并版装在空库上跑两遍。无库记为未验证，不能把 SQLite 或 ignored 算作 MySQL GREEN。
- [ ] **提交：** `feat(bcs): persist group A2A settings and publication revisions atomically`。在引入破坏性公共字段时就升级 `bcs-service-api`（基线 9.0.0），记录受影响的所有 struct literals、外部宿主及 Memory/SQL 实现。

## T2 · 通过原有管理 API 配置 `supportA2A`

**文件。** 修改 `crates/service-api/bcs-service-api/src/application/{group_management.rs,v1/group.rs}`；`crates/application/v1/bcs-app-group/src/{create.rs,update.rs,projections.rs}`；`crates/services/bcs-group/src/application/management/{create.rs,projections.rs}`；`crates/adapters/http/bcs-api-http/src/v1/openapi/{dto/group.rs,routes/group.rs}`；`crates/contracts/bcs-protocol/src/http/groups.rs` 和 `crates/adapters/http/bcs-http/src/routes/groups/{dto.rs,handlers.rs,projections.rs,create/mod.rs}`。合同和测试：`api-contracts/v1/openapi/groups.yaml`（请求）、`api-contracts/v1/domain-models.yaml`（两种详情）、`tests/openapi/test_group_v1_contract.py`、`crates/adapters/http/bcs-api-http/tests/group_routes.rs`、`crates/adapters/http/bcs-http/tests/suite_groups.rs`（在它的 `cases/` 下加断言）。

**接口。** 两条 HTTP 入口的键均显式为 `supportA2A`，不是 `supportA2a` / `support_a2a`；命令传到 T1 的字段。V1 和原生的 create / PATCH / detail 各自保留现有响应和鉴权。PATCH 成功返回本次提交的值，不做一次可能读到下一版本的事后查询。唯一新增响应分支为**仅传** `{"supportA2A":false}` 的 200 撤卡回执（含重复关闭）；混合 PATCH、单独开启及原有请求的成功体仍为原详情。

- [ ] **RED：** 三种 normal 策略分别通过 `PATCH /openapi/v1/collaboration/groups/{group_id}` 和原生 PATCH：public 可显式开启或关闭并读回；private 创建时显式 true 或对 private 群只 PATCH true 均拒绝；普通新建省略一律 false。分开测试省略、false、null、字符串、陈旧版本；非管理主体不能开或关，管理错误仍走原 envelope。DM 开启和无效 visibility 组合须在写 Group、复用 DM 或保存 definition 之前失败；对同一 PATCH 的 `public + true` 查原有成员/可见性权限，无资格整笔回滚。对 `team/blue`、`team%2Fblue`、`.`、空白、非 ASCII 和 65 字节 ID 在 public normal 上请求 true，须 400 `group_a2a_id_unsupported`、无副作用；允许既有群保持关闭或显式关闭。覆盖合格 ID 的 1/64 字节边界。跑 `cargo test -p bcs-api-http --test group_routes`、`cargo test -p bcs-http --test suite_groups`；观察两端旧 DTO/投影不符合预期。
- [ ] **实现：** 用已有 non-null 反序列化规则区分缺省与 null；create 缺省取 false，PATCH 不调用 `unwrap_or(false)`；在 Group 用例按本次写入的最终 kind/visibility 判断：仅 public normal 可 true，不以 strategy 分支限权；显式 true 且最终非 public 则整笔拒绝，转 private 而省略字段则自动清零。手工开启校验原始 ID 的 ASCII 白名单（不 trim、不 decode、不重命名），而非只信 create DTO；create 未指定 ID 则校验生成结果。其他不涉及可见性的 metadata/settings 更新传 `None` 以保持。V1 私有创建默认不变；DM 复用不允许隐式写已有资源。投影从已有 Group detail/commit snapshot 读取开关。管理权限不来自调用参数。

  ```rust
  #[serde(rename = "supportA2A", default, deserialize_with = "deserialize_present_non_null")]
  pub support_a2a: Option<bool>, // PATCH; create 在命令装配时才解析默认值
  ```

- [ ] **坏定义群仍可撤卡：** 在两个 adapter 的现有 PATCH 入口解析/鉴权后，把“仅传 false”分派到同一 `GroupService::disable_a2a` 应用用例；保留现有 `update -> GroupDetail` 供其他请求使用。复用管理者授权、Provider 约束与 T1 的事务/no-op 栅栏，不经过 `update_impl` 的 `load_state_machine_configuration`，不用 Runner，也不在提交后回读详情。返回 `GroupA2aSettingReceipt { group_id, version, visibility, support_a2a }`；`version` 为 Group 版本而非 Fuse 修订。V1 200 的 `data` 扩展为 `GroupDetail | GroupA2aSettingReceipt`，原生返回相同字段的裸 JSON；用 `oneOf` 和必填字段区分，不把详情的 `collaboration` 改成可选。补 OpenAPI 和实际双入口测试：预置 public FSM、无默认定义、`support=true`；非管理写失败；合法关闭得到 false 回执，主库读回 false、唯一撤卡意图、Card GET 404；重复关闭不推进版本。混合请求不可被识别成纯关闭而吞掉其他字段/错误，普通 GET 仍保持原错误。
- [ ] **GREEN：** 重跑 RED 和 `cargo test -p bcs-app-group --test v1_group_service`；`python3 -m pytest -q tests/openapi/test_group_v1_contract.py` 同时断言输入可省略但不接受 null、所有适用详情变体必有布尔值；按 `api-contracts/README.md` 重新生成所影响的 Gateway schema 并核对 unrelated 路由无漂移。
**现有测试基线：** `8dcb2cfdf3` 的 `test_group_v1_contract.py` 已有两处断言与当时 schema 不符（GET 403 描述中的 `participant relation`、PATCH 字段集漏 `catalog_labels`）。实施时须按当前 owning contract 分别核对并报告，不能把旧失败当作新回执已验证，或删除校验来换取 GREEN。

- [ ] **提交：** `feat(bcs): expose the group A2A setting through existing management APIs`。

## T3 · 在普通宿主提供唯一的公开 HTTP Card 投影

**文件。** 复用 T1 的 Group Core 严格读快照；新增 `crates/service-api/bcs-service-api/src/application/group_publication.rs` 与 `crates/application/v1/bcs-app-group/src/publication.rs`。在 `crates/contracts/bcs-protocol/src/http/group_a2a_card.rs` 新增共享的纯 wire 编码（向 `http` 模块注册）；修改 `crates/adapters/http/bcs-api-http/src/v1/mod.rs`，新增同目录 `group_a2a/card.rs`、`group_a2a/mod.rs`。普通宿主改 `crates/bootstrap/bcs/src/{config/root.rs,config/validation.rs,server/resource_builders.rs,server/server_run.rs}`，配置类型新增 `config/group_publication.rs`；在 crate 的 `mod.rs` / `Cargo.toml` 注册依赖，不打开 `dist-direct-a2a`。

**接口。** 把资格谓词固定在 `GroupPublicationService` 的实现内：任何未识别的枚举或损坏的原始数据返回依赖错误；禁止使用带 Active 缺省兜底的兼容展示解码器。异步 `GroupPublicationService::published(&self, group: &str) -> Result<PublishedGroup, PublicationError>`；`PublicationError::{NotPublished, DependencyUnavailable}` 是 application 合同。仅在 repo/core 内保留 T1 的 `ServiceResult`；application 用匹配同一读切面的已提交状态（含部署模式）映射出 `NotPublished`，读/解码失败映射为 `DependencyUnavailable`。前者 HTTP 404、后者 HTTP 503；只有前者能产生撤卡意图且仍须通过 T5 写栅栏。`PublishedGroup` 是与传输无关的 ID、展示名、labels、revision。共享 `http_group_card(public_base: &str, group_id: &str, display_name: &str)` 返回可序列化的强类型 Card 或 URL 错误；不依赖 Store/Runner。HTTP adapter 和 T5 在各自边界调用**同一个编码器**，不让 Group Core 构造 HTTP DTO。部署配置区分入口启用与目录写者是否放行，基址只取受信配置。

- [ ] **RED：** 新增 `crates/bootstrap/bcs/tests/group_publication_card.rs`；在真实普通宿主匿名 GET，使用注册了 `group-caller/v1` 支持的 `HttpA2aCardFetcher.fetch(card_url, false)`（trait `A2aCardPort`）经真实 HTTP 选接口。断言 `support=false`、private、DM、provisioning、Closed/Error/Inactive 均 404；三种 public normal 策略在有效发布时均可读，包括从无 LOCAL 模板的 Chat；坏库不变成 404。历史 public normal 群即使仍处于 provisioning 或 ID 不合格也已回填 true，但不得出卡。直接篡改 Host/转发头不能改变基址；验证白名单边界 ID 正常生成基址；非法历史 ID 不出卡、不开新操作。不要以仅 BCS 进程内的 URL 编码测试代替 T7。首次运行 `cargo test -p bcs --test group_publication_card`，应看到未挂载或 LOCAL 投影失败。
- [ ] **实现：** 在 composition root 校验公开基址：生产只接受外部 `https` 且无 userinfo/query/fragment、非内网/loopback；现有通用 URL guard 允许 HTTP，须另验 scheme。测试 profile 才可放行 loopback HTTP；普通 binary 使用 HTTPS Gateway 基址测试 TLS 终止。把 T2 合格 ID 作为一个路径段，不对旧 ID 做有损转码。固定非敏感简介和 skill，空展示名回退 ID，不序列化 Group.context、成员、旧 template 或它的 required extensions。不生成 `securitySchemes` / `securityRequirements` 或接口级安全要求，接口不声明 tenant。设置 `documentationUrl`；公开 Card 与 Fuse 源卡同一投影，按 URI 分别检查必需 U（`group-caller/v1`）和可选 P（`call-metadata/v1`），各出现一次并引用各自的版本化参数 Schema，不从历史 LOCAL 模板继承扩展，也不把请求 caller 放在 Card 或静态 params 中；接口 URL 不加方法名。读卡路由独立于管理 envelope、调用参数及执行配置；分别用现有 fetcher 的 `Accept: application/json` 和 `Accept: application/a2a+json` 断言对应 Content-Type、同一 Card 和 `Vary: Accept` 且不缓存已撤卡状态。

  ```python
  assert card['supportedInterfaces'] == [{'url': base + G, 'protocolBinding':'HTTP+JSON', 'protocolVersion':'1.0'}]
  assert card['skills'][0]['id'] == 'group.execute' and card['capabilities']['streaming'] is True
  for uri, required in [(U, True), (P, False)]:
      assert [e['required'] for e in card['capabilities']['extensions'] if e['uri'] == uri] == [required]
  assert not card.get('securitySchemes') and not card.get('securityRequirements')
  assert 'LOCAL' not in str(card) and private_context_marker not in str(card)
  ```

- [ ] **GREEN：** 重跑宿主入口；运行 `cargo test -p bcs-a2a-http --test conformance_card_fetch`。未配置 Bearer 的群客户端在支持 U 时能选取接口。负例：空扩展支持集合仍能下载原始 Card，但 `select_card_with_bindings` 拒绝不认识的必需扩展；不能把 U 加进通用全局 allowlist 来伪装支持。不要改动其他 Agent 的 Card 安全声明。
- [ ] **提交：** `feat(bcs): serve HTTP cards for opted-in public collaboration groups on the final HTTP binding`。

## T4 · 解析声明的调用方，挂载六类操作并预留执行接缝

**文件。** 协议取自[群调用方扩展 v1](group-caller.v1.md)（`U`）与[公开进展扩展](call-metadata.v1.md)（`P`）；对应的 [U 参数 Schema](group-caller.v1.schema.json) 和 [P 参数 Schema](call-metadata.v1.schema.json) 与本计划同目录。新增 `crates/service-api/bcs-service-api/src/application/group_a2a.rs`（调用方声明、操作、回复及执行服务合同）、`crates/application/v1/bcs-app-group/src/group_a2a.rs`（读取发布状态和未配置执行实现）、`crates/adapters/http/bcs-api-http/src/v1/group_a2a/{params.rs,operations.rs,errors.rs}`（wire 参数提取和路由）与 `crates/bootstrap/bcs/src/server/group_publication_wiring.rs`。另在 `crates/external-clients/bcs-a2a-http/src/group_client.rs` 新增显式选用的群调用包装器，在 `src/lib.rs` 导出入口。另改外层 `apps/gateway/src/gateway/community/adapters/web/_forward.py` 的该组 HTTP 转发路径（不是全局认证规则）。#4285 的 `group_rest.rs` 仅作操作/回复映射参考；不复制它的受信 `GatewayCaller` 中间件，不修改既有 Direct、Bot/Provider 客户端默认行为。

**接口。** 群 application 接收 `DeclaredCaller { id: String, name: Option<String> }`（非凭据、非可信主体）和不含身份副本的 `GroupOperation`。`GroupExecutionService::execute(&self, group: &GroupId, who: &DeclaredCaller, op: GroupOperation) -> Result<GroupReply, GatewayError>` 负责 Send、Stream、List、Get、Subscribe、Cancel；保留每个操作原有 messageId、分页、流/等待等参数。调用用例查 T3 发布状态后才调用接缝。`UnconfiguredGroupExecution` 不持有身份库、写 Store、队列或下游客户端；普通宿主不安装验证器或授权器，也不需要配置 grants。Send/Stream 的应用输入包括 `include_progress: bool` 以及原始 `message.contextId`，余下操作没有可改写的 progress 字段。不要把 `DeclaredCaller` 转为 `GatewayCaller` 或拼接成经认证的 Bot 身份。

- [ ] **RED：** 新增 `crates/adapters/http/bcs-api-http/tests/group_a2a_http.rs` 和 `crates/bootstrap/bcs/tests/group_a2a_call_params.rs`。使用 Bot 和未注册应用，无 token、无 tenant，覆盖全部六类标准操作；GET 不作为 subscribe 别名（同版 proto 注解差异见 spec §5）。recorder 应看到必需 caller.id 和可选 name，只按 id 区分调用方；拒绝字符串旧形状。请求没有协商 U（或只列旧 URI）须报 400 `ExtensionSupportRequiredError`；已协商但缺值、null、空白、类型错误、重复键/头、错误载体等报 400 `INVALID_ARGUMENT`。增加反例：Card.params 固定值、裸顶层字段、`message.metadata`、`?caller=` 或仅有 tenant 均不能充当 caller。
- [ ] **实现 wire：** 在 group adapter 解析 `A2A-Extensions` 的 URI 列表，以完整 URI 匹配 U；已协商后再解析参数。send/stream/cancel 从**请求级** `metadata[U]` 取对象；list/get/subscribe 无请求级 metadata，从单个 `BCS-Group-Caller-Params` 头解析 JSON 对象。先检测重复键和多载体，保留其他无关的 metadata；不得覆盖 caller、在标准请求上增加顶层字段或构造不能被 SDK 表达的 GET body。按标准处理方法、版本、媒体协商和错误（见 spec §5），同时保留限长和发布状态检查。未实现的 Push 配置和 extended Card 操作按能力映射拒绝；测试不能把普通无路由 404 当作通过。操作请求/响应首选 `application/a2a+json`，流请求也只在成功时返回 `text/event-stream`。群数据路径不查 Bot、不读授权名单、不需要默认租户。

  ```text
  A2A-Extensions: U                        # 六类操作；wire 上替换为完整 URI
  send:      request.metadata[U] = {"caller":{"id":"order-service","name":"订单服务"}}
  send with progress: activate U,P; request.metadata.includeProgress = true
  get/list:  BCS-Group-Caller-Params: {"caller":{"id":"order-service"}}
  agreed extension + valid caller + published + no executor -> 503 UNAVAILABLE
  valid extension request + unpublished -> 404; no executor call
  ```

- [ ] **Gateway 不得折叠歧义参数：** 仅群 A2A 操作在 `_forward.py` 构造转发 headers 字典**之前**，用原始 ASGI header 列表或 `getlist`（名字不区分大小写）检查单值 `BCS-Group-Caller-Params`。重复两次即使内容相同也按 spec §5 编码 400 / `INVALID_ARGUMENT` / `INVALID_CALL_PARAMETERS`，不得走 `_bundle` 的认证错误 401/管理 envelope，不发上游。BCS adapter 直连同样校验；`A2A-Extensions` 是列表，拆逗号、合并重复物理行里的 URI 后再转发，不得只取最后一行，也不把其他重复身份头的原有保护放宽。扩展 `apps/gateway/tests/integration/test_live_bcs_forwarding.py`：用原始 header 对（非 dict）发相同值/不同值/不同大小写两份 caller 头，断言 400 和上游请求数 0；U、P 分两行和单行逗号列表两种合法发送均能到达 BCS，返回 `GROUP_EXECUTION_NOT_CONFIGURED` 而非协商错误。
- [ ] **公开进展与 context：** 用两次发送（同 caller.id、不同展示名、同 Session.id、新 messageId）覆盖 `includeProgress` 省略、显式 true/false；无 P 时显式写字段不能静默吞掉，回 `CALL_METADATA_NOT_ACTIVATED`。以响应 `A2A-Extensions` 确认实际激活的 URI。订阅/取消/读历史不接受改写该选项；与 `historyLength` / `returnImmediately` 独立。模拟已受理 Task 首次接受时固定选项；true 只透出允许公开的阶段消息，false 仍有状态/Artifact/错误。首次未提供 context 时由可执行实现使用新 Session 的原 ID，续轮沿用原值并生成不同 Task.id；不能接受的 context 拒绝，不另建替代。未配置执行器测试两种开关均 503，前后 Session/Task 数不变。
- [ ] **统一协议错误：** 建立单一群 HTTP 错误编码器（包括 SSE 建连前）。逐行覆盖 spec §5 矩阵，断言 HTTP == 数字 `error.code`、`status`、`details[].@type/reason/domain`；标准 reason 与 BCS reason 分域。用一个 400 `EXTENSION_SUPPORT_REQUIRED`、一个 400 `CALL_METADATA_NOT_ACTIVATED` 和两个不同业务原因的 503 验证真实 SDK 解码。针对执行期才有的 Task/context 错误只验证映射或测试替身，不能由一期伪造持久记录。
- [ ] **SDK 路径：** 复用 `SendMessageRequest`、`CancelTaskRequest` 自带的请求级 metadata，群包装器按每次调用构造 `metadata[U]`；已有 U 则拒绝重复，不清掉其他扩展。发送选择进展时，激活 P 并写请求级 `metadata.includeProgress`；不把它塞进 caller 对象。群接口客户端显式使用协议版本、A2A 媒体类型与标准 POST subscribe，不沿用 SDK 的旧订阅回退。对没有该字段的 Get/List/Subscribe 用扩展头传对象（非 ASCII 以 JSON 转义），服务端与客户端按相同规则处理。协商与参数头仅限本次 group request，既不设为共享 HTTP 默认头，也不转发给下游 Bot。标准 `tenant` 仅来自目标接口声明，沿用目标路由规则；本期 group Card 不声明，调用样例不传，不加入 caller、去重身份或扩展对象。用 wire capture 核对 SDK 真正发出的键/头；同一 client 并发不同 caller 不串值，普通 Agent/RPC/Card GET 不多发参数。List 如无 SDK 便捷方法则用原始 HTTP 验证。

- [ ] **GREEN：** `cargo test -p bcs-api-http --test group_a2a_http`、`cargo test -p bcs --test group_a2a_call_params`、新增 `cargo test -p bcs-a2a-http --test group_call_params`（`crates/external-clients/bcs-a2a-http/tests/group_call_params.rs`），以及 `cargo test -p bcs-dist-gateway-http --test a2a`。一期开启群不创建任务、不返回历史结果，不按不同 caller 假装提供权限隔离。新增合同放入 `crates/test-support/bcs-test-support/src/contract/group_a2a.rs`，`conformance_*.rs` 显式调用中央 harness。
- [ ] **提交：** `feat(bcs): carry the declared caller in a versioned group A2A extension`。

## T5 · 同一 group ID 只允许一个 Fuse 写者，确认的是源卡

**文件。** 新增 `crates/service-api/bcs-service-api/src/port/repo/group_publication.rs`、`crates/services/bcs-group-store/src/publication_claim.rs` 与 `crates/services/bcs-fusion/src/group_publisher.rs`；修改 `crates/services/bcs-fusion/src/{core/card_sync.rs,lib.rs}`、`crates/external-clients/bcs-fuse-client/src/cards.rs`、`crates/bootstrap/bcs/src/server/{catalog_wiring.rs,lifecycle_wiring.rs}`。测试新增 `crates/services/bcs-fusion/tests/group_publisher_recovery.rs`，扩展 `crates/external-clients/bcs-fuse-client/tests/card_contract.rs` 和 `crates/bootstrap/bcs/tests/integration_fuse_cards.rs`。后者基线 peer 只记录请求，不证明 Fuse 的 merge/读回，不能作为 A4 的最终证据。

**接口。** 新增异步 `FuseClient::get_card(id: &str) -> Result<Option<CatalogSourceCard>, FuseClientError>`，源卡 GET 返回 `resource_type, card, labels, card_version`；仅已验证目标上的资源级 404 为 `None`，路由/权限/解码故障均为错误。repo 提供 `claim_due(limit)`、`begin_io(claim, op)`、`advance(claim, outcome)`；使用 DB 时钟，claim/attempt 绑定 `(env,target,id,desired_rev,mode_generation,epoch)`。`begin_io` 在当前代次和永久 ID 归属成立时记录尝试；`advance` 分开登记确定终结证据和确认**当前**意图。旧修订 ACK 可证明该次 IO 结束，但不能推进新 `verified_rev`。T3 application 的 `NotPublished` 才会走有守卫的撤卡，`DependencyUnavailable` 时不写目录。使用 T3 同一投影加目录 `groupId`、类型和完整 labels。

- [ ] **RED：** 两个发布实例竞争同一行；模拟已写远端但响应丢失、DELETE 确认后退出、旧 claim 晚 ACK、撤卡后旧 PUT 迟到。预置未知嵌套字段和必选 LOCAL extension。断言读失败不触发 DELETE、旧 ACK 更新 0 行且不清新意图、重启无需第二次编辑群。先跑 `cargo test -p bcs-fusion --test group_publisher_recovery`。必须分别注入 `begin_io` 后尚未 send 就崩溃、实际已 send 但 ACK 丢失；二者不可区分时都保留 uncertain。新增反向用例：Group 源卡已核对后再消费同 ID 的过期 Agent 清理通知，远端 DELETE 次数为 0。
- [ ] **实现状态机：** 用 DB 时间 CAS 领取，先落盘操作身份再发 HTTP；不锁事务等网络。claim 到期允许接管**核实**，不证明旧 HTTP 已停止。每次决定新的外部写之前重新取当前意图与快照。普通 v2 更新以完整受管字段 PUT；旧 LOCAL/未知残留的、且能证明归属的源卡走 `DELETE → 确认源卡不存在 → 重读最新意图 → 需要时 PUT → GET 核对`。对已知未执行操作安全重试；不把超时、lease 到期或单次 404 当作不可能有迟到写的证明。若记录无法证明是否送出/完成，持久 `uncertain` 隔离该 ID 的所有后续写；只读核对、退避告警、其他 ID 继续。Fuse 不提供 attempt 状态查询；缺少结算证据不得自动解封。按 T6 的人工流程排空并补证后才继续修复。

  ```text
  old rev11 PUT in flight -> rev12 OFF committed -> delayed rev11 PUT becomes visible
  no terminal evidence -> uncertain(rev11); verified_rev unchanged across restart; no compensating writes
  audited terminal/drain evidence -> GET source -> DELETE owned group -> GET resource 404 -> verify rev12
  ack(rev11, old_epoch) cannot satisfy verify(rev12); API stays closed throughout
  ```

- [ ] **两侧守卫、终身绑定：** 新增 `crates/services/bcs-group-store/src/catalog_id_owner.rs` 实现归属端口，由 bootstrap 为所有 v2 出口注入同一实例/后端。Agent/Group 的 v2 PUT/DELETE 都经同一个 `CatalogIdOwner` 写守卫：创建按 `(target_namespace,id)` 唯一插入、同 owner 幂等、类型/部署冲突拒绝；存在来源冲突先标 blocked，不能按“最后登记者”夺取。仅有权新建且目标排他并核实无冲突，或有已核验的历史导入证据，才可登记。删除/重试通知只能比较已有绑定，不能认领无主 ID；停用、清理、墓碑后不释放或自动换绑。迁移前冻结全部旧无保护写者和重试队列（含 Agent），排空已发请求、初始化双方历史归属；多个部署共享 Fuse 时须同用权威账本，否则隔离目录或禁止启用。新增 Agent 正常创建/清理不退化与两个方向迟到通知的合同测试。
- [ ] **隔离旧写者：** 将 `FuseCardSyncLifecycle` 的 `Resource::Group` 切为只唤醒持久写者或不消费；Agent 队列和正常 wire 协议不变，但须先通过上述守卫。新二进制支持「收集意图但暂停 Group 网络写」，供 T6 排空旧版本。v1、Fuse disabled 和暂停态均对 Group 产生 **0** 次 Fuse HTTP 请求。重启按 due 索引继续，分批最多 100，首版每个进程一次最多 1 个在途网络写；失败带上限退避，不用紧循环扫描全部群。记录 revision、步骤、退避、有限类别错误；不记录 token/卡正文。
- [ ] **GREEN：** 重跑 RED；`cargo test -p bcs-fuse-client --test card_contract`、`cargo test -p bcs --test integration_fuse_cards`。旧覆盖“public ManagerWorker 自动 PUT LOCAL”须区分：历史 public ManagerWorker 回填后替换为同 ID 的 HTTP Card，新 public ManagerWorker 未显式开启则不发布。历史 public Chat 无旧模板也应注册；管理员关闭或转私有才撤自有卡。原来的 Agent 变更、凭据脱敏和搜索断言保留。比较 GET 的业务 Card（只剥离目录额外 `groupId`）与公开 GET，并确认 labels 完整；PUT 202 不代替读回，`/index-status` 只作索引延迟观测。
- [ ] **提交：** `feat(bcs): reconcile group cards through one revision-fenced publisher`。

## T6 · 迁移未编辑的旧群，提供能中断和回退的操作流程

**文件。** 新增 `crates/tools/bcs-admin/src/group_publication.rs`、`crates/services/bcs-group-store/src/publication_scan.rs`、`crates/tools/bcs-admin/tests/group_publication_reconcile.rs`；修改 `crates/tools/bcs-admin/src/main.rs`、`crates/bootstrap/bcs/src/config/group_publication.rs`（T3 创建），更新 `docs/bcsfuse-catalog.md` 的切换/runbook。CLI 只管理本地进度、意图和审计输入；所有远端 PUT/DELETE 仍由 T5 的唯一写者执行。

**接口。** 新增 `bcs-admin group-publication reconcile --dry-run` / `--apply`、`group-publication withdraw` / `serve`、`group-publication settle` 和 `group-publication status`。必须显式绑定部署环境和目标目录；历史清单是部署方取得的、有归属证明的 ID 清单，按目标和摘要绑定。支持多次提交同一页、相同参数续跑；切换目标或更换清单不得沿用旧游标。没有清单也可报告本地可覆盖范围，不能报告“历史卡已清零”。

- [ ] **RED：** 用 101 个 ID 逼出第二页，分别预置未编辑的历史 public FSM/ManagerWorker（应换卡）、public Chat 无模板（应新发）、迁移后仍 public 但已 PATCH 关闭（不得再发）、已删除只在清单里的 Group、同 ID 的 Agent、来源不明和目标不匹配的记录。在第二页前重启；用旧基址发布过的开启群只改部署基址，不改群。先跑 `cargo test -p bcs-admin --test group_publication_reconcile`，RED 应重现漏扫第 101 条或错误处理同 ID 的写意图；实现后既不能漏掉第二页，也不能写外部资源。
- [ ] **实现：** 分页来源 = 当前 Group、墓碑、带依据的历史清单。以实际 `(env, group_id)` 索引 keyset 翻本地群，不做无界 OFFSET；事务内 upsert 本页待核对意图并推进 checkpoint，处理结果以逐群 T5 读回为准。基址指纹改变启新代次，为已发布群生成**新修订**而不动开关；滞留在旧基址配置的实例不能领取新代次工作。扫描收尾同时检查运行期间的正常写意图，不用扫描开始时拍下的旧 Card 覆盖在线修改。DB 更新扫描代次和目标基址指纹后，旧实例不能再以旧配置广告旧基址（拒绝提供陈旧投影或先排空旧版本流量）；切换验收从每个入口都应读到 B。目录扫描只读 `support_a2a`，不重跑 T1 的历史回填。dry-run 无远端写，不修改生产游标。
- [ ] **切换门槛：** 先停两类旧无保护 writer 的领取/重试并排空在途；在独占目标或目录维护窗口核对两类历史归属、绑定回执和墓碑，再让受 T5 守卫的写者运行。维护窗口本身不是永久的所有权保障。Fuse 没有按类型/所有者的条件 DELETE，**GET 看见 group 不是禁止其他写者插入同 ID 的锁**；无法证明该 ID 在写窗口属于本部署或可能与 Agent/其他租户共写时，拒绝写并列为 blocked，不以重试解决归属冲突。恢复日常写后，若存在独立写者仍能绕过账本则不允许切换；先隔离目标 namespace 或让所有进程共享该守卫。依赖 LOCAL 的消费者须迁移。只有明确批准的切换才解除 T5 的暂停；报告本地扫描数、远端读回数、未覆盖/冲突/未知数，单独列搜索索引进度。

  ```text
  no inventory + local scan complete => coverage=local_only, never cutover_complete
  confirmed owned legacy group + desired OFF => source absent (not LOCAL)
  foreign/ambiguous/agent ID => blocked, PUT=0, DELETE=0
  public base A -> B => same group/setting; HTTP and source Card converge to B
  ```

- [ ] **人工结算入口：** 新增受部署管理权限保护的 `bcs-admin group-publication settle`，必须给出目标 namespace、ID、attempt、旧 epoch 和可审计的证据引用。BCS 运维确认旧发送方已隔离且未发重试不可再发；目录 operator 提供可关联的接收端终结记录，或确认覆盖该请求所有入口与后端队列的维护排空记录。要求两方复核，记录操作者、时间和证据，不存凭据；仅按匹配的未决记录 CAS 写入 `settled_needs_reconcile`，不写 `verified_rev`。拒绝空证据、仅 GET/404、等待超时、错目标或已替换的 attempt；不提供 force-success。无法取得证据时持续报告未决，回退不能报“完成”。
- [ ] **部署回退：** `withdraw` 先在主库 CAS `serving → withdrawn` 并递增 generation，同时登记需续跑的全量撤卡扫描。新读卡/新调用立即见已撤回；不以自报参数读取或取消真实历史任务，后续权限方案另行定义。`begin_io` 在同一事务验证 mode/generation，禁止发新 PUT；此前已登记的旧 PUT 一律按在途义务处理。writer 不暂停，按最新代次、永久归属删除并读回；即使单群 `supportA2A=true` 或回退中再次改群，目标仍是 absent。进程重启从 control 和扫描游标继续，不因默认配置重开。仅在覆盖已确认且无未决/冲突时报告撤卡完成，再停 writer；初始模式为 `withdrawn`；首次开放或恢复均须管理命令 `serve` 以期望 generation 做 CAS，产生新代次并有界核对。`serve` 不等于开启 Fuse 网络写：未配 Fuse 时本地仍可提供 Card。
- [ ] **稀疏环境访问计划（T1 先建索引，T6 验真实扫描）：** 在 052/055 明确增加 `idx_groups_publication_scan`，索引键为 `bcs_groups(env, group_id)`（非唯一）；保留原 `(group_id, env)` 唯一键，不能把它当作等价的扫描索引；环境键固定为该扫描实例的权威环境，不从 caller/URL 取。起页查询 `WHERE env=? ORDER BY group_id LIMIT 100`，续页用 `WHERE env=? AND group_id>? ORDER BY group_id LIMIT 100`，游标不得按展示/编码后的 ID 排序；只有取完本页才按 public、kind 等过滤。墓碑/进度表使用同等环境前导键。SQLite `EXPLAIN QUERY PLAN` 和真 MySQL `EXPLAIN ANALYZE`（或计划加会话级实际扫描计数）检验起页/续页：索引以 env 等值定位、续页以 group_id 作范围，无全表扫描或临时排序。在大量其他环境 ID 交错、目标环境仅有少数群以及目标环境有 101 行的夹具上验证；扩大其他环境十倍，扫描记录数不能随之线性增加。返回 100 行不是扫描成本证据。
- [ ] **成本：** 正常 Card 读 1 次索引快照；普通已登记的 Group 变更新增 1 条意图 upsert，不做逐成员或节点访问；每次网络写另作有索引的 owner 校验与 claim/代次 CAS，首次归属登记额外 1 条唯一写。Agent 写者同样计量 owner 校验；无主或冲突时不访问远端写接口。扫描每来源每页 1 次 keyset 读、至多 100 个候选意图，竞争按 CAS 有界重试。用两实例和 101 行验证索引命中、批边界和连接释放；普通已存在源卡同形更新路径预期 `GET→PUT→GET`，旧卡替换最多另需 DELETE 及读回；故障不推进 verified。实测撤卡后重启、并发群 PATCH、迟到旧 PUT 和不带证据解封均不能使新 writer 发 PUT。保留 schema、模式、墓碑、永久 ID 绑定和未知记录。
- [ ] **GREEN / 提交：** 重跑 RED 和 T5 的故障套件；对 SQLite 与真实 MySQL 分别做中断续跑，检查 dry-run 与 apply 的目标相同，pending 不冒充 verified。提交 `feat(bcs): migrate and audit legacy group cards without rewriting other resources`。

## T7 · 从真实 Gateway 调用到未配置执行器，验证二期只换实现

**文件。** 新增 `crates/bootstrap/bcs/tests/{group_publication_sdk.rs,group_execution_handoff.rs}`、`scripts/e2e-test/group_publication_story.py`。扩展仓库根 `apps/gateway/tests/integration/test_live_bcs_forwarding.py`、`apps/gateway/scripts/test_live_bcs_forwarding.sh`：临时配置/身份/端口由 harness 注入，不改正式路由策略。Fuse 使用仓库根 `apps/bcsfuse/packages/search-core` 的通用 `create_card_router` + `sqlite_card_repository`，参见其中 `tests/test_card_management.py`；不要用仅收 Agent 的应用、搜索 mock 或 T5 的记录 peer 冒充目录读回。更新 `api-contracts/README.md`、新增 `api-contracts/a2a/group-publication.md`、回写 `docs/bcsfuse-catalog.md` 和本 spec 的实际交付证据。

- [ ] **RED：** 实建 `bcs` 普通 binary + 外层 Gateway 转发 + 临时通用 Fuse v2；先通过管理 API 新建私有群并验证单独 PATCH true 被拒；转 public 后验证仍未发布，再 PATCH true；由 operator 经已知 ID 读回 Fuse 源卡；普通客户端不持 operator 凭据，读取实际 Gateway 的 `/agent-card.json`，用真实 `HttpA2aCardFetcher` 和 T4 群包装器（共用 RestClient 的 HTTP+JSON/SSE 解码）请求。SDK 没有覆盖的 List 走原始 HTTP。固定发布基址为 Gateway 的监听地址，验证请求确实穿过 Gateway 而非直连 BCS。分别验证无 operator 权限不能读该目录管理接口、匿名可读 Gateway 公开卡、未注册的应用无 Bearer 和 tenant，支持 U 并提交 caller 对象（无 P 仍可调用；请求进展时另激活 P）；确认协商和参数经过实际 Gateway 到达群入口；不以已知 ID 的 operator GET 证明关键词搜索。离线分别测试生产配置拒绝公网 HTTP/loopback 和显式本地测试 profile 的例外；实机链路在隔离测试网络经 Gateway 终止 HTTPS，客户端信任测试 CA，绝不全局关闭证书或地址验证。只有测试 profile 可以把公布基址的地址设为 loopback。以真实 Gateway 路径回读合格 ID；含分隔符等不合格 ID 在管理端开启失败，Fuse 无 PUT，不靠 Gateway 对已解码路径做猜测。
- [ ] **GREEN A1–A5：** 验证 public 和 A2A 可分别关闭：public/false 无卡、public/true 同 ID 发布、改为 private 后开关清零且撤卡、再公开仍须显式开启；恶意 Host 不改 URL、无资格或撤卡后不再接受新调用；群调用参数错误为 400、已撤卡为 404，另区分快照故障与未配置执行器的 503；未授权的管理写和 Fuse operator 访问仍由原边界拒绝。用基线快照与调用后快照作差：群创建本身可能有初始 Session，只要求**调用新增为零**。原始 HTTP 检查状态、content type 与固定 JSON；用群包装器验证 send/stream/Task 操作得到带 `GROUP_EXECUTION_NOT_CONFIGURED` 的 typed detail；SDK 可将非标准 reason 映射为内部通用枚举，不能因此丢失 detail。后端快照失败的 503 reason 必须不同。断言无 Task/Session/去重/入队/下游变化，流响应不是 SSE；不启用也不创建分布式 namespace。再做一次源卡删除重建和旧 writer 故障场景；确认源卡、索引状态、未核实 I/O 分别记账。
- [ ] **GREEN A6：** 仅在测试宿主替换 `UnconfiguredGroupExecution` 为 recorder，复用同一份群配置、URL 和 messageId；用 `{"caller":{"id":"order-service"}}` 以及单独的可选 `includeProgress`，确认接缝收到 caller、进展选项和操作。模拟首次、续轮时回传相同 Session.id 为 contextId、不同 Task.id；用拒绝的 context 验证不替换 ID。换成另一 Bot 标识核对捕获值，确认没有合成 tenant 或 Bot 身份；不宣称这些值证明请求者身份或构成访问隔离。替身只返回合成响应，不读取真实 Task、不接真实 FSM；替换期间开关、目录版本不变且无额外 PUT。二期只为 StateMachine 接入执行服务，不把 Chat/ManagerWorker 请求交给 FSM；上线真实结果读取、订阅及取消的权限规则由专门方案定义。

**二期接入门槛（不计入一期 A6 GREEN）：** 以 [BCS Session 创建用例](../../crates/services/bcs-session/src/application/sessionmanagementserviceimpl_2.rs) 为唯一对外 context ID 分配方，复用 `new_session_id` 及 Session repo 在 `bcs_group_sessions`/registry 的持久化。#4285 `group_session_id` 会从 scope/message/shard 派生自己的 Sid，`strict_sid` 对续轮有格式要求；不能直接将替换服务返回的内部 Sid 当作既有 BCS Session.id。接入时须改执行端的来源判定/分片寻址，消费已提交的原生 ID，不另发对外 ID 或旁路权限检查。 原生生成器当前限制 group_id 最多 55 字符，而一期可公开 64 字节 ID；执行门槛须包含 55/56/64 边界，BCS Session 所有者须在原生 128 字符 Session.id 容量内支持这段范围并验证所有消费者，否则该范围不启用真实执行。不可截断、另发 Sid 或修改已发布 URL。真实存储验收：第一轮不传 context，查到且仅查到返回 ID 对应的一条群 Session；清空进程缓存/重启后，携同 ID 和新 messageId 再受理，只增加新 Task，两轮 Task 均引用该行；原消息重试不多建 Session/Task，错误群或未知 ID 不建替代记录。独立记录 Session 受理失败/丢回包的恢复和专门权限方案的验证结果；无此证据不得用 recorder 用例证明可接生产 FSM。

- [ ] **联合验证：** 用仓库锁定工具链、已安装的 BCS Python 测试依赖和隔离目录运行下列目标；`group_publication_story.py`（新增）负责启动/回收通用 Fuse fixture、配置普通 BCS 和 Gateway、驱动 SDK 测试或调用其已构建的测试入口，任一子进程/断言失败则非零退出。增加 live Gateway 配置时保持原脚本不带新参数也运行原回归，不因依赖缺失而静默跳过新 gate。

  ```sh
  # cwd: apps/bcs
  cargo test -p bcs --test group_publication_sdk --test group_execution_handoff
  cargo build -p bcs --bin bcs
  python3 scripts/e2e-test/group_publication_story.py --binary target/debug/bcs
  (cd ../gateway && bash scripts/test_live_bcs_forwarding.sh)
  (cd ../bcsfuse && python3 -m pytest -q packages/search-core/tests/test_card_management.py)
  BCS_BASE_REF=origin/dev bash scripts/ci/arch-check.sh
  bash scripts/ci/check-r25-conformance.sh
  cargo check --workspace --all-targets
  ```

- [ ] **合同与提交：** 沿 `api-contracts/README.md` 的源文件/生成物说明验证字段和路由；管理 API 保持 envelope，A2A 独立响应，不全局放宽验证器。Service API、协议 crate 的版本/依赖传播、集中 R25、已有 Agent 目录和 JSON-RPC 回归均须报告；架构脚本因工具缺失 `SKIP` 不能记绿。记录实际命令、运行版本、MySQL/真实 Fuse/外层 Gateway 是否验证、目录库存与未结算的部署前提，不用本地测试冒充上线。提交 `test(bcs): verify group A2A publication and the execution handoff end to end`。

## 验收对照与停止线

| Spec | 第一责任任务 | 最小可复核证据 |
| --- | --- | --- |
| A1 配置与持久化 | T1、T2 | 断点 DDL/回填/封账；双实例缓存 no-op 不误报；坏 FSM 的两条管理入口可撤卡；两条升级链均验证 |
| A2 真入口无执行副作用 | T3、T4、T7 | 普通 binary + Gateway，operator 读回与客户端身份分离；wire 503 与 SDK 映射分别断言，调用新增记录为零 |
| A3 调用参数与边界 | T3、T4、T7 | 无 token 的 Bot/应用、必需 caller / 可选 includeProgress 分开协商、ErrorInfo 分域、真实 Gateway 折叠前拒绝重复 caller 头且不误拒扩展列表；TLS、撤卡和管理鉴权回归 |
| A4 完整替换旧 Card | T3、T5、T6、T7 | 通用 Fuse 的源卡、labels 与类型读回；旧 public ManagerWorker/FSM 换卡、public Chat 无模板也注册、已关闭卡撤下；两类写者双向迟到不误删 |
| A5 持久恢复与基址切换 | T1、T5、T6 | 已知故障恢复、未知写跨重启隔离及人工补证；持久撤回不复发 PUT、稀疏环境分页计划和扫描行数 |
| A6 二期只换执行实现 | T4、T7 | 一期 503 后重试同一消息，替身验证传参、进展与 wire；真实 Session 创建、持久读回及重启续轮另列为二期门槛 |

可以合并设计或完成功能测试，**不等于可以切生产目录**。MySQL 真链、实际目录归属、旧写者排空缺证据时分别记为未验证；未实施后续权限方案，不把调用方声明当作已验证身份，也不以本期参数透传和 503 验收替代真实任务访问的授权评审。
