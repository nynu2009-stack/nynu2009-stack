[Jimmy Lee](https://github.com/nynu2009-stack)　/　[全部案例](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)

# 产品决策

**模型单价涨到三倍，为什么总成本反而可能下降？**

> 模拟评审　·　标准档和增强档都通过了质量和时延检查。从标准档换到增强档，每份草稿的生成费从 0.10 元涨到 0.30 元，每百份需要人工修改的数量从 14 份降到 4 份。

<details>
<summary>展开看我的判断</summary>

每百份草稿多花 20 元生成费，少改 10 份。只要每次改稿的人力成本达到 2 元，就能抵消差价。按每小时 80 元折算，分界点是 90 秒。如果每次要改两分钟，增强档每百份约省 6.67 元。若只要一分钟，我会选标准档。这里假定两档每次改稿同样耗时。

[核对百题选型记录](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/Evals-%E8%AF%84%E6%B5%8B%E4%B8%8E%E9%AA%8C%E6%94%B6/model-selection.md)

</details>

### [需求取舍与优先级](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/%E9%9C%80%E6%B1%82%E5%8F%96%E8%88%8D)

把本次允许的范围、暂缓的功能和重新讨论的条件写进同一份记录。

[第 30 天试点复审](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/%E9%9C%80%E6%B1%82%E5%8F%96%E8%88%8D/pilot-review.md)　·　[工单扣量规则](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/%E9%9C%80%E6%B1%82%E5%8F%96%E8%88%8D/billing-rules.md)　·　[是否自动补图](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/%E9%9C%80%E6%B1%82%E5%8F%96%E8%88%8D/retry-decision.md)

### [Evals · 评测与验收](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/Evals-%E8%AF%84%E6%B5%8B%E4%B8%8E%E9%AA%8C%E6%94%B6)

先列出只要出现一次就必须叫停的错误，再比较通过率、交付时间和人工成本。

[三档模型比选](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/Evals-%E8%AF%84%E6%B5%8B%E4%B8%8E%E9%AA%8C%E6%94%B6/model-selection.md)　·　[版本发布评审](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/Evals-%E8%AF%84%E6%B5%8B%E4%B8%8E%E9%AA%8C%E6%94%B6/release-check.md)　·　[商品图逐张验收](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/cases/product-images/acceptance.md)

---

[商品图人工验收方案](https://github.com/nynu2009-stack/xiangchang-product-studio/blob/main/docs/product-image-acceptance.md)　·　[验收如何影响成本](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%AE%9A%E4%BB%B7%E4%B8%8E%E6%88%90%E6%9C%AC)

[商业化策略](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5)　·　[AI 业务转型](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B)　·　产品决策　·　[产品实现](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0)
