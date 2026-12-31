[Workflow · 流程与分工](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5)　/　[企业 AI 客服助手](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases/enterprise-support)　/　[案例索引](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)

# 恢复服务前，怎样对清 12 笔在途工单？

> 中文改编 · 模拟评审 · 以下数据和处理结果均为虚构。

上午十点，客服主管暂停了助手的草稿写入。技术同事很快确认连接恢复，业务系统里却有 12 笔工单没有对完。现在点「全部重试」，最坏会发生什么？

## 先把暂停时的 12 笔锁定成一批

每笔只按暂停时最后可证实的状态分到一个组。不要把重试次数、回执数量当作工单数。本练习只使用模拟编号。

| 工单 | 笔数 | 暂停时已知的事实 | 第一次核查后的处置 |
| --- | --- | --- | --- |
| A01 至 A04 | 4 | 在队列中，未发出 | 取消队列中的旧任务，人工接手并确认，不计 AI 用量 |
| B01 至 B05 | 5 | 请求已发出，回执未知 | B01 至 B03 已保存且符合交付条件。B04 证实未保存，转人工。B05 仍待核实。 |
| C01 至 C02 | 2 | 已保存，页面未刷新 | 恢复原入口，确认可用，各记一次 |
| D01 | 1 | 同一草稿收到两次回执 | 核对原始草稿与账单，只确认一次交付 |

这里假设所有已交付草稿都符合[计费约定](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/%E9%9C%80%E6%B1%82%E5%8F%96%E8%88%8D/billing-rules.md)，且该批工单之前均未计费。人工处理不扣 AI 额度。

<details>
<summary>先自己算一遍，再展开核对</summary>

- 已确认交付 6 笔。B 组 3 笔、C 组 2 笔、D 组 1 笔。
- 已转人工 5 笔。A 组 4 笔、B04 1 笔。
- 状态未知 1 笔。B05 暂缓重发与记账。三类合计 12 笔。

十分钟后，B05 的成功回执到了。它指向一份可以打开、带依据的原草稿，未发生人工补做。更新同一行后，交付 7 笔，人工 5 笔，待核 0 笔。此时只新增一笔计费用量。

</details>

## 恢复有两道检查

**先核历史任务。** 每个编号能对应一次处置，未结任务已隔离，恢复后不会被旧队列自动重发。财务按唯一交付记录核账。若发现重复收费，保留更正凭据并交由有权限的人处理。

**再核新任务。** 用模拟单重放正常保存、超时后晚到、重复回执三种情形。确认每笔最多生成一条有效用量记录，客服在界面能看到正确状态，再由值班负责人批准小范围恢复。发现重复写入就再次暂停。

## 复盘会上留下能追踪的行动

| 优先级 | 要解决的问题 | 负责角色 | 期限 | 验收凭据 | 当前状态 |
| --- | --- | --- | --- | --- | --- |
| 当班 | 旧队列可能重发 | 值班工程师 | 恢复前 | 12 笔去向清单、队列检查结果 | 待验收 |
| 高 | 晚到回执可能重复记账 | 计费负责人 | 下一次放量前 | 三种回放结果和账单差异 | 待验证 |
| 常规 | 客服看不到待核状态 | 产品负责人 | 下次迭代评审前 | 客服能分辨等待、失败与待核的复测记录 | 待排期 |

可复制的复盘摘要　「发现时间 ____，首个信号 ____，受影响工单 ____，已交付 ____，人工接手 ____，待核 ____。暂停决定人 ____，恢复依据 ____，整改复查人及日期 ____。」

[回看连接停用时的操作](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/MCP-%E7%B3%BB%E7%BB%9F%E6%8E%A5%E5%85%A5/connector-pause.md)　·　[决定后续试点范围](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/%E9%9C%80%E6%B1%82%E5%8F%96%E8%88%8D/pilot-review.md)

---

方法转述　在复盘里分别记录发现问题的方式、处置步骤和后续措施。每个整改项要有负责人、完成期限、优先级和状态。

来源　[Incident Retrospective Template](https://github.com/peterojo/incident-retrospective-template/blob/40bcae07a1bba9bb6b6c9278b455b5f17f4e8c53/README.md#L73-L112)　·　[CC0 1.0](https://github.com/peterojo/incident-retrospective-template/blob/40bcae07a1bba9bb6b6c9278b455b5f17f4e8c53/LICENSE)

改编说明　按客服工单的保存状态重写复盘模板，新增交付与计费对账、恢复门槛和带答案的桌面演练。

[返回AI 业务转型](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B)　·　[所有评审资料](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)
