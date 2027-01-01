[Jimmy Lee](https://github.com/nynu2009-stack)　/　[商业化策略](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5)　/　指标设计

# 增长与留存

### 方法选编

- [5 次加购、2 笔购买，转化率就是 40% 吗？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%A2%9E%E9%95%BF%E4%B8%8E%E7%95%99%E5%AD%98/session-conversion.md)　把事件、会话和同一次访问中实际走完的路径分开看。
- [老用户隔月回来，留存表里该怎么算？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%A2%9E%E9%95%BF%E4%B8%8E%E7%95%99%E5%AD%98/monthly-cohorts.md)　按首次提交月份分组，用固定分母区分回流、重复提交和观察期未满。

### 案例与模板

- 企业客服助手　[试用激活率从 75% 升到 90%，该推新版吗？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%A2%9E%E9%95%BF%E4%B8%8E%E7%95%99%E5%AD%98/activation-denominator.md)
- 商品图交付　[别把返工算成复购](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%A2%9E%E9%95%BF%E4%B8%8E%E7%95%99%E5%AD%98/second-order.md)

## 用户会在下次上新时回来吗？

商品图的需求可能集中在上新前。可以分开观察首次拿到合格结果、首次付费和下一次付费，避免把反复重试当成增长。

| 阶段 | 建议口径 |
| --- | --- |
| 首次获得价值 | 首次提交后 7 天内至少拿到一张合格图的商家数 ÷ 观察满 7 天的首次提交商家数 |
| 首次付费 | 首次提交后 30 天内完成首笔有效付款的商家数 ÷ 观察满 30 天的首次提交商家数 |
| 30 天复购 | 首笔有效付款后 30 天内为另一笔独立上新任务再次有效付款的商家数 ÷ 首笔有效付款后已观察满 30 天的商家数 |

这是指标设计示例。按商家去重，排除测试订单和全额退款。原单补做、重发和追加修改不算复购。

低频商家可以另报 60 天复购率。[模拟流水](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%A2%9E%E9%95%BF%E4%B8%8E%E7%95%99%E5%AD%98/second-order.md)中的商家 D 在第 31 天又付了一次钱，超出了 30 天窗口。由于这批商家都没观察满 60 天，目前还不能计算 60 天复购率。

若付费率上升，继续检查退款、人工复核成本和复购，判断新增付费能否持续。

[回到使用场景](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E7%94%A8%E6%88%B7%E4%BB%B7%E5%80%BC%E4%B8%8E%E4%BB%98%E8%B4%B9%E6%84%8F%E6%84%BF)　·　[核算变动成本](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%AE%9A%E4%BB%B7%E4%B8%8E%E6%88%90%E6%9C%AC)

---

[商业化策略](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5)　·　[按场景查找](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)　·　[回到主页](https://github.com/nynu2009-stack)
