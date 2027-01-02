[AI 业务转型](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B)　/　[RAG · 知识检索](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/RAG-%E7%9F%A5%E8%AF%86%E6%A3%80%E7%B4%A2)　·　[全部资料](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)

# 交换两段回答的顺序，为什么知识库评审的赢家变了？

> 中文节译　·　拿同一对回答做两次盲评，分清裁判偏爱哪个位置、能否稳定复判，以及是否与人工意见一致。

## 原方法 · 先检验给答案打分的裁判

交换一对回答的位置，看裁判是否改选另一段。另做同序复判，原项目默认用 0.7 的采样温度跑三次，检查同一题是否既选过甲又选过乙。

## 版本核对 · 两个指标用的题目不同

- **换序后改选。** 同一题评两次，只要有一次判平，就从这项计算中剔除。余下题目中，两次都选第一段或都选第二段，记为换序后改选。单凭一次改选还不能排除随机波动。若全部剔除，程序返回 0，此时应标明无有效样本。
- **与人工一致。** 默认剔除没有人工标注和人工多数意见为平局的题目。其余题目里，统计裁判选中人工多数所选答案的比例。此时裁判判平也要计入分母。

## 自拟复盘 · 同一场评审能选出两个赢家

客服团队用 40 道物流问题比较新旧知识库。每题保留两版生成的回答和各自引用的原文，隐去版本名。给裁判同一份现行配送规则，两段回答连同引用一起交换位置，其他内容不动。

| 两轮结果 | 题数 |
| --- | ---: |
| 两次都选新版 | 14 |
| 两次都选旧版 | 16 |
| 两次都选第一段 | 5 |
| 两次都选第二段 | 1 |
| 两次都判平 | 4 |

两轮都有明确选择的共 36 题，换序后改选的占 6 ÷ 36 ≈ 16.7%。新版放前时赢了 14 + 5 = 19 题，胜率 52.8%。放后时只赢 14 + 1 = 15 题，胜率 41.7%。**若只跑新版在前这一轮，就看不到换序后赢家变了。**

另请三位客服质检员独立盲评。假设 3 题未标注、5 题多数判平，其余题目均有明确多数。新版在前时，裁判与人工一致的有 26 题，一致率为 26 ÷ 32 = 81.25%。只有 32 ÷ 40 = 80% 的题目进入这项计算。

## 自拟决策 · 先停用这次排名

有一题两轮都选新版。用户问周四展会前能否收到货，原文只承诺周三发货，新版却保证周四到货。裁判两次都偏爱同一句错误承诺。即使换序后结果稳定，仍要核对证据。

我会保留旧版，先让质检员复核所有到货承诺。关闭结果缓存，同序和换序都按相同采样设置复判，排查随机波动。下一轮用新问题复测，若赢家仍随顺序改变，继续由人工决定版本取舍。

---

**原文与许可**　[Rohanr14/llm-judge-audit](https://github.com/Rohanr14/llm-judge-audit/blob/72600689b1cb86b4dc7a63b81d47f97e852ca1cf/README.md#L45-L58)　·　第 45–58 行　·　[CC0 1.0](https://github.com/Rohanr14/llm-judge-audit/blob/72600689b1cb86b4dc7a63b81d47f97e852ca1cf/LICENSE)

**同版核对**　[换序计数](https://github.com/Rohanr14/llm-judge-audit/blob/72600689b1cb86b4dc7a63b81d47f97e852ca1cf/llm_judge_audit/biases/position.py#L22-L43)　·　[人工标注筛选](https://github.com/Rohanr14/llm-judge-audit/blob/72600689b1cb86b4dc7a63b81d47f97e852ca1cf/llm_judge_audit/scoring/has.py#L45-L66)　·　[一致率计算](https://github.com/Rohanr14/llm-judge-audit/blob/72600689b1cb86b4dc7a63b81d47f97e852ca1cf/llm_judge_audit/scoring/has.py#L94-L114)　·　[结果缓存](https://github.com/Rohanr14/llm-judge-audit/blob/72600689b1cb86b4dc7a63b81d47f97e852ca1cf/llm_judge_audit/judge.py#L56-L82)　·　[同序复判](https://github.com/Rohanr14/llm-judge-audit/blob/72600689b1cb86b4dc7a63b81d47f97e852ca1cf/llm_judge_audit/biases/cross_run.py#L17-L68)

**改编说明**　节译位置偏差和重复评判两项检查，结合实现核对平局、缺少标注与缓存的处理。物流场景、题数、胜率和评审决定均为自拟。

[返回知识检索](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/RAG-%E7%9F%A5%E8%AF%86%E6%A3%80%E7%B4%A2)　·　下一篇　[AI 把耳机续航从 8 小时写成 32 小时，谁能发现？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5/product-copy-review.md)
