[需求取舍与优先级](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/%E9%9C%80%E6%B1%82%E5%8F%96%E8%88%8D)　/　[企业 AI 客服助手](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases/enterprise-support)　/　[案例索引](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)

# 试点第 30 天，继续、缩小范围还是暂停？

> 中文改编 · 模拟评审 · 以下数据和处理结果均为虚构。

试点第 30 天，采购希望定下年费。按试点中两周的同班次记录折算，客服预计每月能省 40 小时。质检却发现，助手把「超出套餐后每笔 1 元」理解成了「没有月度上限」。如果由你主持评审，明天哪些功能还能用？

## 会议先做三个决定

| 要拍板的事项 | 这次的决定 | 依据 |
| --- | --- | --- |
| 明天是否继续使用 | 限定到已验证的低风险问答，全部由人审核 | 常规咨询与计费答复可以单独关闭。若无法隔离，先暂停整条流程。 |
| 能否回答价格和退款问题 | 暂停此类草稿，转交人工 | 质检拦下一条无依据的超额收费建议，不能靠平均分抵消。 |
| 是否签年付 | 暂缓，先核对可调度工时与月度账单 | 预计每月可利用工时价值为 1,200 元，月费为 1,400 元。 |

这 40 小时对应原来的试点范围。如果把计费和退款交回人工，能覆盖的工单数和维护时间也会变，下一轮需要重新计时。

## 用可重新安排的工时核对月费

按每月 1,000 笔工单、每笔节省 2.4 分钟估算，共节省 40 小时。扣掉维护 10 小时，剩下的 30 小时只有一半能重新排班。以每小时 80 元折算，月净价值为 15 × 80 − 1,400 = −200 元。

若其余条件不变，能重新安排 17.5 小时才打平。即使能排出 18 小时，月净价值也只有 40 元，一次额外培训就可能吃掉余量。节约的工时需要排班或外包账单作证，不能直接写成现金收益。

[下载 Excel 续费试算表](https://github.com/nynu2009-stack/nynu2009-stack/raw/main/cases/enterprise-support/ai-renewal.xlsx)　·　[查看成本假设](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E7%94%A8%E6%88%B7%E4%BB%B7%E5%80%BC%E4%B8%8E%E4%BB%98%E8%B4%B9%E6%84%8F%E6%84%BF/renewal-value.md)　·　[重算套餐费用](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%AE%9A%E4%BB%B7%E4%B8%8E%E6%88%90%E6%9C%AC/plan-comparison.md)

## 下次带什么证据回来

| 负责人 | 复审前交付 | 什么情况下改变决定 |
| --- | --- | --- |
| 知识运营 | 现行条款、失效记录和[五道回归题](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/RAG-%E7%9F%A5%E8%AF%86%E6%A3%80%E7%B4%A2/policy-regression.md)的结果 | 先让新旧版本、上限前后一笔都过关，再抽查新问题。任一严重错误都维持暂停。 |
| 客服主管 | 两周内按班次记录的工时去向、人工转接、返工和抽检结果 | 在相同质量要求下，确实有积压工单被消化，再上调可利用比例。 |
| 采购与财务 | 新范围的用量、最低可用报价和实际月费 | 重新测算淡旺季，只有保守情景也可接受，才考虑延长合同。 |

约定两周后复审。若模型、知识范围、连接权限或答复对象发生变化，提前复审。允许生成内部草稿的决定不自动延伸到直接对客发送。

## 假如供应商愿意打八折

假设年付后，每月账单从 1,400 元降到 1,120 元。工单量、维护时间和人力单价不变。现在签吗？

<details>
<summary>展开查看两种排班结果</summary>

| 每月实际能调度的工时 | 工时价值 | 扣除折后月费 |
| --- | --- | --- |
| 15 小时 | 1,200 元 | +80 元 |
| 13 小时 | 1,040 元 | −80 元 |

报价降了 280 元，但只要再少安排两小时，结果就从正变负。折后需要 14 小时打平。缩小试点范围后，我会先看实际能不能稳定排出这 14 小时，再核对旺季用量是否超过标准版上限。

即使预算过关，计费建议仍要通过单独的质量复测。折扣无法消除错误承诺的风险。

</details>

## 复制到下次评审

- 本轮选择　继续 / 限定范围 / 暂停
- 允许的任务 ____　必须转人工的任务 ____
- 最关键的证据 ____　仍有争议的假设 ____
- 负责人 ____　复审日期 ____　提前复审条件 ____
- 触发停止时由谁接手 ____　恢复前要补齐的证据 ____

[对照停用演练](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/MCP-%E7%B3%BB%E7%BB%9F%E6%8E%A5%E5%85%A5/connector-pause.md)　·　[检查恢复前的工单清单](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5/recovery-review.md)

---

方法转述　评审时给出明确的决定和整改条件。用途、数据来源或系统架构发生实质变化时，再评估原结论是否适用。

来源　[AI Governance Workflow](https://github.com/priscila-chaves/ai-governance-workflow/blob/1bd7fd726bc70550d1e09ea8337cbcdcf430bc12/docs/operating-model.md#L83-L89)　·　[CC0 1.0](https://github.com/priscila-chaves/ai-governance-workflow/blob/1bd7fd726bc70550d1e09ea8337cbcdcf430bc12/LICENSE)

改编说明　把一次审批改为试点后的分范围复审，加入质量否决条件、工时测算与责任人。

[返回产品决策](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96)　·　[所有评审资料](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)
