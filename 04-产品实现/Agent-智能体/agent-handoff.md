[Agent · 智能体](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/Agent-%E6%99%BA%E8%83%BD%E4%BD%93)　/　[案例与资料索引](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)

# 什么时候值得拆成多个 Agent？

> 中文改编 · 模拟演练

假设每周要整理公开仓库中的重复反馈。先用同一批资料比较三种方案，再决定是否值得引入额外的智能体。本例不接入真实仓库，也不执行合并。

## 三种方案，对同一份答案负责

| 方案 | 工作方式 | 适用前提 | 容易漏掉的成本 |
| --- | --- | --- | --- |
| 固定流程 | 按版本、现象和状态筛选，人工判断 | 数据结构稳定，规则可列清 | 人工阅读候选的时间 |
| 单个 Agent | 查询、比较、提出理由和疑点 | 查询与判断使用相同的资料范围 | 自己生成候选又自行确认，容易遗漏反例 |
| 分工协作 | 一方寻找相似记录，另一方专门找反证，最后人工裁决 | 独立复核或权限隔离能带来明确收益 | 次数、延迟、信息丢失和额外复核 |

## 把一个容易误判的例子交给复核方

两笔任务都请求 4 张。F17 页面显示 2 张，F28 后台返回 2 张。第一方只能提议关联。第二方先查看证据再独立判断，避免直接照抄上一方的结论。

```json
{
  "review_id": "pair-017-028",
  "records": ["F17", "F28"],
  "observed": "均请求 4 张，F17 页面显示 2 张，F28 后台返回 2 张",
  "evidence_ids": ["D3", "D4", "D5"],
  "question": "后台返回数量是否相同",
  "allowed_output": ["建议关联", "建议分开", "转人工"]
}
```

预期输出为「建议分开」。D4 表明 F17 后台返回了 4 张，D5 表明 F28 只返回 2 张。若移除 D4，先转人工核实，不能仅凭两个「2 张」就判定为同一问题。

## 何时停止拆分

对三种方案使用相同样本、相同可见字段和同一份人工裁决。逐对记录错误合并数、漏掉的重复项、每对人工复核秒数和调用成本。若分工方案没有减少高风险误合并，反而增加复核时间，保留简单方案。

[打开证据集](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/RAG-%E7%9F%A5%E8%AF%86%E6%A3%80%E7%B4%A2/evidence-set.md)　·　[核对外部系统权限](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/MCP-%E7%B3%BB%E7%BB%9F%E6%8E%A5%E5%85%A5/read-only-contract.md)

---

方法转述　角色隔离、权限分离或并行分工能带来足够收益时，再承担多智能体的延迟和协作成本。

来源　[AI Agent Frameworks & Orchestration Tools](https://github.com/aglio-lab/ai-agent-frameworks/blob/2731de3ad26b865be8e8dcf69dc10cbd3a6610c9/README.md#L409-L413)　·　[CC0 1.0](https://github.com/aglio-lab/ai-agent-frameworks/blob/2731de3ad26b865be8e8dcf69dc10cbd3a6610c9/LICENSE)

改编说明　用同一批用户反馈比较三种分工，补充交接样例、人工复核与退出条件。

[返回产品实现](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0)　·　[浏览其他资料](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)
