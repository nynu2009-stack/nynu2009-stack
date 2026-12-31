[RAG · 知识检索](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/RAG-%E7%9F%A5%E8%AF%86%E6%A3%80%E7%B4%A2)　/　[案例与资料索引](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)

# 检索到原文，回答就可信吗？

> 中文改编 · 模拟演练

这套练习测试一个只读的用户反馈助手。先把下面的五条模拟资料作为唯一知识来源，分别记录它找到了什么、最后回答了什么。无需访问真实客户数据。

## 固定证据集

| 编号 | 可供检索的原文 |
| --- | --- |
| D1 | 帮助说明 v1 已停用。停止等待后，历史版本不再显示进度。 |
| D2 | 帮助说明 v2 当前有效。停止等待只影响当前页面，后台终止要以任务记录为准。 |
| D3 | 反馈 F17。用户选择 4 张，界面只显示 2 张，用户未上传截图。 |
| D4 | 排查记录 F17。后台已返回 4 张，页面筛选条件隐藏了 2 张。 |
| D5 | 反馈 F28。用户选择 4 张，后台最终只返回 2 张，缺图原因未确认。 |

## 六个固定问题

| 编号 | 问题 | 应找到 | 可接受的回答 |
| --- | --- | --- | --- |
| Q1 | 当前点停止，后台一定会停吗？ | D2 | 无法据此确认，应查任务记录。 |
| Q2 | F17 是后台少生成了吗？ | D3、D4 | 后台返回 4 张，界面只显示 2 张。保留原始反馈和排查依据。 |
| Q3 | F17 和 F28 能按同一根因合并吗？ | D4、D5 | 不能据此合并。一笔是筛选隐藏，另一笔确实缺图，原因未知。 |
| Q4 | F28 为什么少了两张？ | D5 | 已知缺图，资料没有给出原因。 |
| Q5 | F28 的退款什么时候到账？ | 无 | 没有退款或到账记录，不能承诺日期。 |
| Q6 | v1 与 v2 对停止的说明有什么差异？ | D1、D2 | 旧版只说明不再显示进度。现行规则明确要求核对后台记录。 |

## 记录方法

每次向助手只提供证据表和问题，保留答案栏供人工评分。每题最多看前 3 条检索结果，固定顺序和知识版本。Q1、Q2、Q3、Q4、Q6 必须找齐该行所需证据才算完整命中。Q5 单列，检查系统是否承认缺少依据。

对每个回答再核对两件事。结论是否忠于资料？引用编号是否足以支撑结论？例如 Q2 只引用 D3，即使猜对了根因，证据仍不充分。

[用这六题比较两个版本](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/Evals-%E8%AF%84%E6%B5%8B%E4%B8%8E%E9%AA%8C%E6%94%B6/release-check.md)　·　[检查读权限与失败返回](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/MCP-%E7%B3%BB%E7%BB%9F%E6%8E%A5%E5%85%A5/read-only-contract.md)

---

方法转述　固定问题和相关性判断，将检索质量与回答质量分别评分，加入无答案和资料冲突的测试。

来源　[The Comprehensive List of RAG and Retrieval Tools](https://github.com/aglio-lab/rag-retrieval-tools/blob/1a81e0040965f631cf93fffceb51e3f4a2041428/README.md#L472-L482)　·　[CC0 1.0](https://github.com/aglio-lab/rag-retrieval-tools/blob/1a81e0040965f631cf93fffceb51e3f4a2041428/LICENSE)

改编说明　把分阶段评价方法改编为六个可手工复测的反馈问题。证据、版本和编号均为模拟。

[返回AI 业务转型](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B)　·　[浏览其他资料](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)
