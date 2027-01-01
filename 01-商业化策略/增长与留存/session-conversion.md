[商业化策略](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5)　/　[增长与留存](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%A2%9E%E9%95%BF%E4%B8%8E%E7%95%99%E5%AD%98)　·　[全部资料](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)

# 5 次加购、2 笔购买，转化率就是 40% 吗？

> 中文节译　·　把事件、会话和同一次访问中实际走完的路径分开看。

## 原方法 · 一次访问里的同一步只计一次

原项目以 GA4 导出的伪匿名标识字段 `user_pseudo_id` 区分使用者。同一个人换设备可能被多计，第一次观察到他也未必是他注册的那一天。将它与会话编号 `ga_session_id` 配对，归并同一次访问中的事件。用最早、最晚事件时间划定起止，缺少会话编号的记录排除在会话表之外。

每个漏斗步骤只记录在这次访问里有没有发生。加购一次或三次，都计为一次到达加购步骤的会话。

- 设备、地区、渠道等属性假定在会话内稳定。若中途改变，任取一个值可能失真。渠道沿用事件字段，未另建归因模型。
- 收入按购买发生的会话和日期归集，原模型未单独处理取消、退款或部分退款。

## 自拟复核 · 找出分子里的那两笔购买

假设每次购买只上报一个事件，四次会话都有有效编号。

| 会话 | 按时间排列的动作 | 有加购 | 有购买 |
| --- | --- | --- | --- |
| 甲 | 加购 3 次，购买 1 次 | 有 | 有 |
| 乙 | 加购 1 次，离开 | 有 | 无 |
| 丙 | 购买 1 次，随后加购 1 次 | 有 | 有 |
| 丁 | 浏览后离开 | 无 | 无 |

**2 ÷ 5 = 40%** 比较的是两类事件的次数。若问「四次访问里，多少次发生购买」，答案是 2 ÷ 4 = 50%。

再问「有加购的访问里，多少次后来完成了购买」，就要额外检查顺序。甲、乙、丙都加过购，只有甲随后购买，结果为 1 ÷ 3，约 33.3%。只看步骤是否发生，会把丙也算进去。若还要确认买的是刚加购的商品，需继续核对商品编号。

---

**原文与许可**　[osvalj/ga4_bigquery_growth_analytics](https://github.com/osvalj/ga4_bigquery_growth_analytics/blob/a0a611abc59da5b76f22d97535d15d02986aafcd/docs/assumptions.md#L27-L117)　·　第 27–117 行　·　[CC0 1.0](https://github.com/osvalj/ga4_bigquery_growth_analytics/blob/a0a611abc59da5b76f22d97535d15d02986aafcd/LICENSE)

**改编说明**　节译身份、会话、归因、漏斗和收入口径。另用四次访问演示如何核查事件顺序。

[返回增长与留存](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%A2%9E%E9%95%BF%E4%B8%8E%E7%95%99%E5%AD%98)　·　下一篇　[老用户隔月回来，留存表里该怎么算？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%A2%9E%E9%95%BF%E4%B8%8E%E7%95%99%E5%AD%98/monthly-cohorts.md)
