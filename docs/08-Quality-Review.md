# 08 — 代码质量评审报告（Quality Review）

| 属性 | 内容 |
|---|---|
| 文档编号 | REVIEW-008 |
| 版本 | V1.0 |
| 评审日期 | 2026-11-24 |
| 评审范围 | 全仓库，重点后端 `backend/src/app/` |
| 评审基准 | 《简易审批流系统—实习生开发任务书》`docs/raw_requirments.md` |
| 部署状态 | Docker Compose 已本地运行，三服务 healthy，健康检查 `database=ok` |

## 1. 结论（先看这里）

**系统完整满足客户原始需求全部必做项，后端代码质量高、无过度设计、无阻断性缺陷。** 仅发现 4 项次要（P2/P3）可读性与健壮性改进点，不影响验收。结论依据见下文逐项核对。

## 2. 需求满足度核对

| 需求章节 | 内容 | 结论 | 证据 |
|---|---|---|---|
| 3.1 | 注册/登录/JWT/当前用户/密码哈希/重复用户名 | ✅ | `services/users.py`、`core/security.py`；Argon2id + dummy-hash 防时序枚举 |
| 3.2 | 草稿 CRUD、字段、列表分页/筛选/搜索、我发起的/待我审批、删除限制 | ✅ | `services/requests.py`、`repositories/requests.py` |
| 3.3 | 固定两级串行审批、驳回意见必填、禁止跳节点/重复审批 | ✅ | `services/approvals.py` + `requests` 表 CHECK 约束 |
| 3.4 | 审批历史、同事务写入、升序稳定排序、不可改删 | ✅ | `_apply`/`submit` 同 `transaction`；`order_by(created_at, id)` |
| 3.5 | 防重复审批与并发覆盖（乐观锁） | ✅ | `advance_approval` 条件 UPDATE + `rowcount==1` 检查 |
| 3.6 | 统一异常处理、参数校验、错误码 401/403/404/409 | ✅ | `core/exceptions.py` 中间件 + BusinessError |
| 3.7 | 前端页面全闭环（注册→…→历史） | ✅ | `frontend/src/views/` 全量实现，浏览器可操作 |
| 四 | API 清单（14 个接口） | ✅ | `api/auth.py`、`api/users.py`、`api/requests.py` |
| 五 | ER 图、迁移、索引、并发说明 | ✅ | `docs/03`、`migrations/0001_initial.py` |
| 七 | 测试（第 3/4/7/8 项必须自动化） | ✅ | `test_approvals.py`、`test_security.py`、`test_draft_conflicts.py` |
| 九 | 可选拓展：Docker Compose | ✅ | `docker-compose.yml` + `docker-compose.dev.yml` |

**验收要求的自动化测试对应关系**：非当前审批人（`test_non_current_approver_cannot_operate`）、一级通过进二级（`test_first_approve_advances_to_second`）、历史写入失败回滚（`test_history_write_failure_rolls_back`）、重复/并发审批单胜者（`test_concurrent_approval_single_winner`、`test_approve_with_stale_version_conflicts`）——全部覆盖且断言数据库最终状态，不只断言 HTTP 码。

## 3. 过度设计评估

**结论：未发现有害的过度设计，整体设计克制且每一处都有对应需求或明确决策依据。**

逐项核查容易"过度"的地方：

| 设计点 | 是否过度 | 说明 |
|---|---|---|
| 分层 API→Service→Repository | 否 | 需求明确要求"后端有清晰的职责划分，避免把业务逻辑堆在 Router" |
| 错误码细分（13+ 个 code） | 否 | 需求要求"统一错误码"；细分提升可诊断性，成本极低 |
| CHECK 约束 + 服务层双重校验 | 否 | 需求要求"核心审批规则由后端校验"；DB 约束是最后防线 |
| 3 个复合索引 + EXPLAIN 说明 | 否 | 需求要求"主键、外键、必要索引的设计说明" |
| 103+28 项测试 | 否 | 需求要求关键业务自动化测试；覆盖与文档一一对应 |
| **草稿编辑/删除的 version 乐观锁** | **略超最低要求（可观察）** | 原始需求 3.5 只要求"审批"并发控制；对草稿引入 version 使前端必须携带 version 且每次编辑递增。属一致的可辩护扩展，非缺陷，但确是最接近"过度"的一处 |

## 4. 后端代码质量与可读性

**优点（应保持）：**

1. **分层与依赖方向严格单向**：API 只做接收/校验/调用，Service 管业务与事务，Repository 管查询持久化且不提交事务。与 `docs/02` 一致。
2. **事务边界清晰**：`services/transactions.py` 的 `transaction` 上下文管理器统一 commit/rollback，注释说明了"认证依赖可能已开启读事务"的语义。提交/审批的状态更新与历史写入确在同一事务。
3. **乐观锁实现正确**：显式在 WHERE 写 `version`、预期 `status`/`current_step`/审批人，`version+1`，仅 `rowcount==1` 才写历史，否则回滚 409。避开了 `version_id_col` 对显式 Core UPDATE 不生效的坑（`docs/02 §6` 已明示）。
4. **读后刷新避免脏数据**：`synchronize_session=False` 的 UPDATE 之后统一用 `populate_existing=True` 重新读取，`_apply`/`edit`/`submit` 返回的都是新鲜状态。
5. **安全细节到位**：登录用 dummy-hash 防用户名时序枚举；JWT 校验签名/exp/iat/iss/aud/type/sub，且再查用户存在；输入 `extra="forbid"` 且 `validate_by_alias` 禁止身份字段注入；异常中间件拦截 uvicorn 默认堆栈泄漏，只记 `type(exc).__name__`；密码 `repr=False` 不入日志。
6. **命名与类型规范**：PEP 8、Pydantic v2 泛型 `Page[T]`、`Annotated` 依赖清晰。

## 5. 问题清单

按严重度排序（无 P0/P1 阻断项）。

### P2 — 建议改进（影响可读性/健壮性，不影响正确性）

**P2-1 MySQL 错误码魔法数字 + `exc.orig` 裸访问**
`backend/src/app/services/users.py:29`
```python
if exc.orig.args[0] == 1062:
```
`1062` 是 MySQL 重复键错误码的硬编码，且未判 `exc.orig` 是否为空。当前锁定 MySQL 可运行，但建议抽常量（如 `MYSQL_ER_DUP_ENTRY = 1062`）并防御 `exc.orig is None`。属服务层承载了 DB 特有细节，也可考虑下沉到 Repository。

**P2-2 `require_owner_draft` 混合两种语义**
`backend/src/app/services/requests.py:18-22`
该函数同时抛 403（非申请人）与 409（非草稿）两类错误，名称 `require_owner_draft` 未体现"草稿态"这一半。建议拆成 `require_owner` 与 `require_draft` 两个断言，或改名 `assert_editable_draft` 并加注释。

**P2-3 审批通过的空意见被存成空串而非 NULL**
`backend/src/app/schemas/request.py:25`（`ApproveInput.comment` 无 `min_length`）→ `services/approvals.py:91`
通过时 `comment="   "` 会被 strip 成 `""` 并入库为 `""`，与"通过意见可空"的语义（应为 `None`）轻微不一致。建议在 `_apply` 内统一 `comment = comment or None` 规范化。

### P3 — 可选（风格统一，非问题）

**P3-1 health 端点用裸 `HTTPException`**
`backend/src/app/main.py:33` 抛 `HTTPException(503)` 而非 `BusinessError`，与其余代码风格略异；结果正确（`http_error` 处理器映射为 `HTTP_503`）。可保持现状。

## 6. 测试覆盖评估

- **后端 103 项**：覆盖状态机全流转、权限矩阵、事务回滚、并发单胜者（用真实双连接）、JWT 全异常矩阵、DB 约束（CHECK/FK/唯一/微秒精度）、日志脱敏、OpenAPI 契约。
- **前端 28 项**：组件（ApprovalActions 9、ApprovalHistory 4、RequestStatusTag）、auth store、http 封装、format 工具。
- **测试质量亮点**：并发/回滚测试断言"数据库最终状态 + 历史条数"，而非只断言 HTTP；`test_concurrent_approval_single_winner` 与 `test_update_and_delete_reject_changes_after_read` 用两个真实 `SessionLocal` 连接，能真实验证行锁/版本竞争。

## 7. 遗留项（非缺陷，记录在案）

1. 开发记录 `07 §5` 自述：浏览器 UI 人工交互未逐项验收，核心逻辑经组件单测 + 类型检查 + 生产构建 + HTTP 链路覆盖。建议验收时人工走一遍浏览器闭环。
2. 原始需求 §二 允许技术栈自选，本项目未用日志框架（仅 `logging` + 中间件），满足"后端记录异常"的最低要求。

## 8. 文档一致性

`docs/01–07` 与实现高度一致，交叉引用（状态机、错误码表、索引、事务边界）均可从需求定位到代码与测试，符合需求 §10"从需求定位到实现及测试"的验收要求。
