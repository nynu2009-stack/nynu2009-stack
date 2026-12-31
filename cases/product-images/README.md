[Jimmy Lee](https://github.com/nynu2009-stack)　/　[案例与评审资料](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)　/　商品图交付

# 像场 Studio · 商品图交付

[打开项目](https://github.com/nynu2009-stack/xiangchang-product-studio)　·　[本地运行说明](https://github.com/nynu2009-stack/xiangchang-product-studio#本地运行)　·　[讨论设计](https://github.com/nynu2009-stack/xiangchang-product-studio/issues)

| 评审问题 | 依据与边界 |
| --- | --- |
| 只返回部分图片，用户能做什么？ | 原型会[核对实际张数](https://github.com/nynu2009-stack/xiangchang-product-studio/blob/main/netlify/lib/run-dify.mts#L54-L57)，用户可以先下载已生成的图片。 |
| 点了停止，后台一定停了吗？ | [界面区分停止等待和停止确认](https://github.com/nynu2009-stack/xiangchang-product-studio/blob/main/app/page.tsx#L154-L162)。状态未知时，提醒检查运行记录。 |
| 平台自动重试会不会再跑一次？ | [同一个后台任务只领取一次执行权](https://github.com/nynu2009-stack/xiangchang-product-studio/blob/main/netlify/functions/run-background.mts#L11-L17)。用户重新提交会创建新任务。 |
| 杯盖画错了，能不能算交付？ | [人工验收方案](https://github.com/nynu2009-stack/xiangchang-product-studio/blob/main/docs/product-image-acceptance.md)将保真、规格和可下载性分开检查。使用[逐张验收单](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/cases/product-images/acceptance.md)记录结论。 |
| 按任务还是按结果收费？ | [两种报价对照](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/cases/product-images/pricing.md)只用于模拟。原型未接入面向商家的收费功能。 |
