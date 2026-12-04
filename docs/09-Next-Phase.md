# 09 — 下阶段任务指导（Next Phase Guide）

| 属性 | 内容 |
|---|---|
| 文档编号 | NEXT-009 |
| 版本 | V1.0 |
| 状态 | 指导稿，实施前需在 `01-Project-Spec.md` 落实规则 |

本文件基于 `08-Quality-Review.md` 的评审结论，给出下一阶段的建议任务、优先级与关键设计决策。所有"必做"以外的拓展（驳回后重提、撤回）均来自 `raw_requirments.md §九 可选拓展功能`，实施前提是**不得破坏当前已通过验收的基础流程**。

## 1. 优先级总览

| 优先级 | 任务 | 依据 | 工作量 |
|---|---|---|---|
| P0 | 技术债清理（P2 三项） | 评审报告 §5 | 小 |
| P0 | 浏览器 UI 人工逐项验收 | 评审报告 §7.1 | 小 |
| P1 | 驳回后修改重提 | 原始需求可选拓展，价值最高 | 中 |
| P2 | 撤回申请 | 原始需求可选拓展 | 中 |
| P2 | 额外 HTTP 集成测试（httpx/真实 MySQL） | 原始需求可选拓展 | 小 |
| 不做 | 动态审批人、会签、转交、加签、通知、附件、移动端、微服务、通用流程引擎 | 原始需求明确排除 | — |

## 2. 任务 A：驳回后修改重提（P1，推荐优先）

### 2.1 需求原文

> 申请人修改被驳回的申请后重新发起完整两级审批；需**保留原审批历史**并**区分审批轮次**。

### 2.2 推荐方案：复用 Draft 作为可编辑态

为不破坏现有状态机与 CHECK 约束，推荐"驳回 → 回退为草稿 → 编辑 → 重新提交"的路径，而非新增中间状态：

```
Rejected --申请人发起重提--> Draft(current_step=NULL) --提交--> InProgress/First --...--> Approved/Rejected
```

理由：现有 `(status, current_step)` 五种合法组合的 CHECK 约束**无需改动**（重提只是把 Rejected 变回 Draft，两者都是 `current_step IS NULL`）；状态机主体逻辑（提交/审批）可复用。

### 2.3 必须新增的字段与迁移

1. **`requests.round`（INT，默认 1）**：标识当前审批轮次。
2. **`approval_histories.round`（INT）**：每条历史归属的轮次，用于"区分审批轮次"。
3. 迁移需新增 `0002` 号迁移，autogenerate 后人工检查默认值 `server_default=1` 与索引。

### 2.4 需要明确的规则决策（先写进 `01-Project-Spec.md`）

| 决策点 | 建议 |
|---|---|
| 重提入口 | 仅申请人可对 `Rejected` 申请发起"转为草稿"；已通过/审批中不可 |
| `submitted_at` 语义 | 保持"最近一次提交时间"——重提后再次提交时更新 |
| `version` 处理 | 重提/再次提交沿用现有乐观锁，version 继续递增 |
| 历史记录 | 重提本身是否写一条历史？建议写 `action='Resubmit'`（或复用 Submit 但带 `round=N`），需扩展 `action` CHECK 约束枚举 |
| 轮次展示 | 前端历史时间线按 `round` 分组或标注"第 N 轮" |

### 2.5 影响面清单

- **DB**：`requests.round`、`approval_histories.round`、`action` 枚举扩展。
- **Model**：`Request`、`ApprovalHistory` 加字段。
- **Schema**：`RequestPublic`、`HistoryEntry` 加 `round`；新增重提入参。
- **Service**：新增"重提为草稿"服务，复用 `submit`/审批逻辑。
- **前端**：详情页对 `Rejected` 申请人显示"修改并重提"入口；历史时间线标注轮次。

## 3. 任务 B：撤回申请（P2）

> 仅在审批未结束时允许申请人撤回，并明确状态及历史记录规则。

- 需新增状态值 `Withdrawn`（`current_step=NULL`），同步改 `requests.status_step` CHECK 约束与 `Status` Literal。
- 新增 `action='Withdraw'`，扩展历史 `action` 枚举。
- 权限：仅申请人、仅 `InProgress`（First/Second）可撤回；已通过/已驳回/草稿不可。
- 决策点：撤回后是否允许编辑重提（可与任务 A 合并考虑），建议"撤回后转回 Draft 可重提"以复用任务 A 机制。

## 4. 任务 C：技术债清理（P0，先做）

按 `08-Quality-Review.md §5` 处理：

1. **P2-1**：`services/users.py:29` 抽出 `MYSQL_ER_DUP_ENTRY = 1062` 常量，防御 `exc.orig is None`。
2. **P2-2**：`services/requests.py:18` 拆分 `require_owner_draft` 的 403/409 语义。
3. **P2-3**：`services/approvals.py` 统一 `comment = comment or None` 规范化空意见。

每项单独一个 commit（`refactor:`/`fix:`），改后跑 `uv run pytest` 确认 103 项仍绿。

## 5. 任务 D：验收遗留项（P0）

1. 浏览器人工走通完整闭环：注册→登录→创建→提交→一级通过→二级通过→历史；再走一遍任一级驳回。逐项对照 `01 §11` 的 12 条验收条件勾选。
2. 抽查越权/重复审批/非法状态变更（原始需求 §七"验收时还会尝试越权、重复审批、非法状态变更"）。
3. 将人工验收结果补进 `07-Development-Log.md` 第 5 阶段的"限制"说明。

## 6. 应对"小幅需求变更"的修改思路（验收会随机提出）

原始需求 §七 明确验收时会"随机提出一项小幅需求变更"。建议提前想清楚以下三类改动的落点，以便现场解释：

| 变更示例 | 改动落点（只说思路） |
|---|---|
| "通过意见改为必填" | 改 `ApproveInput.comment` 加 `min_length=1`（`schemas/request.py`）即可，Service 无需动 |
| "一级审批人驳回后可重新指定审批人" | 需在 `validate_approvers` 放行重提场景，并在 `submit` 前重新校验 |
| "增加审批人邮箱/通知" | 在 `users` 表加字段 + 迁移，审批写历史时联动通知（新 Service 方法） |

原则：**能改 Schema 解决的就不动 Service；动状态机必须先更新 CHECK 约束与 `01` 文档，再改 Service，最后改前端**——与现有"文档是权威来源"的约定一致。
