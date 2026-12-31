[Jimmy Lee](https://github.com/nynu2009-stack)　/　[全部案例](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)

# 产品实现

**把检索从 3 秒压到 1 秒，客服能早两秒看到草稿吗？**

> 模拟评审　·　客服等了 12 秒。查条款要 3 秒，读套餐要 5 秒。两项同时开始，结果都到齐后才能起草。

<details>
<summary>展开看我的判断</summary>

仍要等 12 秒。检索更快了，生成环节仍要等套餐信息。若把读取套餐从 5 秒减到 2 秒，保留原来的 3 秒检索，整笔任务只需 10 秒。下一步要看多少笔工单都卡在这里，再决定优化顺序。

[沿时间线复算等待时长](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/Agent-%E6%99%BA%E8%83%BD%E4%BD%93/case-trace.md)

</details>

### [Agent · 智能体](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/Agent-%E6%99%BA%E8%83%BD%E4%BD%93)

画出从请求到交付的时间线，再判断哪些步骤能并行，哪些值得拆给多个智能体。

[12 秒工单追踪](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/Agent-%E6%99%BA%E8%83%BD%E4%BD%93/case-trace.md)　·　[多智能体协作对照](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/Agent-%E6%99%BA%E8%83%BD%E4%BD%93/agent-handoff.md)

### [Skills · 可复用技能](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/Skills-%E6%8A%80%E8%83%BD)

用相同的输入、输出和验收样例，让不同人能够复核同一项工作。

[五条试用记录复盘](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/Skills-%E6%8A%80%E8%83%BD/support-test-debrief/SKILL.md)　·　[商品图交付复核](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/Skills-%E6%8A%80%E8%83%BD/image-delivery-brief/SKILL.md)

### [MCP · 系统接入](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/MCP-%E7%B3%BB%E7%BB%9F%E6%8E%A5%E5%85%A5)

先划定能读什么、能写什么，再演练撤回权限后如何处理已经发出的任务。

[只读权限验收](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/MCP-%E7%B3%BB%E7%BB%9F%E6%8E%A5%E5%85%A5/read-only-contract.md)　·　[工单连接停用演练](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/MCP-%E7%B3%BB%E7%BB%9F%E6%8E%A5%E5%85%A5/connector-pause.md)

---

[像场 Studio 源码](https://github.com/nynu2009-stack/xiangchang-product-studio)　·　[Agent Skills 仓库](https://github.com/nynu2009-stack/agent-skills)

[商业化策略](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5)　·　[AI 业务转型](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B)　·　[产品决策](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96)　·　产品实现
