# Group as an Agent 第一期：群开放配置、HTTP 入口和 Fuse 注册

**状态：待书面评审；不是已实现合同。** 所有者：BCS Group 管理、Gateway HTTP adapter 与 Fuse 发布方。基线：`origin/dev` 的 `8dcb2cfdf3`（2026-12-01）。第二期参考：PR #4285 的 `6b95acbe2b`，不以该分支为第一期代码基线。

## 1. 交付边界

群管理员开启一个符合条件的 FSM 群后，即使没有 Worker、Connector、分布式协调 provider 或 FSM Runner，调用方也能从 Fuse 拿到**最终的 HTTP+JSON 调用基址**。用合法凭据访问该地址会到达真实 Gateway 路由；第一期明确回答「服务不可用」，不创建任何待执行工作。第二期只替换执行服务，不换 URL、不改群设置、不要求管理员重新开关或重新注册 Card。

| 选择 | 结果 |
| --- | --- |
| **采用：从 dev 扩展管理面；HTTP 协议层依赖可注入的执行服务。** | 把协议、认证、发布、撤销、历史卡迁移都留在第一期独立验收。执行服务未安装是正常部署状态，不是管理面启动失败。 |
| 不采用：保留 LOCAL 目录卡，等执行器就绪再换。 | 需要二次目录迁移，客户端无法提前对接最终协议。 |
| 不采用：先从 #4285 挂载整条链或临时转给单机群聊。 | 前者把管理操作绑定到运行时；后者会真的执行并产生另一套 Task、权限和重试语义。 |

不在本期：执行或排队、FSM 编译和工作流修订固定、下游节点授权、结果与历史存储、跨进程接管、D0 冻结或 provider 认证。也不新增另一套建群 API、Bot 身份、Fuse 资源类型、凭据签发产品或前端 UI。管理者通过现有 Group API 操作。

## 2. 当前事实与改动位置

- [Group 管理请求](../../crates/adapters/http/bcs-api-http/src/v1/openapi/dto/group.rs)目前没有逐群开关；其中 V1 normal create 在组装命令时固定为 private。保留这个默认和原有管理授权链，不能因为请求开放就偷偷把群改为 public。
- [Group store 的模板](../../crates/services/bcs-group-store/src/card_template.rs)给普通 ManagerWorker / StateMachine 生成 LOCAL 接口和必选 discovery 扩展；[Group/Card 快照](../../crates/services/bcs-group-store/src/card_snapshot.rs)是按环境、群 ID 的单行读取。[当前 Fuse 合同](../../docs/bcsfuse-catalog.md)只在通用 v2 目录发布 Group，v1 不发 Group。现有 [Card 同步](../../crates/services/bcs-fusion/src/core/card_sync.rs)按 ID 内存合并，有限重试，不能恢复进程丢失的通知。
- [dev 的分布式 Gateway router](../../crates/adapters/http/bcs-dist-gateway-http/src/lib.rs)提供旧 JSON-RPC；不能拿它的 Card 替代本期 HTTP+JSON Card。[普通 V1 装配](../../crates/adapters/http/bcs-api-http/src/v1/mod.rs)已有独立的 Agent 管理路由；[外层 Gateway 配置](../../../gateway/configs/application.yaml)将相应前缀转给 BCS，并不替 BCS 验证 A2A Bearer。新群路由必须能在普通 BCS 宿主挂载，而非只在 #4285 测试装配中出现。
- 约束：[BCS 架构](../../docs/arch/README.md)、[决策索引](../../docs/adr/README.md)、[API 合同](../../api-contracts/README.md)。BCS 拥有管理和发布策略；不改 Fuse 的搜索排序、目录写协议或外层 Gateway 的身份模型。

## 3. 开关与有效发布资格

**`supportA2A` 是管理员的选择，不是运行健康度，也不是 Fuse 同步回执。** HTTP 管理字段显式拼为 `supportA2A`，Rust/存储为 `support_a2a`。创建省略和历史行默认为 `false`；PATCH 省略保持，显式 `false` 关闭，`null` 或非布尔值拒绝；详情返回布尔值。沿用原生与 V1 创建、更新、详情的既有管理权限、版本冲突和响应封装；通过其他维护路径更新名称、成员或标签不得把开关重置。调用凭据、持有群 ID 或读取公开卡均不授予修改权限。

本稿提议将首批可开放对象限定为 **normal StateMachine**，不因过去有 LOCAL 模板就扩大到 ManagerWorker。Chat、DM 和 ManagerWorker 请求开启均拒绝，不影响它们原有建群、聊天和管理。允许管理员预先在私有或 provisioning 的 FSM 群保存 `true`：这是支持现有私有 create 的方式，返回值表示已配置，**不发布、不放开调用入口**。当管理员随后将群转为 public，或创建流程正式激活时，按当次提交的快照重新判断，无需再 PATCH 开关。

有效发布 = 已明确开启 ∧ normal StateMachine ∧ `visibility=public` ∧ `record_status=active` ∧ 群生命周期为 `Active` 或 `Completed`。`Closed`、`Error`、`Inactive`、已删除或条件不再满足都撤销；`Completed` 不等于删除群。资格不查询 Runner、运行队列或当前节点可执行性，也不以 Fuse 可用为条件。资格以权威存储已提交的同版快照为准，缓存或 Fuse 搜索命中不能单独授权。删除重建同 ID 不得继承旧开关或把旧写入当作新群的回执。

| 已提交变化 | Card GET / 新调用 | 通用 Fuse v2 的目标状态 |
| --- | --- | --- |
| 开启且有效发布 | Card 200；合法且获准的新调用第一期返回 503 | 同 ID 的新 HTTP Card |
| 私有且开启、关闭开关、不合格或删除 | Card 404；不能凭缓存的地址开始新调用 | 撤下该群的目录卡，不回退 LOCAL |
| 只改群展示名或 catalog labels | GET 从当前快照生成；不改 URL | 更新同一 ID，不注册第二份 Agent |
| 权威读取失败 | 返回依赖错误，不伪造 404 或可调用状态 | 重试，不把读错误翻译为 DELETE |

## 4. 一张 HTTP Card，两处读取

设 `G = /api/v1/collaboration/a2a/groups/{group_id}`。`GET G/agent-card.json` 对有效发布群提供无凭据的 `application/json`；调用操作本身必须鉴权。`supportedInterfaces[0].url` 是可信部署配置的**对外基址 + G**，不是 Card URL 或 `message:send` URL。群 ID 作为单个路径段编码；不信任请求的 Host、转发头或用户传入的 URL。启用新发布且公共基址缺失或无效时拒绝该配置，不把 loopback 或内部地址当作生产接口发布。

两个出口消费同一份类型化投影及同一版资格。公开字段仅含展示名（缺失用群 ID）、不含内部上下文的群功能简介、`group.execute` 技能、版本、`HTTP+JSON` / `1.0`、文本输入输出、流式协议声明和调用用的 HTTP Bearer 安全声明。`streaming=true` 表示该接口的协议形状，不保证此时有执行器；不支持 push、extended Card，不携带旧 required 扩展、成员、工作流内容、原始 Group.context、聊天历史、内部凭据。Fuse PUT 加目录用 `groupId`、`resource_type=group` 和完整的系统/自定义 [labels](../../docs/catalog-labels.md)，不把 Group 再注册为 Bot。原生群详情与本地模板存储不必删除；**对外没有 LOCAL 形态或双卡过渡态**。

以现有 [HttpA2aCardFetcher](../../crates/external-clients/bcs-a2a-http/src/card_fetch.rs) 作为消费者：它 GET Card 不附调用 token；配置 Bearer 后应能通过协议、扩展、URL 和认证声明校验，再由 [RestClient](../../crates/external-clients/bcs-a2a-http/src/client.rs) 向该基址发送请求。公开读卡与匿名执行是两件事。

## 5. 调用入口与二期接缝

| 路由（相对 G） | 第一期行为 |
| --- | --- |
| `POST /message:send`、`POST /message:stream` | 验证调用者、当前发布与 invoke 权限、请求方法及正文，再调用执行服务。默认实现返回 `503` / `UNAVAILABLE`。 |
| `GET /tasks`、`GET /tasks/{id}` | 保留列表和查询接口。有效发布群内，对有读权限的调用者，后端未配置时返回相同的 503，不伪造空列表或某个 Task 的状态。 |
| `POST /tasks/{id}:subscribe`、`POST /tasks/{id}:cancel` | 可接入真实 SDK；按 read 或 read+cancel 权限校验。缺执行服务返回 503，不启动 SSE、不假装取消成功。允许 #4285 的 GET subscribe 兼容入口，与 POST 同权。 |

调用面使用真实认证链解析 Bearer，得到可信 tenant 和 principal，不从 body/metadata 填充，不回退 Cookie、匿名身份或测试用全放行策略。宿主显式注入凭据校验和按群/操作授权；真实调用 profile 缺认证依赖则不能开启，**缺执行器则允许开启**。缺失或无效凭据返回 401；不应向该主体披露的群/任务返回 404；资源可见但操作未授权返回 403。当前群开关是新调用的必要条件，但不是 Task 归属证明。第一期没有历史 Task；二期撤卡要禁止新轮次，但已受理 Task 的重放/读/订阅/取消仍按当前所有权与操作授权，不能用「已撤卡」自动取消或封死恢复通路。

HTTP adapter 只调 application 服务。Group 管理服务负责授权写配置；公开 Card 服务只读发布快照；群操作服务只接收已解析的调用者、群、操作和协议映射后的数据。普通宿主注入「执行未配置」实现，二期才在 composition root 绑定 #4285 的受理、查询和执行实现。默认实现不分配 Sid/Tid、不开 Session、不写 Inbox/去重记录、不存正文、不发 Bot 请求；503 使用 `{"error":{"code":"UNAVAILABLE","message":"group execution is not configured"}}` 形状，不套管理 envelope。非法请求保留相应 4xx；无执行器也不能对流请求先发 `200 text/event-stream` 再报错。二期接通后，重发一期被拒的 messageId 不应命中一期留下的任务。

## 6. 旧目录切换与故障恢复

1. **事务内保存发布意图，事务外访问 Fuse。** 开关、资格、展示或标签的提交与该群的目标修订同事务落盘；删除保留撤销墓碑。通知只唤醒发布者。多实例上同一 `(环境, group_id)` 只有一个逻辑写者；每次尝试读取当前快照，确认结果受修订及领取身份约束。保留 Bot/Agent 原发布路径。网络或解码故障不得回滚开关或误报同步成功；重启、退避重试、修复后可收敛，无需再次编辑群。
2. **不假设 PUT 会替换整张卡。** [Fuse 对象递归合并](../../../bcsfuse/packages/search-core/src/search_core/core/card_management.py)，省略旧字段不会清除它。对确认归属本部署的旧 Group 卡，停旧写者并清空在途写后，先删除旧源卡再以同 ID PUT 完整新卡，读回校验；中途重启从持久意图继续。普通同形更新使用完整受管字段，不保留必选 LOCAL 扩展。读回是源卡验收，不等于搜索索引已经刷新。不得因 ID 碰撞、环境归属不明或 `resource_type=agent` 删除另一资源。
3. **迁移覆盖不再编辑的群。** 有界分页枚举本地 Group 和删除墓碑，与该部署的历史目录清单核对；默认关闭和不合格（包括旧 public ManagerWorker）的卡也要撤下。无法获得已删除群对应的目录清单时报告未覆盖范围，不宣告旧卡已清零。每批至多 100 个轻量 ID，逐群用索引快照，持久游标、限并发、退避；正常 Card GET 不逐成员或节点查询。部署基址变更须触发有界重新发布，不能只更新 GET。
4. **切换是有意的兼容性变化。** 先盘点使用 LOCAL 的消费者，部署新 schema 和暂停状态的新写者，停止并排空所有旧 Group writer，再启用新发布并核对。Fuse 未配置或为 v1 时不发送 Group HTTP 请求，不影响本地 Card/开关；不得静默改写另一个目录。远端超时可能已生效：未确认的旧 PUT 不得计为撤卡完成；在途事项结算后再按最新意图纠正。不能停止旧 writer、无法核对目标目录时，不宣布迁移完成。回退先关闭群入口、保留撤卡与核对能力；不靠旧二进制混跑重新发布 LOCAL。新增 SQLite/MySQL 迁移，不修改已提交迁移。

## 7. 验收与交接

| ID | 验收场景 | 必须观察到的结果 |
| --- | --- | --- |
| A1 | 用现有管理身份私有建 FSM 群并打开开关，再改为 public；用非管理身份重复 | 开关真实落盘且重启可读；私有时无卡，public 且 active 后发布；非管理写失败。PATCH 省略保持、false 关闭、null 拒绝，事务失败无发布意图。 |
| A2 | 不装 Worker/Connector/协调 provider，经实际宿主与 Gateway 读取卡并用真实 fetcher/client 访问 | Card 可选中唯一 HTTP+JSON 接口；合法授权请求得到裸协议 503。覆盖 send、stream、列表、get、subscribe、cancel；无 200 SSE、无 Task/Session/Inbox、无下游请求。 |
| A3 | 无凭据、跨主体/租户、伪造 metadata、关闭群后命中旧 Card 地址、权威库故障 | 分别验证 401、授权拒绝、无身份冒用、拒绝新调用和依赖错误；无一种情况因 Fuse 残留卡而放行。Agent 管理和 Direct JSON-RPC 不变。 |
| A4 | 预置未编辑的旧 LOCAL FSM、旧 ManagerWorker、不属于本范围的 Agent，以及带未知字段的 Group Card | 通用 Fuse v2 的真实读回：开启群同 ID 只剩新投影；未开启/不合格旧卡消失；Agent 不变，未丢合法 labels。索引滞后不当作写失败。 |
| A5 | 在本地提交后、旧卡 DELETE 后、PUT 回包前分别中断；旧 PUT 晚于关闭；变更公共基址 | 服务重启无需第二次修改群；最后一次意图胜出；不能把过期回包当作新修订成功。监控可区分待发、失败、结果未知、已核对与索引延迟。 |
| A6 | 二期在合同测试中替换默认执行服务，保留第一期写入的群和目录 | 使用同一设置、凭据、群 ID 和基址路由到替换服务；无需重发 Card 或迁移群。该替换测试不证明真实 FSM、跨进程恢复或 D0 已通过。 |

本次证据为 `dev` 源码、[Fuse Card 合同测试](../../../bcsfuse/packages/search-core/tests/test_card_management.py)及 #4285 协议对照的静态核对；A1–A6 均为后续交付门槛，不是已执行结果。实现时同步更新 [BCS API 合同](../../api-contracts/README.md)、[Fuse 发布合同](../../docs/bcsfuse-catalog.md) 和相应 OpenAPI/目录迁移说明；本稿不提前改写现行合同。
