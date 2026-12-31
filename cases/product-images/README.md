[Jimmy Lee](https://github.com/nynu2009-stack)　/　[案例与评审资料](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)　/　商品图交付

# 商品图交付，怎样才算完成一单？

像场 Studio 是一个个人原型。商家上传一张商品白底照，选择场景和张数，再从生成结果中挑选能上架的图片。原型会核对返回张数，商品是否保真仍需人工验收。下文的计价方案用于模拟评审，原型没有向商家扣费。

[像场 Studio 源码](https://github.com/nynu2009-stack/xiangchang-product-studio)　·　[本地运行说明](https://github.com/nynu2009-stack/xiangchang-product-studio#本地运行)　·　[讨论设计](https://github.com/nynu2009-stack/xiangchang-product-studio/issues)

| 评审问题 | 依据与边界 |
| --- | --- |
| 只返回部分图片，用户能做什么？ | 原型会[核对实际张数](https://github.com/nynu2009-stack/xiangchang-product-studio/blob/main/netlify/lib/run-dify.mts#L54-L57)，用户可以先下载已生成的图片。 |
| 点了停止，后台一定停了吗？ | [界面区分停止等待和停止确认](https://github.com/nynu2009-stack/xiangchang-product-studio/blob/main/app/page.tsx#L154-L162)。状态未知时，提醒检查运行记录。 |
| 平台自动重试会不会再跑一次？ | [同一个后台任务只领取一次执行权](https://github.com/nynu2009-stack/xiangchang-product-studio/blob/main/netlify/functions/run-background.mts#L11-L17)。用户重新提交会创建新任务。 |
| 杯盖画错了，能不能算交付？ | [人工验收方案](https://github.com/nynu2009-stack/xiangchang-product-studio/blob/main/docs/product-image-acceptance.md)将保真、规格和可下载性分开检查。使用[逐张验收单](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/cases/product-images/acceptance.md)记录结论。 |
| 按任务还是按结果收费？ | [两种报价对照](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/cases/product-images/pricing.md)只用于模拟。原型未接入面向商家的收费功能。 |

## 相关评审资料

- [一笔试单，怎样验证付费意愿？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E7%94%A8%E6%88%B7%E4%BB%B7%E5%80%BC%E4%B8%8E%E4%BB%98%E8%B4%B9%E6%84%8F%E6%84%BF/paid-pilot.md)
- [补一张图，最多值得花多少钱？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%AE%9A%E4%BB%B7%E4%B8%8E%E6%88%90%E6%9C%AC/retry-economics.md)
- [别把返工算成复购](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%A2%9E%E9%95%BF%E4%B8%8E%E7%95%99%E5%AD%98/second-order.md)
- [只交付了一半，下一步由谁接手？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5/partial-delivery.md)
- [是否默认自动补图？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/%E9%9C%80%E6%B1%82%E5%8F%96%E8%88%8D/retry-decision.md)
- [商品图交付复核 Skill](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/Skills-%E6%8A%80%E8%83%BD/image-delivery-brief/SKILL.md)

[查看其他案例](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)
