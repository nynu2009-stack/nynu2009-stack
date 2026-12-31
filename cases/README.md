[Jimmy Lee](https://github.com/nynu2009-stack)　/　案例与评审资料

# 案例与评审资料

从一个具体决定开始。像场是个人开源原型，客服与反馈案例是模拟演练。所有报价、测试结果和工单数据均为示例。

| 场景 | 先回答一个问题 | 可直接使用 |
| --- | --- | --- |
| [企业 AI 客服助手](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases/enterprise-support) | 省下 40 小时，为什么还要暂缓年付？ | [Excel 续费试算](https://github.com/nynu2009-stack/nynu2009-stack/raw/main/cases/enterprise-support/ai-renewal.xlsx) · [复审记录](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/%E9%9C%80%E6%B1%82%E5%8F%96%E8%88%8D/pilot-review.md) |
| [像场 Studio](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases/product-images) | 要 4 张图，只有 1 张合格，怎么计费？ | [验收单](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/cases/product-images/acceptance.md) · [定价试算](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/cases/product-images/pricing.md) |
| [用户反馈处理](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases/feedback-review) | 助手答对更多题，为什么还要暂停上线？ | [六题样本](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/RAG-%E7%9F%A5%E8%AF%86%E6%A3%80%E7%B4%A2/evidence-set.md) · [版本评审](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/Evals-%E8%AF%84%E6%B5%8B%E4%B8%8E%E9%AA%8C%E6%94%B6/release-check.md) |

## 企业 AI 客服助手

[完整案例](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases/enterprise-support)　·　[选套餐](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%AE%9A%E4%BB%B7%E4%B8%8E%E6%88%90%E6%9C%AC/plan-comparison.md)　·　[评估共建](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5/shared-service.md)　·　[演练恢复](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5/recovery-review.md)

<details>
<summary>展开 12 份材料与方法来源</summary>

| 方向 | 打开材料 | 查看原方法 |
| --- | --- | --- |
| 商业化策略 | [每月省下 40 小时，值得续费吗？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E7%94%A8%E6%88%B7%E4%BB%B7%E5%80%BC%E4%B8%8E%E4%BB%98%E8%B4%B9%E6%84%8F%E6%84%BF/renewal-value.md) | [客服试点基线](https://github.com/ravinder2in/AI-Governance-Framework/blob/197e6f2ba1581de67dcb22fa9470c9697426098c/examples/customer-support-assistant.md#L5-L24) |
| 商业化策略 | [按次还是包月？把三种报价放在同一张表里](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%AE%9A%E4%BB%B7%E4%B8%8E%E6%88%90%E6%9C%AC/plan-comparison.md) | [用量与硬上限](https://github.com/TinyPixls/githubCalc/blob/aa7237d89668423b0cbd21af9be23d39b7c8a8b0/README.md#L57-L69) |
| 商业化策略 | [试用激活率从 75% 升到 90%，该推新版吗？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%A2%9E%E9%95%BF%E4%B8%8E%E7%95%99%E5%AD%98/activation-denominator.md) | [两种分母](https://github.com/ash-webb/research-studio/blob/fbecf23f3e71e98e9cd8303424635894d21250c5/docs/AB-TESTING.md#L60-L75) |
| AI 业务转型 | [三个团队都要做知识库，值得统一建设吗？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5/shared-service.md) | [避免重复建设](https://github.com/uswds/uswds-savings/blob/4b5fc38347a776fd55cb070a7775f2f1e3515bad/README.md#L15-L18) |
| AI 业务转型 | [知识库更新后，助手为什么又答错了？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/RAG-%E7%9F%A5%E8%AF%86%E6%A3%80%E7%B4%A2/policy-regression.md) | [分段与检索诊断](https://github.com/cloudstreet-dev/Knowledge-Management/blob/22c1f0cf7274765bcf0cfa3701337517d3eb0f00/src/ch11-retrieval-augmented-generation.md#L485-L499) |
| AI 业务转型 | [恢复服务前，怎样对清 12 笔在途工单？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5/recovery-review.md) | [故障响应与整改跟踪](https://github.com/peterojo/incident-retrospective-template/blob/40bcae07a1bba9bb6b6c9278b455b5f17f4e8c53/README.md#L73-L112) |
| 产品决策 | [同一笔工单改了三次，应该扣几次额度？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/%E9%9C%80%E6%B1%82%E5%8F%96%E8%88%8D/billing-rules.md) | [规则正反例](https://github.com/kieranpotts/ideas/blob/901bff7969a51439285a6b4fc5f83980c928060c/ideas/TEMPLATE.md#L56-L106) |
| 产品决策 | [便宜的模型，算上人工改稿还便宜吗？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/Evals-%E8%AF%84%E6%B5%8B%E4%B8%8E%E9%AA%8C%E6%94%B6/model-selection.md) | [评测后选型](https://github.com/ankitvirdi4/awesome-llm-cost/blob/7b06b6ccc9c9cc484d949c05ce782fad614070bd/README.md#L237-L239) |
| 产品决策 | [试点第 30 天，继续、缩小范围还是暂停？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/%E9%9C%80%E6%B1%82%E5%8F%96%E8%88%8D/pilot-review.md) | [附条件批准与重新评估](https://github.com/priscila-chaves/ai-governance-workflow/blob/1bd7fd726bc70550d1e09ea8337cbcdcf430bc12/docs/operating-model.md#L83-L89) |
| 产品实现 | [一张工单等了 12 秒，时间花在哪？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/Agent-%E6%99%BA%E8%83%BD%E4%BD%93/case-trace.md) | [单次任务追踪](https://github.com/aglio-lab/llm-observability-tools/blob/12772044f5ab127b2450d5446628989613fe5309/README.md#L306-L307) |
| 产品实现 | [把五份试用记录整理成复盘清单](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/Skills-%E6%8A%80%E8%83%BD/support-test-debrief/SKILL.md) | [可用性复盘](https://github.com/RockefellerArchiveCenter/ux-templates/blob/019136149859a8d88bc41c02cf48e21b95ce4972/debrief-guide.md#L16-L24) |
| 产品实现 | [停用工单连接后，正在处理的任务怎么办？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/MCP-%E7%B3%BB%E7%BB%9F%E6%8E%A5%E5%85%A5/connector-pause.md) | [在途任务处置](https://github.com/Jimi-Ige/ai-governance-framework/blob/772f21394e89889248fd6dd1697c1d0dc9b3ae70/README.md#L99-L113) |

</details>

## 商品图交付与用户反馈

[个人原型源码](https://github.com/nynu2009-stack/xiangchang-product-studio)　·　[自动补图决策](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/%E9%9C%80%E6%B1%82%E5%8F%96%E8%88%8D/retry-decision.md)　·　[反馈助手接入边界](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/MCP-%E7%B3%BB%E7%BB%9F%E6%8E%A5%E5%85%A5/read-only-contract.md)

<details>
<summary>展开商品图交付的 6 份材料与方法来源</summary>

| 方向 | 打开材料 | 查看原方法 |
| --- | --- | --- |
| 商业化策略 | [一笔试单，怎样验证付费意愿？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E7%94%A8%E6%88%B7%E4%BB%B7%E5%80%BC%E4%B8%8E%E4%BB%98%E8%B4%B9%E6%84%8F%E6%84%BF/paid-pilot.md) | [需求检查清单](https://github.com/cloudstreet-dev/The-Vibe-Coder-s-Guide-to-Product-Management/blob/dc891aec3c4cba321074c124117d50c4811a2e3e/chapter-03-specs-and-requirements.md#L436-L456) |
| 商业化策略 | [补一张图，最多值得花多少钱？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%AE%9A%E4%BB%B7%E4%B8%8E%E6%88%90%E6%9C%AC/retry-economics.md) | [成本分项核算](https://github.com/troykelly/costs-this-much/blob/7a0161acceb0a53526aab39a4b694b29920be05b/frontend/src/pricingCalculator.ts#L214-L225) |
| 商业化策略 | [别把返工算成复购](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%A2%9E%E9%95%BF%E4%B8%8E%E7%95%99%E5%AD%98/second-order.md) | [指标复盘模板](https://github.com/cloudstreet-dev/The-Vibe-Coder-s-Guide-to-Product-Management/blob/dc891aec3c4cba321074c124117d50c4811a2e3e/templates/README.md#L301-L346) |
| AI 业务转型 | [只交付了一半，下一步由谁接手？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5/partial-delivery.md) | [部分结果处理](https://github.com/cloudstreet-dev/The-Vibe-Coder-s-Guide-to-Product-Management/blob/dc891aec3c4cba321074c124117d50c4811a2e3e/chapter-06-testing-quality.md#L375-L380) |
| 产品决策 | [是否默认自动补图？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/%E9%9C%80%E6%B1%82%E5%8F%96%E8%88%8D/retry-decision.md) | [决策记录模板](https://github.com/bcgov/bc-madr/blob/7e95d2d4577aecb57c2c05e8a8a8e560dc9f0ab7/bc-madr-template.md#L12-L47) |
| 产品实现 | [商品图交付复核 Skill](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/Skills-%E6%8A%80%E8%83%BD/image-delivery-brief/SKILL.md) | [功能规格模板](https://github.com/cloudstreet-dev/The-Vibe-Coder-s-Guide-to-Product-Management/blob/dc891aec3c4cba321074c124117d50c4811a2e3e/templates/README.md#L150-L187) |

</details>

<details>
<summary>展开用户反馈处理的 4 份材料与方法来源</summary>

| 方向 | 打开材料 | 查看原方法 |
| --- | --- | --- |
| AI 业务转型 | [检索到原文，回答就可信吗？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/RAG-%E7%9F%A5%E8%AF%86%E6%A3%80%E7%B4%A2/evidence-set.md) | [检索与回答分开评估](https://github.com/aglio-lab/rag-retrieval-tools/blob/1a81e0040965f631cf93fffceb51e3f4a2041428/README.md#L472-L482) |
| 产品决策 | [平均分上升，能否放行？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/Evals-%E8%AF%84%E6%B5%8B%E4%B8%8E%E9%AA%8C%E6%94%B6/release-check.md) | [智能体评测](https://github.com/aglio-lab/ai-agent-frameworks/blob/2731de3ad26b865be8e8dcf69dc10cbd3a6610c9/README.md#L415-L416) |
| 产品实现 | [什么时候值得拆成多个 Agent？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/Agent-%E6%99%BA%E8%83%BD%E4%BD%93/agent-handoff.md) | [多智能体分工](https://github.com/aglio-lab/ai-agent-frameworks/blob/2731de3ad26b865be8e8dcf69dc10cbd3a6610c9/README.md#L409-L413) |
| 产品实现 | [只读反馈接入的权限与验收](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/MCP-%E7%B3%BB%E7%BB%9F%E6%8E%A5%E5%85%A5/read-only-contract.md) | [工具与权限边界](https://github.com/aglio-lab/ai-agent-frameworks/blob/2731de3ad26b865be8e8dcf69dc10cbd3a6610c9/README.md#L406-L413) |

</details>

---

上述 22 份中文改编资料取材于 17 个项目。每份末尾均附原方法的固定版本、许可与改动说明。所选片段适用 CC0 1.0，未为第三方商标、外链项目或本仓库的其他文件授予许可。
