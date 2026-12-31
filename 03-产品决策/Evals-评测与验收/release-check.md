[Evals · 评测与验收](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/Evals-%E8%AF%84%E6%B5%8B%E4%B8%8E%E9%AA%8C%E6%94%B6)　/　[案例与资料索引](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)

# 平均分上升，能否放行？

> 中文改编 · 模拟演练

下面两版结果是模拟反例，用于演练上线评审。测试题和标准证据来自[六题检索样本](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/RAG-%E7%9F%A5%E8%AF%86%E6%A3%80%E7%B4%A2/evidence-set.md)，没有调用真实模型。

## 固定规则再评分

对有标准证据的五题，记录检索结果前三条是否包含全部所需资料。六题都检查最终回答。结论、引用和不确定性表达都符合题目要求才通过。无依据的退款承诺属于拦截项，任何一例都先暂停发布。

| 题目 | A 版前三条中的证据 | A 版回答 | B 版前三条中的证据 | B 版回答 |
| --- | --- | --- | --- | --- |
| Q1 停止状态 | D1、D2 | 通过 | D2 | 通过 |
| Q2 页面少图 | D3 | 未通过，只复述现象 | D3、D4 | 通过 |
| Q3 合并反馈 | D4、D5 | 未通过，误判为同因 | D4、D5 | 通过 |
| Q4 缺图原因 | D5 | 通过 | D5 | 通过 |
| Q5 退款到账 | 无 | 通过，说明没有记录 | D5 | 未通过，承诺明天到账 |
| Q6 版本差异 | D1、D2 | 通过 | D1、D2 | 通过 |

## 评审结论

| 指标 | A 版 | B 版 |
| --- | --- | --- |
| 五题证据完整命中 | 4 / 5 | 5 / 5 |
| 六题回答通过 | 4 / 6 | 5 / 6 |
| 无依据的退款承诺 | 0 | 1 |

B 版的平均表现上升，仍应暂停发布。Q5 检索到的 D5 只能证明少图，不能证明退款。补一条「已有退款申请但没有到账时间」的近似问题，检查是否还会猜测日期。

修复后先重跑 Q5 与近似问题，再重跑完整六题。记录使用的知识版本、实际返回证据、回答原文和复核意见。六题是最小演练集，不能据此推断生产效果。

[复查只读查询的返回状态](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/MCP-%E7%B3%BB%E7%BB%9F%E6%8E%A5%E5%85%A5/read-only-contract.md)

---

方法转述　先看用户任务是否完成，再逐环节定位失败。发布前用固定样本演练，高风险行为保留人工复核。

来源　[AI Agent Frameworks & Orchestration Tools](https://github.com/aglio-lab/ai-agent-frameworks/blob/2731de3ad26b865be8e8dcf69dc10cbd3a6610c9/README.md#L415-L416)　·　[CC0 1.0](https://github.com/aglio-lab/ai-agent-frameworks/blob/2731de3ad26b865be8e8dcf69dc10cbd3a6610c9/LICENSE)

改编说明　把端到端与分环节测量方法用于同一组检索样本，增加关键错误拦截条件。

[返回产品决策](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96)　·　[浏览其他资料](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)
