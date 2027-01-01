[AI 业务转型](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B)　/　[Workflow · 流程与分工](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5)　·　[全部资料](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)

# 主管已经点了批准，助手能告诉客户延期成功吗？

> 中文节译　·　把审批意见和业务执行分开，逐笔验证报价是否真的生效。

## 原方法 · 审批人需要知道五件事

这份开放草案把智能体向人发出的询问称为「请求」。审批人要能看出谁来问、要决定什么、为什么此刻需要决定、有哪些选项、放着不管会发生什么。

请求需要有格式版本、请求和任务编号、发起者、请求类型、交互方式、标题、问题、状态和创建时间。背景、风险等级、推荐选项、是否需要人工回应、是否暂停流程和失效时间可以补充在请求中。

## 版本核对 · 文档与校验规则有一处差别

文档把交接编号 `handoff_id` 列入必填示例，同一版本的 JSON Schema 定义了这个字段，却没把它放进强制清单。事件文档也分别列出「已记录答复」与「已应用答复」。这给产品验收留下两个问题，审批能否追溯到对应任务，批准后能否查到实际变更。

## 自拟审批单 · 一笔到期的续费报价

周三 16:30，续费助手发起请求 R-02，关联任务 T-17、交接 H-03 和报价 Q-17 第 3 版。报价当天 18:00 失效，客户采购会推迟至周五。销售主管可批准延至周五 18:00、维持原期限，或退回补充依据。逾期无人处理则原报价按时失效。此场景要求交接编号齐全，缺失就退回。

**本例只在报价系统确认新期限后，才通知客户延期成功。** 销售主管负责授权，客户经理负责跟进未完成的变更。

| 现场发生的事 | 系统动作与对外口径 |
| --- | --- |
| 主管批准，写入超时 | 标记待核，查原请求的执行结果。客户只能看到「正在确认」 |
| 等待期间出现第 4 版 | 按请求编号查变更记录。若正是本次延期且期限一致，确认生效。若是他人改价，暂停并重审 |
| 系统已确认延期，重复收到批准 | 沿用同一变更记录，避免再次延期或重复发送通知 |
| 原报价已过期，才收到批准 | 按失效请求处理，由客户经理重新发起报价 |

## 自拟验收 · 把批准记录与生效通知逐笔核对

假设主管批准了 50 笔，报价系统确认 47 笔、明确拒绝 2 笔、还有 1 笔状态未知。截至交班，已确认生效的占 47 ÷ 50 = 94%。状态未知的那一笔单独追踪。导出本批所有已发出的成功通知，逐条对照报价编号、批准版本和新期限。发现一条无生效依据的成功通知，就暂停自动通知，保留人工核对入口。

---

**原文与许可**　[ChefChristoph/agent-request-handoff-contract](https://github.com/ChefChristoph/agent-request-handoff-contract/blob/4f700230ccffbbda7ae5ec7a4d3e513e489f8ab8/docs/request-object.md#L3-L64)　·　第 3–64 行　·　[CC0 1.0](https://github.com/ChefChristoph/agent-request-handoff-contract/blob/4f700230ccffbbda7ae5ec7a4d3e513e489f8ab8/LICENSE)

**同版核对**　[字段校验](https://github.com/ChefChristoph/agent-request-handoff-contract/blob/4f700230ccffbbda7ae5ec7a4d3e513e489f8ab8/schemas/request.schema.json#L5-L14)　·　[两类答复事件](https://github.com/ChefChristoph/agent-request-handoff-contract/blob/4f700230ccffbbda7ae5ec7a4d3e513e489f8ab8/docs/event-model.md#L26-L35)

**改编说明**　节译请求字段与五项问题，另核对校验文件和事件清单。报价版本、失效时间、责任划分及验收数据为自拟。

[返回流程与分工](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5)　·　下一篇　[夜班交接时，哪些退款决定可以留给 AI？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5/shift-handoff.md)
