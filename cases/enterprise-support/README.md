[Jimmy Lee](https://github.com/nynu2009-stack)　/　[案例与评审资料](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)

# 企业 AI 客服助手，下一笔预算投在哪里？

> 模拟评审。这里用虚构工单、价格和测试结果讨论采购与自建，不涉及真实客户或公司系统。

客服团队每月处理 1,000 笔咨询，助手负责查找政策、起草答复，人来审核和发送。根据两周试点记录推算，每月能省 40 小时。第 30 天复审时，我会暂缓年付，只保留低风险问题的草稿功能，计费和退款问题先交还人工。

[查看试点复审记录](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/%E9%9C%80%E6%B1%82%E5%8F%96%E8%88%8D/pilot-review.md)　·　[下载续费试算表（Excel）](https://github.com/nynu2009-stack/nynu2009-stack/raw/main/cases/enterprise-support/ai-renewal.xlsx)

打开表格后改浅黄色输入格。月费按实际报价填写，修改用量后请同步核对套餐。

**试两次，看看什么会改变采购决定。**

1. 先只改排班。工时利用率从 50% 调到 60%，可调度时间多了 3 小时，月净价值从 −200 元变成 +40 元。
2. 恢复到 50%，再把月费改成 1,120 元，模拟年付打八折。月净价值变为 +80 元。现在只要可调度工时少于 14 小时，就又会亏。

## 如果你负责预算

| 可以带进会议的问题 | 建议先看什么 |
| --- | --- |
| 时间省在哪里？ | [续费测算](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E7%94%A8%E6%88%B7%E4%BB%B7%E5%80%BC%E4%B8%8E%E4%BB%98%E8%B4%B9%E6%84%8F%E6%84%BF/renewal-value.md)把维护和排班算进去，40 小时只剩 15 小时能重新利用，月净价值为 −200 元。 |
| 旺季还能用这个报价吗？ | [三种套餐](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%AE%9A%E4%BB%B7%E4%B8%8E%E6%88%90%E6%9C%AC/plan-comparison.md)用同一批工单比较。标准版月上限为 1,500 笔，平均月用量会掩盖旺季缺口。 |
| 客服改了三次，需要付四次钱吗？ | [扣量规则](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/%E9%9C%80%E6%B1%82%E5%8F%96%E8%88%8D/billing-rules.md)按首次成功交付核对，跨月、改稿和重复回执分别处理。 |

## 如果你负责自建

先确定[三个团队能否共建知识库](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5/shared-service.md)。只有业务团队真的能取消重复工作，才算减少投入。再用[同一百道题挑选模型](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/Evals-%E8%AF%84%E6%B5%8B%E4%B8%8E%E9%AA%8C%E6%94%B6/model-selection.md)，把人工改稿折成成本。自建与采购是两套方案，比较时要覆盖相同的业务范围和时间周期。

## 如果你负责上线

- **试用。** [两版激活率](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%A2%9E%E9%95%BF%E4%B8%8E%E7%95%99%E5%AD%98/activation-denominator.md)的分母不同，排序会反过来。用[试用复盘 Skill](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/Skills-%E6%8A%80%E8%83%BD/support-test-debrief/SKILL.md)区分操作受阻和记录中断。
- **质量。** [第 1,501 笔工单](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/RAG-%E7%9F%A5%E8%AF%86%E6%A3%80%E7%B4%A2/policy-regression.md)能检验助手是否连同例外条款一起检索。再从[一次 12 秒等待](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/Agent-%E6%99%BA%E8%83%BD%E4%BD%93/case-trace.md)判断要先优化哪个环节。
- **异常。** 看[如何暂停连接](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/MCP-%E7%B3%BB%E7%BB%9F%E6%8E%A5%E5%85%A5/connector-pause.md)，再用[12 笔在途工单](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5/recovery-review.md)演练恢复。系统能重新连接，只解决了其中一个问题。

---

[按主题浏览](https://github.com/nynu2009-stack)　·　[其他案例与方法来源](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)
