<p><a href="https://github.com/nynu2009-stack?tab=repositories"><picture><source media="(max-width: 740px)" srcset="https://raw.githubusercontent.com/nynu2009-stack/nynu2009-stack/main/assets/cover-mobile.svg?v=compact"><img src="https://raw.githubusercontent.com/nynu2009-stack/nynu2009-stack/main/assets/cover.svg?v=compact" width="100%" alt="Jimmy Lee 李金明 · 商业化产品经理 · AI 产品经理 · 8 年产品经验 · 浏览公开仓库"></picture></a></p>

我做了 8 年产品，早期专注商业化，近 2 年牵头公司系统的 AI 化转型。

什么样的结果值得用户付费？如果 AI 只完成了一半，余下的工作和成本由谁承担？

[商业化策略](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5)　·　[AI 业务转型](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B)　·　[产品决策](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96)　·　[产品实现](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0)

<p><a href="https://github.com/nynu2009-stack/xiangchang-product-studio"><picture><source media="(max-width: 740px)" srcset="https://raw.githubusercontent.com/nynu2009-stack/nynu2009-stack/main/assets/case-study-mobile.svg?v=studio"><img src="https://raw.githubusercontent.com/nynu2009-stack/nynu2009-stack/main/assets/case-study.svg?v=studio" width="100%" alt="像场 Studio · 商品图生成原型 · 生成结束，就算交付了吗？"></picture></a></p>

[像场 Studio](https://github.com/nynu2009-stack/xiangchang-product-studio) 用一张商品白底照生成场景图。比如，商家想把保温杯放到清晨的办公桌上。背景可以变，杯盖却不能从翻盖变成旋盖。

[交付标准](https://github.com/nynu2009-stack/xiangchang-product-studio/blob/main/docs/product-image-acceptance.md)　系统核对请求和返回的张数，商家可以先下载已有的图。商品有没有被改动，留给人对照原图验收。

[异常处理](https://github.com/nynu2009-stack/xiangchang-product-studio/blob/main/app/page.tsx#L154-L162)　用户点了停止，界面显示「已停止等待」。如果后台没有确认停止，界面会提醒用户先查任务状态，以免重复生成。

[商业化推演](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/cases/product-images/pricing.md)　如果按生成任务收费，商家可能为用不了的图买单。如果按合格图收费，平台能否覆盖重试和复核成本？

<details>
<summary>看一笔模拟订单　·　要 4 张，返回 2 张，能上架 1 张</summary>

商家要 4 张图，模型返回 2 张，其中 1 张画错了杯盖。只看返回的图片，商品保真率是 50%。回到商家的原始需求，只兑现了 25%。

假设整单报价 12 元，按合格图计费则每张 3 元。若这次变动成本为 4 元，前一种方式留下 8 元，后一种亏 1 元。再多交付一张，能增加 3 元收入，但补图本身也有成本。

这是模拟试算，原型没有接入商家扣费。

[核对返回张数](https://github.com/nynu2009-stack/xiangchang-product-studio/blob/main/netlify/lib/run-dify.mts#L54-L57)　·　[查看逐张验收单](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/cases/product-images/acceptance.md)　·　[调整成本假设](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/cases/product-images/pricing.md)

</details>

---

流程设计推演　·　[AI 可以整理用户反馈，应该允许它直接回复或关闭问题吗？](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases/feedback-review)

[案例与评审资料](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)　·　[全部仓库](https://github.com/nynu2009-stack?tab=repositories)　·　[讨论像场的产品设计](https://github.com/nynu2009-stack/xiangchang-product-studio/issues)

<details>
<summary>工作资料与项目来源</summary>

- [Agent Skills](https://github.com/nynu2009-stack/agent-skills)　收录写作、界面设计和网页演示技能。网页设计来自 [xiaopu-ai](https://github.com/xiaopu-ai/web-design)，文档转网页和网页演示来自 [Garden Skills](https://github.com/ConardLi/garden-skills)。
- [个人网站源码](https://github.com/nynu2009-stack/personal-portfolio)　包含商品图生成流程的交互示例。
- [从想法到上线](https://github.com/nynu2009-stack/idea-to-launch-kit)　参考项目，派生自 [hubooooooo 的原仓库](https://github.com/hubooooooo/idea-to-launch-kit)。
- 已归档的 [早期技能合集](https://github.com/nynu2009-stack/skills-daquan) 和 [网页设计规范](https://github.com/nynu2009-stack/web-design) 保留作版本参考。

</details>
