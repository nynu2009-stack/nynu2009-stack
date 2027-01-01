[商业化策略](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5)　/　[增长与留存](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%A2%9E%E9%95%BF%E4%B8%8E%E7%95%99%E5%AD%98)　·　[全部资料](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)

# 老用户隔月回来，留存表里该怎么算？

> 中文节译　·　按首次提交月份分组，用固定分母区分回流、重复提交和观察期未满。

## 原方法 · 用同一批人的首月人数做分母

从 Excel 表取出提交时间 `created_at` 和用户编号 `owner_id`。把提交日期统一记为当月 1 日，按用户和月份整理记录。每个人第一次提交的月份，决定他属于哪一批用户，也就是哪个同期群。

1. 计算每次提交与首次提交相隔的自然月数。按首次提交月分行，按间隔分列。
2. 对每个单元格里的用户编号去重。一个人当月提交多次只计一人。
3. 将每格人数除以该行首月人数，得到 0 到 1 之间的留存比例，再用热力图呈现。

## 自拟试算 · 丙跳过了 1 月

假设数据完整覆盖到 2 月底。甲、乙、丙都在上年 12 月首次提交。1 月甲提交三次，乙提交一次。2 月甲和丙各提交一次。丁在 1 月首次提交，2 月又提交一次。

| 首次提交月 | 首月 | 次月 | 第三个月 |
| --- | ---: | ---: | ---: |
| 12 月 | 3/3 | 2/3 | 2/3 |
| 1 月 | 1/1 | 1/1 | 尚未到期 |

12 月这批用户连续两个月的留存率都是 66.7%，留下来的人却变了。次月是甲和乙，第三个月是甲和丙。丙在 2 月回来，仍算在 12 月那一行。

如果要判断「谁每月都提交」，需要取三个月的人员交集，只有甲，连续提交占比为 1/3。1 月这批人要到 3 月结束才能完整观察第三个月，提前填 0 会制造一次虚假的流失。

---

**原文与许可**　[Mitra-Kaviani/Cohort-retention-analysis](https://github.com/Mitra-Kaviani/Cohort-retention-analysis/blob/e12f6e6aea0d8cf270512c131b92777d39bdb31b/README.md#L19-L42)　·　第 19–42 行　·　[CC0 1.0](https://github.com/Mitra-Kaviani/Cohort-retention-analysis/blob/e12f6e6aea0d8cf270512c131b92777d39bdb31b/LICENSE)

**改编说明**　按原文保留提交行为、首月分组、月差、人数去重与热力图口径。另加跨年算例和观察期提示。

[返回增长与留存](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E5%A2%9E%E9%95%BF%E4%B8%8E%E7%95%99%E5%AD%98)　·　下一篇　[每批省 40 分钟，商家愿意多付多少钱？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/01-%E5%95%86%E4%B8%9A%E5%8C%96%E7%AD%96%E7%95%A5/%E7%94%A8%E6%88%B7%E4%BB%B7%E5%80%BC%E4%B8%8E%E4%BB%98%E8%B4%B9%E6%84%8F%E6%84%BF/time-price-choice.md)
