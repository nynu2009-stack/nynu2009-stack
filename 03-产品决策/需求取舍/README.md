[Jimmy Lee](https://github.com/nynu2009-stack)　/　[产品决策](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96)　/　评审示例

# 需求取舍与优先级

中文改编资料

- 企业客服助手　[试点第 30 天，继续、缩小范围还是暂停？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/%E9%9C%80%E6%B1%82%E5%8F%96%E8%88%8D/pilot-review.md)
- 企业客服助手　[同一笔工单改了三次，应该扣几次额度？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/%E9%9C%80%E6%B1%82%E5%8F%96%E8%88%8D/billing-rules.md)
- 商品图交付　[是否默认自动补图？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/%E9%9C%80%E6%B1%82%E5%8F%96%E8%88%8D/retry-decision.md)

## 先修缺图，还是先修商品失真？

以商品图原型为例。以下是比较处理顺序的方法，实际排期需要真实样本与影响范围。

| 观察到的现象 | 用户承担的后果 | 优先核实 |
| --- | --- | --- |
| 申请 4 张，只拿到 2 张 | 上架素材不够，还要补做 | 缺图频率、是否保留已有结果、补做耗时 |
| 翻盖杯画成了旋盖杯 | 用户若没发现，可能把错误信息展示给买家 | 关键细节失真率、人工发现难度、能否拦截 |
| 构图没有达到个人偏好 | 需要再调整一次创意 | 是否违反已约定的构图要求、是否能自行修改 |

若错误商品信息可能直接对外发布，优先考虑增加交付前复核。若已有可靠的人工复核，主要损失来自大量缺图，就先定位生成失败的环节。

记录一次取舍时，写清影响了谁、暂缓哪项需求，以及什么新证据会让团队调整顺序。

[确定验证指标](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/Evals-%E8%AF%84%E6%B5%8B%E4%B8%8E%E9%AA%8C%E6%94%B6)　·　[定位流程环节](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5)

---

[产品决策](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96)　·　[按场景查找](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)　·　[回到主页](https://github.com/nynu2009-stack)
