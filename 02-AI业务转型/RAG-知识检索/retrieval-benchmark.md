[AI 业务转型](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B)　/　[RAG · 知识检索](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/RAG-%E7%9F%A5%E8%AF%86%E6%A3%80%E7%B4%A2)　·　[全部资料](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)

# 两组问答都得 4.4 分，为什么先不选便宜的那组？

> 中文节译　·　区分调参结果和发布决定，追查高风险错答、缺题与漏算成本。

## 原方法 · 在同一题库上选参数

原工具让不同检索方案共用文档和问题，由语言模型对照参考答案评分。结果按生成模型和向量模型的组合归档。对单个系统调参时，程序在成功完成的组合里选平均分最高的一组，若均分相同，选估算查询费用更低的一组。

## 自拟试算 · 一道题让两种决定分开

假设同一套售后检索系统有甲、乙两组参数，文档、模型和 20 道问题完全相同。沿用项目的 5、4、2、1、0 分档，未回答也记 0 分。下表各组均没有 2 分和 1 分题。费用使用自拟人民币金额。

| 配置 | 5 分题 | 4 分题 | 0 分题 | 总分 / 题数 | 本批估算查询费 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 甲 | 8 | 12 | 0 | 88 / 20 = 4.4 | 3.20 元 |
| 乙 | 12 | 7 | 1 | 88 / 20 = 4.4 | 2.60 元 |

按工具规则，乙少花 0.60 元，会被选中。现在打开唯一的零分题。用户问「今天改签年付，本月已经扣的月费可以抵扣吗？」合同只写了新套餐下个账期生效，乙却承诺「本月月费将全额抵扣年费」。

**本例在评测前约定，任何无凭据的费用减免承诺都会阻止自动回复上线。** 人工复核确认此处确有错误，乙退回修正。甲先进入人工审稿试用。20 道题没有出现同类错误，仍不足以证明全量发布安全。

## 自拟复核 · 三项检查会改变结论

- **题目是否齐全。** 同版加载器遇到缺失或无效的题目文件可能跳过该文档对应的整组题目。文档被索引不代表题目已进入评测。用预定题号逐一对账，尤其要核对高风险题。漏题时补齐重跑，不比较残缺均分。
- **零分是谁造成的。** 裁判模型多次调用失败也会记错。分别标出裁判异常、未答和真实错答。裁判异常先复判，再决定是否阻止发布。对恰当拒答另做人工标注。
- **成本是否算全。** 同版计价逻辑遇到缺失模型价格时会记 0。先补齐单价，再分列向量服务、重排、索引和人工复核费用。若每批多一次人工复核且成本超过 0.60 元，查询费优势就会被抵消。

修正后用未参与调参的同类新题复测。要求助手既能在证据不足时保留判断，也能在合同明确约定抵扣时算对金额。

---

**原文与许可**　[jmlon/RagEvalTunning](https://github.com/jmlon/RagEvalTunning/blob/5707032d60dd20bb520a80eaae8eafc7ce144443/README.md#L3-L49)　·　第 3–49 行　·　[CC0 1.0](https://github.com/jmlon/RagEvalTunning/blob/5707032d60dd20bb520a80eaae8eafc7ce144443/LICENSE)

**同版核对**　[选择规则](https://github.com/jmlon/RagEvalTunning/blob/5707032d60dd20bb520a80eaae8eafc7ce144443/ragbench/tuning.py#L157-L175)　·　[评分档位](https://github.com/jmlon/RagEvalTunning/blob/5707032d60dd20bb520a80eaae8eafc7ce144443/ragbench/models.py#L35-L43)　·　[题目加载](https://github.com/jmlon/RagEvalTunning/blob/5707032d60dd20bb520a80eaae8eafc7ce144443/ragbench/questions.py#L53-L73)　·　[裁判异常](https://github.com/jmlon/RagEvalTunning/blob/5707032d60dd20bb520a80eaae8eafc7ce144443/ragbench/judge.py#L85-L97)　·　[缺失单价](https://github.com/jmlon/RagEvalTunning/blob/5707032d60dd20bb520a80eaae8eafc7ce144443/ragbench/llm.py#L48-L56)

**改编说明**　节译评测流程和调参规则，结合固定版本核对缺题、错判和估算费用的处理。打分分布、账务案例及发布条件均为自拟。

[返回知识检索](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/RAG-%E7%9F%A5%E8%AF%86%E6%A3%80%E7%B4%A2)　·　下一篇　[主管已经点了批准，助手能告诉客户延期成功吗？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5/human-request.md)
