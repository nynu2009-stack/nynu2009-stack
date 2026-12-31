[Jimmy Lee](https://github.com/nynu2009-stack)　/　[产品决策](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96)　/　验收方案

# Evals · 评测与验收

中文改编资料

- 企业客服助手　[便宜的模型，算上人工改稿还便宜吗？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/Evals-%E8%AF%84%E6%B5%8B%E4%B8%8E%E9%AA%8C%E6%94%B6/model-selection.md)
- 用户反馈处理　[平均分上升，能否放行？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/Evals-%E8%AF%84%E6%B5%8B%E4%B8%8E%E9%AA%8C%E6%94%B6/release-check.md)

## 区分模型表现和业务交付

[商品图验收单](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/cases/product-images/acceptance.md)　·　[原型的人工验收手册](https://github.com/nynu2009-stack/xiangchang-product-studio/blob/main/docs/product-image-acceptance.md)

假设请求 4 张，返回 2 张，1 张保真且可交付，另 1 张画错杯盖。用两个不同的分母回答两个问题。

| 评测对象 | 计算方法 | 示例 |
| --- | --- | --- |
| 模型画对了多少 | 保真图数 ÷ 实际返回图数 | 1 ÷ 2 = 50% |
| 需求兑现了多少 | 可交付图数 ÷ 请求图数 | 1 ÷ 4 = 25% |

零返回时，商品保真率记为「无样本」。请求数大于零却没有交付，兑现率就是 0%。主动取消单独统计。

## 对照测试

比较两个版本时固定样本、比例和张数。保留失败任务和分歧样本，再比较改善是否来自模型、流程或人工干预。以上数据仅说明口径。

换成知识检索任务，可准备三类样本分别检查。资料足够时能否引用正确原文，资料冲突时能否指出分歧，没有依据时能否明确说明。

[知识检索场景](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/RAG-%E7%9F%A5%E8%AF%86%E6%A3%80%E7%B4%A2)　·　[交付结果对成本的影响](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%AE%9A%E4%BB%B7%E4%B8%8E%E6%88%90%E6%9C%AC)

---

[产品决策](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96)　·　[按场景查找](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)　·　[回到主页](https://github.com/nynu2009-stack)
