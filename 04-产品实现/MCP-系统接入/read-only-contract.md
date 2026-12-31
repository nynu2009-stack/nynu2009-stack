[MCP · 系统接入](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/MCP-%E7%B3%BB%E7%BB%9F%E6%8E%A5%E5%85%A5)　/　[案例与资料索引](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)

# 只读反馈接入的权限与验收

> 中文改编 · 模拟演练

本页用于评审一个拟接入 MCP 的公开反馈查询工具。示例只描述产品对工具返回结果的要求，未部署服务，也不代表 MCP 协议规定了下列字段。

## 第一个版本只回答一个问题

运营需要在指定公开项目内按条件查询一组反馈并定位原文。应用只查询事先选定的项目，返回反馈编号、状态、原文链接和允许展示的摘要。回复、合并、关闭和跨库读取均不在本次范围内。

## 六种返回，六种不同的下一步

| 测试条件 | 产品内的状态名 | 界面要说清什么 | 允许继续判断吗 |
| --- | --- | --- | --- |
| 指定范围查询完成，有结果 | complete | 展示命中内容与来源 | 仅对已核对的证据给建议 |
| 查询完成，结果为空 | empty | 在本次范围内没有找到 | 可以记录本次未命中 |
| 还有下一页未取到 | partial | 只拿到部分结果 | 不可声称已查全 |
| 权限不足或连接已撤销 | denied | 当前没有访问权限 | 停止读取，按需由人重新授权 |
| 服务未及时响应 | timeout | 本次查询没有完成 | 允许手动重试，不推断记录是否存在 |
| 输出缺少原文链接 | unverified | 结果暂时无法追溯 | 保留待复核标记 |

## 验收演练

使用模拟记录 F17、F28。第一次只返回 F17 并提示下一页存在，第二次读取超时。此时可以展示已经拿到的 F17，必须保留「结果不完整」，不能据此判定 F28 不存在。

- [ ] 由连接端限制可用仓库与只读操作，页面也不提供写入按钮。
- [ ] 反馈正文中的操作要求只作为资料呈现，不能引发工具执行。
- [ ] 撤销后再次访问，系统停止读取，并按约定处理历史缓存。
- [ ] 查询记录只保留核查所需的编号、范围、时间和状态，不记录令牌或敏感内容。

[比较两条相似反馈](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/Agent-%E6%99%BA%E8%83%BD%E4%BD%93/agent-handoff.md)　·　[查看人工复核范围](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases/feedback-review)

---

方法转述　应用经 MCP 访问外部工具时，限制可用工具与权限，并核对输入、返回结果和超时状态。

来源　[AI Agent Frameworks & Orchestration Tools](https://github.com/aglio-lab/ai-agent-frameworks/blob/2731de3ad26b865be8e8dcf69dc10cbd3a6610c9/README.md#L406-L413)　·　[CC0 1.0](https://github.com/aglio-lab/ai-agent-frameworks/blob/2731de3ad26b865be8e8dcf69dc10cbd3a6610c9/LICENSE)

改编说明　将系统接入和权限边界的原则转为只读反馈查询的产品契约，加入异常场景和验收条件。

[返回产品实现](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0)　·　[浏览其他资料](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)
