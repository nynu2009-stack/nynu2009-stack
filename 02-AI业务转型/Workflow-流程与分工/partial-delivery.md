[Workflow · 流程与分工](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5)　/　[案例与资料索引](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)

# 只交付了一半，下一步由谁接手？

> 中文改编 · 模拟演练

一笔任务可能同时有两个状态。后台还在运行，用户已经停止等待。界面如果只保留一个「已结束」，客服就很难判断下一步是否会造成重复生成。

## 先把界面用语和实际动作对齐

| 看到的信号 | 面向商家的表述示例 | 系统保留什么 | 谁决定下一步 |
| --- | --- | --- | --- |
| 已返回 2 张，任务仍在跑 | 已生成 2 张，另外 2 张等待中 | 当前图片与任务编号 | 商家可先查看，或停止等待 |
| 任务结束，只返回 2 张 | 请求 4 张，实际返回 2 张 | 原有下载入口与缺口 | 商家确认是否需要补图 |
| 停止请求尚未确认 | 已停止等待，后台状态待确认 | 上一次可靠状态与核查入口 | 先核查原任务，暂缓重新提交 |
| 后台确认终止 | 当前任务已停止 | 已有结果和停止记录 | 商家决定是否发起新任务 |
| 关键商品特征错误 | 图片待复核 | 原图、问题图与差异位置 | 人工判断该图能否交付 |

## 现有实现和下一步设计

像场已经能[提示返回张数差异](https://github.com/nynu2009-stack/xiangchang-product-studio/blob/main/netlify/lib/run-dify.mts#L54-L57)、[处理未确认的停止请求](https://github.com/nynu2009-stack/xiangchang-product-studio/blob/main/app/page.tsx#L154-L162)。同一个后台任务遇到平台重试时有[一次性领取机制](https://github.com/nynu2009-stack/xiangchang-product-studio/blob/main/netlify/functions/run-background.mts#L11-L17)。主动重新提交会创建另一笔任务。

表中的商家文案、问题图记录与角色交接是评审方案。若要加入补图按钮，建议先让接手人看清原任务状态、已验收数和剩余需求，再显示可能新增的费用。按钮出现本身不能当作用户接受收费。

## 两分钟桌面演练

1. 设定任务 P17 请求 4 张，已返回 2 张。停止时网络中断，请客服只根据页面判断能否重发。
2. 原任务稍后又返回 1 张。核对这张图属于哪笔任务，已下载的两张是否仍能找到。
3. 如果客服仍需猜测后台状态，把缺失信息记成一个具体的产品需求。

[评审默认补图策略](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/%E9%9C%80%E6%B1%82%E5%8F%96%E8%88%8D/retry-decision.md)　·　[查看智能体分工](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/Agent-%E6%99%BA%E8%83%BD%E4%BD%93/agent-handoff.md)

---

方法转述　任务失败时保留关键数据，有部分结果就先展示，并提供备用路径。

来源　[The Vibe Coder’s Guide to Product Management](https://github.com/cloudstreet-dev/The-Vibe-Coder-s-Guide-to-Product-Management/blob/dc891aec3c4cba321074c124117d50c4811a2e3e/chapter-06-testing-quality.md#L375-L380)　·　[CC0 1.0](https://github.com/cloudstreet-dev/The-Vibe-Coder-s-Guide-to-Product-Management/blob/dc891aec3c4cba321074c124117d50c4811a2e3e/LICENSE)

改编说明　将部分结果与失败处理原则改写成生成任务的交接表，区分原型现状和拟议策略。

[返回AI 业务转型](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B)　·　[浏览其他资料](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)
