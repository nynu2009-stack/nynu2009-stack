<p><a href="https://github.com/nynu2009-stack?tab=repositories"><picture><source media="(max-width: 740px)" srcset="https://raw.githubusercontent.com/nynu2009-stack/nynu2009-stack/main/assets/cover-mobile.svg?v=tags"><img src="https://raw.githubusercontent.com/nynu2009-stack/nynu2009-stack/main/assets/cover.svg?v=tags" width="100%" alt="Jimmy Lee 李金明 · 商业化产品经理 · AI 产品经理 · 8 年产品经验 · 浏览公开仓库"></picture></a></p>

我做了 8 年产品，早期专注商业化，近 2 年牵头公司系统的 AI 化转型。

这里分享我的**开源项目和产品笔记**。我常从一个具体场景出发，想清楚用户愿意为什么付费，以及怎样判断 AI 交付的结果真的能用。

[定价笔记](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/notes/pricing.md)　 ·　 [像场 Studio](https://github.com/nynu2009-stack/xiangchang-product-studio)　 ·　 [Agent Skills](https://github.com/nynu2009-stack/agent-skills)

<p><a href="https://github.com/nynu2009-stack/nynu2009-stack/blob/main/notes/pricing.md"><picture><source media="(max-width: 740px)" srcset="https://raw.githubusercontent.com/nynu2009-stack/nynu2009-stack/main/assets/pricing-mobile.svg?v=flux"><img src="https://raw.githubusercontent.com/nynu2009-stack/nynu2009-stack/main/assets/pricing.svg?v=flux" width="100%" alt="01 商业化笔记 · 读一篇 AI 产品定价推演"></picture></a></p>

**商家要四张商品图，只拿到一张能上架的，该怎么扣费？**

我给同一笔模拟订单开了两张账单，分别按生成任务和合格图片计费。哪种规则更容易让商家接受？算上返工和人工复核，还能留下多少毛利？

[阅读定价推演](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/notes/pricing.md)　 ·　 [讨论这个案例](https://github.com/nynu2009-stack/xiangchang-product-studio/issues)

<p><a href="https://github.com/nynu2009-stack/xiangchang-product-studio"><picture><source media="(max-width: 740px)" srcset="https://raw.githubusercontent.com/nynu2009-stack/nynu2009-stack/main/assets/studio-mobile.svg?v=flux"><img src="https://raw.githubusercontent.com/nynu2009-stack/nynu2009-stack/main/assets/studio.svg?v=flux" width="100%" alt="02 像场 Studio · 打开商品场景图 Agent 仓库"></picture></a></p>

**把一张白底照变成商品场景图。** 商家选好比例、场景和张数，像场按 Dify 的实际进度展示生成过程。如果只返回一部分，界面会同时显示请求张数和实际张数，已有的图仍能逐张下载。

[项目源码](https://github.com/nynu2009-stack/xiangchang-product-studio)　 ·　 [张数校验](https://github.com/nynu2009-stack/xiangchang-product-studio/blob/main/netlify/lib/run-dify.mts#L55-L57)　 ·　 [人工验收](https://github.com/nynu2009-stack/xiangchang-product-studio/blob/main/docs/product-image-acceptance.md)

<p><a href="https://github.com/nynu2009-stack/agent-skills"><picture><source media="(max-width: 740px)" srcset="https://raw.githubusercontent.com/nynu2009-stack/nynu2009-stack/main/assets/skills-mobile.svg?v=flux"><img src="https://raw.githubusercontent.com/nynu2009-stack/nynu2009-stack/main/assets/skills.svg?v=flux" width="100%" alt="03 Agent Skills · 打开写作、设计与演示技能库"></picture></a></p>

**从一份产品方案到一场演示。** 我把写作、界面设计和网页演示整理成 5 个可以单独使用的技能。用 Claude Code、Codex 或 Cursor 做网页时，可以先写清字体、颜色和间距，再按这套规范生成界面。

[写作与改稿](https://github.com/nynu2009-stack/agent-skills/tree/main/writing)　 ·　 [网页设计](https://github.com/nynu2009-stack/agent-skills/tree/main/design/web-design)　 ·　 [网页演示](https://github.com/nynu2009-stack/agent-skills/tree/main/presentation/web-video-presentation)

---

<details>
<summary><strong>资料索引</strong>　 ·　 开源工具与参考项目</summary>

- [personal-portfolio](https://github.com/nynu2009-stack/personal-portfolio)　个人网站源码，包含一个演示商品图验收流程的交互案例。
- [skills-daquan](https://github.com/nynu2009-stack/skills-daquan)　早期技能合集，三个技能都已收录到 [Agent Skills](https://github.com/nynu2009-stack/agent-skills)。
- [web-design](https://github.com/nynu2009-stack/web-design)　网页设计规范。Fork 自 [xiaopu-ai](https://github.com/xiaopu-ai/web-design)。
- [idea-to-launch-kit](https://github.com/nynu2009-stack/idea-to-launch-kit)　从需求到上线的产品开发工具包。Fork 自 [hubooooooo](https://github.com/hubooooooo/idea-to-launch-kit)。

</details>

欢迎带着具体场景来聊。[讨论商品图交付](https://github.com/nynu2009-stack/xiangchang-product-studio/issues)　 ·　 [交流技能用法](https://github.com/nynu2009-stack/agent-skills/issues)
