[Jimmy Lee](https://github.com/nynu2009-stack)　/　[案例与评审资料](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)　/　用户反馈处理

# 让 AI 整理反馈，谁来决定回复和关闭？

> 产品评审练习。以下是一个假设场景，尚未开发或上线。

## 先看任务是否值得接入

假设运营每周要从公开项目的反馈中整理重复问题。只做一次时，把筛选好的反馈文本交给 AI 就可以验证需求。每周都要重复整理、手动复制还容易漏掉更新时，可以考虑让 AI 只读访问指定项目的公开反馈。MCP 是连接 AI 应用和外部数据、工具的一种协议，可以作为接入方式之一。

第一版只生成一份带来源链接的候选清单，由运营复核。修改、关闭和回复反馈都不在这个范围内。

## 评审前填一遍

| 问题 | 示例选择 | 本次决定 |
| --- | --- | --- |
| 谁在什么场景下反复做这件事？ | 运营每周整理公开反馈 | ____ |
| 原流程的瓶颈在哪里？ | 汇总多条反馈，回查原文耗时 | ____ |
| 最少需要哪些数据？ | 指定公开仓库的反馈标题、正文、状态和链接 | ____ |
| 哪些操作必须禁止？ | 写入、关闭、回复、跨仓库读取 | ____ |
| 怎样核对结果？ | 每条结论都能点回原始反馈 | ____ |
| 怎样恢复原流程？ | 关闭连接，改回手工导入和复核 | ____ |

## 上线前演练

- [ ] 正常查询时，用同一组公开反馈对照人工整理结果。记录总用时、漏项和错误合并数，把复核时间也算进去。
- [ ] 权限不足、服务超时或只返回一部分时，界面标注实际范围，区分「没找到」与「没查完」。
- [ ] 反馈正文里出现要求改动其他记录的文字时，只把它当作待分析的内容。连接端也只开放约定的只读操作。
- [ ] 撤销授权后，再次查询应停止读取。测试记录只保留必要信息，不保存访问令牌或个人资料。

若节省的整理时间不足以覆盖核对成本，就保留手工流程。出现越权读取或意外写入时，立即停用连接并排查。

## 记录结论

决定　暂不接入 / 小范围只读试用 / 停止试用  
判断依据　________  
负责人、复评日期和停止条件　________

协议说明见 [MCP 官方项目](https://github.com/modelcontextprotocol/modelcontextprotocol)。

## 用模拟反馈测试你的方案

- [检索到原文，回答就可信吗？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/RAG-%E7%9F%A5%E8%AF%86%E6%A3%80%E7%B4%A2/evidence-set.md)
- [平均分上升，能否放行？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/Evals-%E8%AF%84%E6%B5%8B%E4%B8%8E%E9%AA%8C%E6%94%B6/release-check.md)
- [什么时候值得拆成多个 Agent？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/Agent-%E6%99%BA%E8%83%BD%E4%BD%93/agent-handoff.md)
- [只读反馈接入的权限与验收](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/MCP-%E7%B3%BB%E7%BB%9F%E6%8E%A5%E5%85%A5/read-only-contract.md)

[查看其他案例](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)
