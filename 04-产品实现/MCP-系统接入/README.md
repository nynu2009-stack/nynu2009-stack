[Jimmy Lee](https://github.com/nynu2009-stack)　/　[产品实现](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0)　/　接入评审

# MCP · 系统接入

中文改编资料

- 企业客服助手　[停用工单连接后，正在处理的任务怎么办？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/MCP-%E7%B3%BB%E7%BB%9F%E6%8E%A5%E5%85%A5/connector-pause.md)
- 用户反馈处理　[只读反馈接入的权限与验收](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/MCP-%E7%B3%BB%E7%BB%9F%E6%8E%A5%E5%85%A5/read-only-contract.md)

## 让 AI 查询反馈，需要开放哪些操作？

MCP 是一种连接 AI 应用、外部工具和数据的协议。下面用公开反馈整理作为接入评审示例，尚未发布可安装的 MCP 服务。

| 需要决定的事 | 这个场景的建议 |
| --- | --- |
| 哪些数据可读 | 只读指定公开仓库的反馈标题、正文、状态和原文链接。 |
| 哪些操作可用 | 查询和读取。由人复核候选结果，暂不开放回复、合并或关闭权限。 |
| 结果不完整怎么办 | 区分查询超时、权限不足、只返回部分结果和确实没有记录。 |
| 如何退出 | 能撤销授权，停用连接后可恢复手工整理。 |

MCP 解决怎样接入的问题。检索哪些原文、如何判断两个反馈是否相同，分别由检索设计和业务规则决定。

[查看反馈处理评审](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases/feedback-review)　·　[查看 RAG 检索设计](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/RAG-%E7%9F%A5%E8%AF%86%E6%A3%80%E7%B4%A2)　·　[协议项目](https://github.com/modelcontextprotocol/modelcontextprotocol)

---

[产品实现](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0)　·　[按场景查找](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)　·　[回到主页](https://github.com/nynu2009-stack)
