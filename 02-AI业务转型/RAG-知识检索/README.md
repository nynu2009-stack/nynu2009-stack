[Jimmy Lee](https://github.com/nynu2009-stack)　/　[AI 业务转型](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B)　/　场景推演

# RAG · 知识检索

### 方法选编

- [关键词和向量检索的结果不同，先给模型看哪条？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/RAG-%E7%9F%A5%E8%AF%86%E6%A3%80%E7%B4%A2/hybrid-ranking.md)　评审混合检索时，复算权重怎样改变资料排序，并核对向量检索是否真正启用。
- [换检索方案，怎样用同一套题公平比较？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/RAG-%E7%9F%A5%E8%AF%86%E6%A3%80%E7%B4%A2/retrieval-benchmark.md)　比较检索、重排和图谱方案时，先固定题库，再用评分和查询成本选择参数。

### 案例与模板

- 企业客服助手　[知识库更新后，助手为什么又答错了？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/RAG-%E7%9F%A5%E8%AF%86%E6%A3%80%E7%B4%A2/policy-regression.md)
- 用户反馈处理　[检索到原文，回答就可信吗？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/RAG-%E7%9F%A5%E8%AF%86%E6%A3%80%E7%B4%A2/evidence-set.md)

## 整理用户反馈时，怎样判断问题以前是否出现过？

RAG 指检索增强生成。先从有权查看的资料中找出相关原文，再让模型根据证据组织回答。这里沿用[用户反馈处理](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases/feedback-review)的假设场景，尚未部署检索服务。

| 步骤 | 产品规则 |
| --- | --- |
| 明确范围 | 只检索指定公开项目中的反馈和已确认的处理记录。 |
| 找到证据 | 保留相似反馈的链接、日期和状态。先核对产品版本、触发条件与实际现象。 |
| 生成回答 | 输出候选关联和理由，能逐条点回原文。缺少依据时标记待核实。 |
| 人工复核 | 运营判断是否为同一个问题。相似度高不代表可以直接合并或关闭。 |

排查错误时分两步。已知原文没有被找到，先检查检索范围和召回。找到了原文却得出错误结论，再检查模型如何使用证据。

[外部系统的读取权限](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/MCP-%E7%B3%BB%E7%BB%9F%E6%8E%A5%E5%85%A5)　·　[设计评测样本](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/Evals-%E8%AF%84%E6%B5%8B%E4%B8%8E%E9%AA%8C%E6%94%B6)

---

[AI 业务转型](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B)　·　[按场景查找](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)　·　[回到主页](https://github.com/nynu2009-stack)
