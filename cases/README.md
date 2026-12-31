[Jimmy Lee](https://github.com/nynu2009-stack)　/　案例与评审资料

# 案例与评审资料

| 业务场景 | 要做的决定 | 目前进展 |
| --- | --- | --- |
| [商品图交付](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases/product-images) | 生成结果不完整时，如何验收，怎样算账？ | 有[可运行的个人原型](https://github.com/nynu2009-stack/xiangchang-product-studio)，定价为模拟试算 |
| [用户反馈处理](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases/feedback-review) | AI 可以读取和整理哪些内容？哪些动作仍由人决定？ | 假设场景，供产品评审使用 |

同一场景的原型、验收依据和试算放在一起。运行代码和安装说明保留在各自的项目仓库。

## 中文改编资料

可以从两个具体问题开始。以下数据和评测结果均为模拟，已有原型的实现另附源码。

- 商品图只交付了一半，平台要不要自动补做？先算[补图成本](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%AE%9A%E4%BB%B7%E4%B8%8E%E6%88%90%E6%9C%AC/retry-economics.md)，再看[三种处理方案](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/%E9%9C%80%E6%B1%82%E5%8F%96%E8%88%8D/retry-decision.md)，最后用[验收模板](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/Skills-%E6%8A%80%E8%83%BD/image-delivery-brief/SKILL.md)核对交付。
- 反馈助手答对了更多问题，为什么还要暂停上线？先看[六道测试题](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/RAG-%E7%9F%A5%E8%AF%86%E6%A3%80%E7%B4%A2/evidence-set.md)，再看[两个版本的评审结果](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/Evals-%E8%AF%84%E6%B5%8B%E4%B8%8E%E9%AA%8C%E6%94%B6/release-check.md)。

| 方向 | 打开材料 | 查看原方法 |
| --- | --- | --- |
| 商业化策略 | [一笔试单，怎样验证付费意愿？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E7%94%A8%E6%88%B7%E4%BB%B7%E5%80%BC%E4%B8%8E%E4%BB%98%E8%B4%B9%E6%84%8F%E6%84%BF/paid-pilot.md) | [需求检查清单](https://github.com/cloudstreet-dev/The-Vibe-Coder-s-Guide-to-Product-Management/blob/dc891aec3c4cba321074c124117d50c4811a2e3e/chapter-03-specs-and-requirements.md#L436-L456) |
| 商业化策略 | [补一张图，最多值得花多少钱？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%AE%9A%E4%BB%B7%E4%B8%8E%E6%88%90%E6%9C%AC/retry-economics.md) | [成本分项核算](https://github.com/troykelly/costs-this-much/blob/7a0161acceb0a53526aab39a4b694b29920be05b/frontend/src/pricingCalculator.ts#L214-L225) |
| 商业化策略 | [别把返工算成复购](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%A2%9E%E9%95%BF%E4%B8%8E%E7%95%99%E5%AD%98/second-order.md) | [指标复盘模板](https://github.com/cloudstreet-dev/The-Vibe-Coder-s-Guide-to-Product-Management/blob/dc891aec3c4cba321074c124117d50c4811a2e3e/templates/README.md#L301-L346) |
| AI 业务转型 | [只交付了一半，下一步由谁接手？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5/partial-delivery.md) | [部分结果处理](https://github.com/cloudstreet-dev/The-Vibe-Coder-s-Guide-to-Product-Management/blob/dc891aec3c4cba321074c124117d50c4811a2e3e/chapter-06-testing-quality.md#L375-L380) |
| AI 业务转型 | [检索到原文，回答就可信吗？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/RAG-%E7%9F%A5%E8%AF%86%E6%A3%80%E7%B4%A2/evidence-set.md) | [检索与回答分开评估](https://github.com/aglio-lab/rag-retrieval-tools/blob/1a81e0040965f631cf93fffceb51e3f4a2041428/README.md#L472-L482) |
| 产品决策 | [是否默认自动补图？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/%E9%9C%80%E6%B1%82%E5%8F%96%E8%88%8D/retry-decision.md) | [决策记录模板](https://github.com/bcgov/bc-madr/blob/7e95d2d4577aecb57c2c05e8a8a8e560dc9f0ab7/bc-madr-template.md#L12-L47) |
| 产品决策 | [平均分上升，能否放行？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/Evals-%E8%AF%84%E6%B5%8B%E4%B8%8E%E9%AA%8C%E6%94%B6/release-check.md) | [智能体评测](https://github.com/aglio-lab/ai-agent-frameworks/blob/2731de3ad26b865be8e8dcf69dc10cbd3a6610c9/README.md#L415-L416) |
| 产品实现 | [什么时候值得拆成多个 Agent？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/Agent-%E6%99%BA%E8%83%BD%E4%BD%93/agent-handoff.md) | [多智能体分工](https://github.com/aglio-lab/ai-agent-frameworks/blob/2731de3ad26b865be8e8dcf69dc10cbd3a6610c9/README.md#L409-L413) |
| 产品实现 | [商品图交付复核 Skill](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/Skills-%E6%8A%80%E8%83%BD/image-delivery-brief/SKILL.md) | [功能规格模板](https://github.com/cloudstreet-dev/The-Vibe-Coder-s-Guide-to-Product-Management/blob/dc891aec3c4cba321074c124117d50c4811a2e3e/templates/README.md#L150-L187) |
| 产品实现 | [只读反馈接入的权限与验收](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/MCP-%E7%B3%BB%E7%BB%9F%E6%8E%A5%E5%85%A5/read-only-contract.md) | [工具与权限边界](https://github.com/aglio-lab/ai-agent-frameworks/blob/2731de3ad26b865be8e8dcf69dc10cbd3a6610c9/README.md#L406-L413) |

每份资料末尾都列出所参考的具体版本、许可和改动范围。所选原始材料适用 CC0 1.0。该许可不自动覆盖资料中提到的其他项目、品牌或本仓库的其他文件。
