[Jimmy Lee](https://github.com/nynu2009-stack)　/　[商业化策略](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5)　/　模拟试算

# 定价与成本

### 方法选编

- [缓存命中率提高了，为什么每月反而多花 810 元？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%AE%9A%E4%BB%B7%E4%B8%8E%E6%88%90%E6%9C%AC/prompt-cache-break-even.md)　按订单等待时间拆开算写入费和读取费，判断长缓存值不值得默认开启。
- [单笔预计可用金额多了 20%，销量最多能降多少？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%AE%9A%E4%BB%B7%E4%B8%8E%E6%88%90%E6%9C%AC/regional-proceeds.md)　把税费、平台实扣和内部预留拆开，算清调价后的销量门槛。

### 案例与模板

- 企业客服助手　[按次还是包月？把三种报价放在同一张表里](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%AE%9A%E4%BB%B7%E4%B8%8E%E6%88%90%E6%9C%AC/plan-comparison.md)
- 商品图交付　[补一张图，最多值得花多少钱？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%AE%9A%E4%BB%B7%E4%B8%8E%E6%88%90%E6%9C%AC/retry-economics.md)

## 先让两种报价可比

[打开可复制的定价试算表](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/cases/product-images/pricing.md)

假设商家需要 4 张图，全部合格时总价都是 12 元。若只交付 1 张，按任务收费的账单为 12 元，按合格图片收费则为 3 元。假设本次变动成本共 4 元，两种方式的贡献毛利分别为 8 元和 −1 元。

| 决策 | 需要核对的依据 |
| --- | --- |
| 按什么收钱 | 用户能否在下单前判断哪种结果会扣费？ |
| 能否继续重试 | 补图成功的概率、可能增加的收入和本次新增成本。 |
| 能否长期成立 | 把失败任务、退款、人工复核和交付成本一并计入，再按用户分组看复购。 |

数字仅作模拟，不代表真实订单或上线价格。贡献毛利尚未扣除固定成本。

[如何算合格张数](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/Evals-%E8%AF%84%E6%B5%8B%E4%B8%8E%E9%AA%8C%E6%94%B6)　·　[如何观察复购](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%A2%9E%E9%95%BF%E4%B8%8E%E7%95%99%E5%AD%98)

---

[商业化策略](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5)　·　[按场景查找](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)　·　[回到主页](https://github.com/nynu2009-stack)
