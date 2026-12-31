[增长与留存](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%A2%9E%E9%95%BF%E4%B8%8E%E7%95%99%E5%AD%98)　/　[案例与资料索引](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)

# 别把返工算成复购

> 中文改编 · 评审示例

一次上新可能触发十几次调用。把每次重试都算作回访，会让失败最多的商家显得最忠诚。

## 先定一个能复算的口径

以商家第一次有效付款所在周分组，按同一批商家比较。有效付款指非测试订单、实际付款且截至统计日未全额退款。首次付款后 30 天内，商家为另一笔独立上新任务再次有效付款，记为复购。全量数据按商家去重，同一任务的补图、重发和追加调整不算新任务。

下面是模拟流水。观察天数从首笔有效付款开始计算，未满 30 天的商家暂不计入分母，避免新商家被过早判定为流失。

| 商家 | 已观察 | 后续动作 | 计入分母 | 计入复购 |
| --- | --- | --- | --- | --- |
| A | 45 天 | 第 3 天原单补图，第 18 天新商品付款 | 是 | 是 |
| B | 44 天 | 第 4 天原单补图 3 次 | 是 | 否 |
| C | 43 天 | 第 6 天新单付款，第 9 天全额退款 | 是 | 否 |
| D | 42 天 | 第 31 天第二次有效付款 | 是 | 否 |
| E | 12 天 | 第 7 天已有新单付款 | 暂缓 | 暂缓 |

<details>
<summary>核对答案与反例</summary>

这批已观察满 30 天的商家中，1 家复购，4 家符合观察条件，复购率为 25%。E 已经再次付款，仍要等观察期完整后与同批商家一起统计。如果优先纳入提前复购的商家，就会高估留存。

D 是窗口外复购。若商家普遍按月或按季度上新，应另设更长窗口，对同一批人完整观察，保留原有 30 天结果。

</details>

## 周会只带走一个决定

把「下一次上新还没发生」「上新了但没再使用」「用了却没再付款」分开。第一类先看采购周期，第二类回访替代做法，第三类再核对计价和验收争议。小样本只用于检查口径，不足以说明产品已经改善。

[回看付费访谈提纲](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E7%94%A8%E6%88%B7%E4%BB%B7%E5%80%BC%E4%B8%8E%E4%BB%98%E8%B4%B9%E6%84%8F%E6%84%BF/paid-pilot.md)

---

方法转述　把日常动作、每周留存趋势和后续决策放在同一张复盘表中。

来源　[The Vibe Coder’s Guide to Product Management](https://github.com/cloudstreet-dev/The-Vibe-Coder-s-Guide-to-Product-Management/blob/dc891aec3c4cba321074c124117d50c4811a2e3e/templates/README.md#L301-L346)　·　[CC0 1.0](https://github.com/cloudstreet-dev/The-Vibe-Coder-s-Guide-to-Product-Management/blob/dc891aec3c4cba321074c124117d50c4811a2e3e/LICENSE)

改编说明　把周度指标复盘改成按首单周跟踪的复购检查表，并加入退款与观察窗口。

[返回商业化策略](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5)　·　[浏览其他资料](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)
