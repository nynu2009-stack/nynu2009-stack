[需求取舍与优先级](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/%E9%9C%80%E6%B1%82%E5%8F%96%E8%88%8D)　/　[案例与资料索引](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)

# 是否默认自动补图？

> 中文改编 · 评审示例

评审状态为待验证。以下是针对商品图生成的模拟决策记录，尚未作为线上策略实施。

## 待决定的产品行为

商家请求 4 张，后台只返回 2 张。系统知道张数不足，却还不知道已有的图是否合格。此时就自动补图，可能会多消耗额度，也可能把同样的商品错误再做一遍。

| 可选做法 | 能解决什么 | 代价与约束 |
| --- | --- | --- |
| 默认自动补齐 | 用户不用再次操作 | 原任务状态不明时可能重复运行。若商品已失真，重试可能白费。 |
| 先交已有结果，再由用户选择 | 已有图片可先使用，用户决定是否接受额外时间与费用 | 增加一次确认，需要说清收费和保留时限。 |
| 异常全部转人工 | 有人核查争议和重复任务 | 处理时间和人工成本随着异常量增长。 |

## 本轮建议

先验证第二种。原任务状态未确认时不发起补图。遇到商品关键特征错误，先让人确认应修改哪些约束。对于明确缺图、已获重试授权且新增费用有上限的订单，再评估自动补做。

## 如何推翻这个选择

- 观察原任务已结束、商品保真已确认且仍有缺口的订单。记录建议补做后有多少商家主动确认，以及最终多交付几张图。
- 把单纯缺图和商品失真分开看。如果明确缺图的补图成功率长期高于[成本临界值](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%AE%9A%E4%BB%B7%E4%B8%8E%E6%88%90%E6%9C%AC/retry-economics.md)，再考虑对已授权的商家试行有限次数的自动补图。
- 只要出现未授权的额外收费或无法核对的重复任务，就停止扩大试用。

## 下一次评审保留的记录

| 决策负责人 | 复审日期 | 使用样本 | 暂缓方案 | 最担心的副作用 | 支持改判的新证据 |
| --- | --- | --- | --- | --- | --- |
| ____ | ____ | ____ | ____ | ____ | ____ |

[对照异常交接表](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5/partial-delivery.md)　·　[查看已有原型](https://github.com/nynu2009-stack/xiangchang-product-studio)

---

方法转述　从待决问题和约束出发，记录候选方案、选择理由、正负影响及验证办法。

来源　[BC-MADR](https://github.com/bcgov/bc-madr/blob/7e95d2d4577aecb57c2c05e8a8a8e560dc9f0ab7/bc-madr-template.md#L12-L47)　·　[CC0 1.0](https://github.com/bcgov/bc-madr/blob/7e95d2d4577aecb57c2c05e8a8a8e560dc9f0ab7/LICENSE)　·　上游 [MADR 4.0.0](https://github.com/adr/madr/blob/2475fe1973f66a12aaf58a91d8fa7b42c0f5ea3d/template/adr-template.md) 采用[双许可](https://github.com/adr/madr/blob/2475fe1973f66a12aaf58a91d8fa7b42c0f5ea3d/LICENSE)中的 [CC0 选项](https://github.com/adr/madr/blob/2475fe1973f66a12aaf58a91d8fa7b42c0f5ea3d/LICENSE.CC0-1.0)

改编说明　把架构决策记录改编为产品取舍记录，增加成本约束、重审条件和反例。

[返回产品决策](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96)　·　[浏览其他资料](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)
