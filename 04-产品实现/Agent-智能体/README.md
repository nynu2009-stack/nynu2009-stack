[Jimmy Lee](https://github.com/nynu2009-stack)　/　[产品实现](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0)　/　个人原型

# Agent · 智能体

中文改编资料

- 企业客服助手　[一张工单等了 12 秒，时间花在哪？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/Agent-%E6%99%BA%E8%83%BD%E4%BD%93/case-trace.md)
- 用户反馈处理　[什么时候值得拆成多个 Agent？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/Agent-%E6%99%BA%E8%83%BD%E4%BD%93/agent-handoff.md)

## 商品图生成 Agent

[像场 Studio 源码](https://github.com/nynu2009-stack/xiangchang-product-studio)　·　[本地运行说明](https://github.com/nynu2009-stack/xiangchang-product-studio#本地运行)　·　[产品设计与验收](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases/product-images)

商家上传白底照，选定比例、场景和张数。原型接入 Dify Chatflow，显示节点进度，核对返回数量，提供预览和下载。运行需要自行配置 Dify 应用。

| 想了解的实现 | 对应位置 |
| --- | --- |
| 缺图时如何提示 | [张数核对](https://github.com/nynu2009-stack/xiangchang-product-studio/blob/main/netlify/lib/run-dify.mts#L54-L57) |
| 停止请求未确认时如何处理 | [异常状态与提醒](https://github.com/nynu2009-stack/xiangchang-product-studio/blob/main/app/page.tsx#L154-L162) |
| 如何防止同一个后台任务重复启动 | [任务领取逻辑](https://github.com/nynu2009-stack/xiangchang-product-studio/blob/main/netlify/functions/run-background.mts#L11-L17) |

## Multi-Agent · 多智能体协作

当不同任务需要独立判断，且每次交接都能定义输入、输出和复核责任时，再考虑把工作分给多个智能体。若固定流程已经能完成任务，先用同一组样本比较新增协作带来的改善能否抵消额外的等待时间与运行成本。

这部分用于架构选型，当前实例展示的是 Dify Chatflow 的单条生成流程。

[查看业务流程](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5)　·　[查看可复用技能](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/Skills-%E6%8A%80%E8%83%BD)

---

[产品实现](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0)　·　[按场景查找](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)　·　[回到主页](https://github.com/nynu2009-stack)
