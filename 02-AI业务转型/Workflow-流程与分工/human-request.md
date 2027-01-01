[AI 业务转型](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B)　/　[Workflow · 流程与分工](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5)　·　[全部资料](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)

# 助手请人拍板时，要把哪些事说清楚？

> 中文节译　·　交给审批人一张能看懂的请求单，说明选项、后果和没人回应时的处理方式。

## 一张请求单要能回答五个问题

这份开放草案把智能体或流程调度器向人发出的询问称为「请求」。收到请求的人需要知道，谁在问、想让我决定什么、为什么现在问、有哪些选项、如果不回应会发生什么。

### 把信息分成两层

1. **必填信息。** 写明格式版本、请求编号、任务编号、交接编号和发起智能体。再写请求类型、交互方式、标题、具体问题、当前状态和创建时间。任务可能经历多轮审批，每次询问都要能对应到那次交接。
2. **推荐信息。** 补充背景、选项编号和名称、推荐选项与风险等级。分别标记流程是否被阻塞、是否必须由人回答。可附操作区域、交接资料位置、到期时间和更新时间。

请求类型说明需要人来做什么，交互方式说明怎样作答。除了批准、澄清、单选和多选，草案还列出核对清单、退回修改交接内容、接受风险、决定是否重试等类型。只需告知的消息也可以单独标明。

## 自拟示例 · 到期优惠能否延长

| 审批人看到的内容 | 本次填写 |
| --- | --- |
| 关联记录 | 任务 T-17，交接 H-03，请求 R-02，原报价 Q-17 |
| 谁来问，为什么现在问 | 续费助手提醒，原报价今天（周三）到期，客户把采购会议改到了周五 |
| 需要决定什么 | 是否同意将原报价延长至本周五 |
| 可选动作 | 批准延期、维持原期限、退回补充报价依据 |
| 没人回应时 | 到期后挂起报价，由客户经理跟进。系统不自动续期 |

**自拟验收方法。** 把请求单单独发给一位没看过聊天记录的同事。请他复述需要做的决定和超时后果，再根据任务编号和报价编号找回原报价。任一步做不到，就在对应字段补充信息。

---

**原文与许可**　[ChefChristoph/agent-request-handoff-contract](https://github.com/ChefChristoph/agent-request-handoff-contract/blob/4f700230ccffbbda7ae5ec7a4d3e513e489f8ab8/docs/request-object.md#L3-L64)　·　第 3–64 行　·　[CC0 1.0](https://github.com/ChefChristoph/agent-request-handoff-contract/blob/4f700230ccffbbda7ae5ec7a4d3e513e489f8ab8/LICENSE)

**改编说明**　节译请求的必填字段、推荐信息、五项检查和常见类型。用自拟的续费审批展示其中几项，另加验收方法。

[返回流程与分工](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5)　·　下一篇　[换班后，下一位同事如何接着做？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5/shift-handoff.md)
