[AI 业务转型](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B)　/　[RAG · 知识检索](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/RAG-%E7%9F%A5%E8%AF%86%E6%A3%80%E7%B4%A2)　·　[全部资料](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)

# 改了混合检索权重，为什么客服还是找不到规则？

> 中文节选整理　·　先证明向量检索有结果，再看有效证据有没有进入模型上下文。

## 原方法 · 两路召回，共同排序

项目按固定窗口切分文档，相邻片段保留重叠，尽量在语句边界断开。关键词检索从正文全文索引取回片段和标题。接入向量检索后，两路分数分别归一化，再按片段合并、加权排序。提示词要求回答以入选证据为限，缺少依据时说明情况。

## 版本核对 · 配置和真实结果要分开验收

这版默认最多返回 4 条，关键词权重 0.6，向量权重 0.4。仓库里的默认向量实现始终报告未启用，搜索结果为空。仅切换配置无法产生向量候选，需要接入实际检索服务并替换默认实现。

融合时，每一路的分数除以本路最高正分，最高分不为正时除以 1。同一片段按编号合并，缺少一路就把该路记为 0。最后按加权和排序。只有关键词结果时，在正权重范围内只改关键词系数，不会改变其排序。

## 自拟排查 · 换手机后，旧设备还占名额吗

假设 A 是登录指引，B 是设备解绑规则。为了看清排序，先只看第一名。下表使用自拟的归一化分数，向量列仅代表接入真实服务后的假设结果。

| 片段 | 关键词 | 向量 | 仅关键词，权重 0.6 | 双路 0.6 / 0.4 | 双路 0.3 / 0.7 |
| --- | ---: | ---: | ---: | ---: | ---: |
| A | 1.0 | 0.4 | 0.60 | 0.76 | 0.58 |
| B | 0.6 | 1.0 | 0.36 | 0.76 | 0.88 |

默认权重下，两路接入后两条并列。提高向量权重可以让 B 排到前面。**如果候选只有这两条，按默认上限 4 条，两条都会入选。** 只报告首位变化，无法证明模型多拿到了证据。

## 自拟验收 · 从错误答案倒查

1. **向量候选为空。** 用有已知命中结果的测试问题检查服务是否接入、索引是否更新。记录两路候选编号和分数，暂停调权。
2. **B 进了候选却没进前四。** 固定文档版本、问题和候选集，重放两组权重。检查正确规则进入前四的题数，同时复测精确编号查询，防止另一类问题退化。
3. **B 已在前四，仍然答错。** 查看实际送进模型的文字。若证据只说「解绑后释放名额」，没说明换机是否自动解绑，助手应先确认旧设备是否已解绑。若限定条件在下一段被截掉，先修分块和拼接。

在这三个例子中，第二类问题值得优先测试权重。评审时同时保留候选记录、实际引用和最终答复，才能判断改动发生在哪一步。

---

**原文与许可**　[SHICHEN-lgtm/Enterprise_RAG](https://github.com/SHICHEN-lgtm/Enterprise_RAG/blob/668b4ae8a946fc6e9f2489c35234488de4fde849/README.md#L108-L119)　·　第 108–119 行　·　[CC0 1.0](https://github.com/SHICHEN-lgtm/Enterprise_RAG/blob/668b4ae8a946fc6e9f2489c35234488de4fde849/LICENSE)

**同版核对**　[默认向量实现](https://github.com/SHICHEN-lgtm/Enterprise_RAG/blob/668b4ae8a946fc6e9f2489c35234488de4fde849/Enterprise_RAG/src/main/java/com/enterprise/qa/rag/NoopVectorRetriever.java#L9-L22)　·　[分数融合](https://github.com/SHICHEN-lgtm/Enterprise_RAG/blob/668b4ae8a946fc6e9f2489c35234488de4fde849/Enterprise_RAG/src/main/java/com/enterprise/qa/rag/RAGRetriever.java#L28-L75)　·　[默认返回数和权重](https://github.com/SHICHEN-lgtm/Enterprise_RAG/blob/668b4ae8a946fc6e9f2489c35234488de4fde849/Enterprise_RAG/src/main/resources/application.yml#L42-L53)

**改编说明**　中文节选整理，另核对同版默认向量实现、配置与排序代码。设备规则、分数和验收步骤均为自拟，没有运行检索服务。

[返回知识检索](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/RAG-%E7%9F%A5%E8%AF%86%E6%A3%80%E7%B4%A2)　·　下一篇　[两组问答都得 4.4 分，为什么先不选便宜的那组？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/RAG-%E7%9F%A5%E8%AF%86%E6%A3%80%E7%B4%A2/retrieval-benchmark.md)
