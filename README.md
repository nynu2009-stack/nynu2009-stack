<p><a href="https://github.com/nynu2009-stack?tab=repositories"><picture><source media="(max-width: 740px)" srcset="https://raw.githubusercontent.com/nynu2009-stack/nynu2009-stack/main/assets/cover-mobile.svg?v=compact"><img src="https://raw.githubusercontent.com/nynu2009-stack/nynu2009-stack/main/assets/cover.svg?v=compact" width="100%" alt="Jimmy Lee 李金明 · 商业化产品经理 · AI 产品经理 · 8 年产品经验 · 浏览公开仓库"></picture></a></p>

评估一个 AI 产品时，我先问两件事。用户愿意为什么结果付费？算上复核和返工，这笔账还成立吗？

<p><a href="https://github.com/nynu2009-stack/nynu2009-stack/tree/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5"><picture><source media="(max-width: 940px)" srcset="https://raw.githubusercontent.com/nynu2009-stack/nynu2009-stack/main/assets/nav-value-mobile.svg?v=1"><img src="https://raw.githubusercontent.com/nynu2009-stack/nynu2009-stack/main/assets/nav-value.svg?v=1" width="50%" alt="商业化策略 · 付费意愿、定价与留存"></picture></a><a href="https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B"><picture><source media="(max-width: 940px)" srcset="https://raw.githubusercontent.com/nynu2009-stack/nynu2009-stack/main/assets/nav-transform-mobile.svg?v=1"><img src="https://raw.githubusercontent.com/nynu2009-stack/nynu2009-stack/main/assets/nav-transform.svg?v=1" width="50%" alt="AI 业务转型 · 流程分工与知识检索"></picture></a><br><a href="https://github.com/nynu2009-stack/nynu2009-stack/tree/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96"><picture><source media="(max-width: 940px)" srcset="https://raw.githubusercontent.com/nynu2009-stack/nynu2009-stack/main/assets/nav-decision-mobile.svg?v=1"><img src="https://raw.githubusercontent.com/nynu2009-stack/nynu2009-stack/main/assets/nav-decision.svg?v=1" width="50%" alt="产品决策 · 需求取舍与评测验收"></picture></a><a href="https://github.com/nynu2009-stack/nynu2009-stack/tree/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0"><picture><source media="(max-width: 940px)" srcset="https://raw.githubusercontent.com/nynu2009-stack/nynu2009-stack/main/assets/nav-build-mobile.svg?v=1"><img src="https://raw.githubusercontent.com/nynu2009-stack/nynu2009-stack/main/assets/nav-build.svg?v=1" width="50%" alt="产品实现 · Agent、Skills 与 MCP"></picture></a></p>

[企业 AI 客服助手](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases/enterprise-support)　·　模拟评审

每月省下 40 小时，我会先暂缓年付。扣除维护时间，再看排班表，能用来处理积压工单的只有 15 小时。按每小时 80 元算，比 1,400 元的月费少了 200 元。

[下载 Excel 试算表](https://github.com/nynu2009-stack/nynu2009-stack/raw/main/cases/enterprise-support/ai-renewal.xlsx)　·　[什么条件下值得续费？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E7%94%A8%E6%88%B7%E4%BB%B7%E5%80%BC%E4%B8%8E%E4%BB%98%E8%B4%B9%E6%84%8F%E6%84%BF/renewal-value.md)　·　[试点复审记录](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/%E9%9C%80%E6%B1%82%E5%8F%96%E8%88%8D/pilot-review.md)

<p><a href="https://github.com/nynu2009-stack/xiangchang-product-studio"><picture><source media="(max-width: 740px)" srcset="https://raw.githubusercontent.com/nynu2009-stack/nynu2009-stack/main/assets/case-study-mobile.svg?v=studio"><img src="https://raw.githubusercontent.com/nynu2009-stack/nynu2009-stack/main/assets/case-study.svg?v=studio" width="100%" alt="像场 Studio · 商品图生成原型 · 生成结束，就算交付了吗？"></picture></a></p>

[像场 Studio](https://github.com/nynu2009-stack/xiangchang-product-studio) 用一张商品白底照生成场景图。背景可以换成清晨的办公桌，保温杯的翻盖却不能变成旋盖。系统核对返回张数，商品是否保真，由人对照原图验收。

[交付与异常处理](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases/product-images)　·　[逐张验收单](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/cases/product-images/acceptance.md)　·　[补一张图划算吗？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%AE%9A%E4%BB%B7%E4%B8%8E%E6%88%90%E6%9C%AC/retry-economics.md)

<details>
<summary>看一笔模拟订单　·　要 4 张，返回 2 张，能上架 1 张</summary>

商家要 4 张图，模型返回 2 张，其中 1 张画错了杯盖。只看返回的图片，商品保真率是 50%。回到商家的原始需求，只兑现了 25%。

假设整单报价 12 元，按合格图计费则每张 3 元。若这次变动成本为 4 元，前一种方式留下 8 元，后一种亏 1 元。再多交付一张，能增加 3 元收入，但补图本身也有成本。

这是模拟试算，原型没有接入商家扣费。

[核对返回张数](https://github.com/nynu2009-stack/xiangchang-product-studio/blob/main/netlify/lib/run-dify.mts#L54-L57)　·　[查看逐张验收单](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/cases/product-images/acceptance.md)　·　[调整成本假设](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/cases/product-images/pricing.md)

</details>

---

[用户反馈助手](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases/feedback-review)　·　模拟评审中，新版从答对 4 题提高到答对 5 题，却在没有记录时承诺退款明天到账。[为什么暂停发布？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/Evals-%E8%AF%84%E6%B5%8B%E4%B8%8E%E9%AA%8C%E6%94%B6/release-check.md)

[全部案例与 22 份资料](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)　·　[个人作品集](https://nynu2009-stack.github.io/personal-portfolio/)　·　[讨论像场的产品设计](https://github.com/nynu2009-stack/xiangchang-product-studio/issues)

<details>
<summary>工作资料与项目来源</summary>

- [Agent Skills](https://github.com/nynu2009-stack/agent-skills)　收录写作、界面设计和网页演示技能。网页设计来自 [xiaopu-ai](https://github.com/xiaopu-ai/web-design)，文档转网页和网页演示来自 [Garden Skills](https://github.com/ConardLi/garden-skills)。
- [个人网站源码](https://github.com/nynu2009-stack/personal-portfolio)　包含商品图生成流程的交互示例。
- [从想法到上线](https://github.com/nynu2009-stack/idea-to-launch-kit)　参考项目，派生自 [hubooooooo 的原仓库](https://github.com/hubooooooo/idea-to-launch-kit)。
- 已归档的 [早期技能合集](https://github.com/nynu2009-stack/skills-daquan) 和 [网页设计规范](https://github.com/nynu2009-stack/web-design) 保留作版本参考。

</details>
