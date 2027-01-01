[Jimmy Lee](https://github.com/nynu2009-stack)　/　[AI 业务转型](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B)　/　原型流程

# Workflow · 流程与分工

### 方法选编

- [助手请人拍板时，要把哪些事说清楚？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5/human-request.md)　交给审批人一张能看懂的请求单，说明选项、后果和没人回应时的处理方式。
- [换班后，下一位同事如何接着做？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5/shift-handoff.md)　当人和助手跨班次处理同一件事时，用一页交接单找回最新进度，避免重复执行。

### 案例与模板

- 企业客服助手　[恢复服务前，怎样对清 12 笔在途工单？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5/recovery-review.md)
- 企业客服助手　[三个团队都要做知识库，值得统一建设吗？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5/shared-service.md)
- 商品图交付　[只交付了一半，下一步由谁接手？](https://github.com/nynu2009-stack/nynu2009-stack/blob/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B/Workflow-%E6%B5%81%E7%A8%8B%E4%B8%8E%E5%88%86%E5%B7%A5/partial-delivery.md)

## 一次商品图生成，谁负责哪一步？

[像场 Studio](https://github.com/nynu2009-stack/xiangchang-product-studio) 使用 Dify Chatflow。下表把原型中已经实现的流程和人工验收职责放在一起，便于判断哪些步骤还需要人做决定。

| 环节 | 系统负责 | 人负责 |
| --- | --- | --- |
| 发起任务 | 接收图片和生成参数 | 提供有权使用的原图，选比例、场景与张数 |
| 执行 | 显示实际进度，允许查看已返回的图 | 根据进度决定继续等待或停止 |
| 部分完成 | [核对请求数与返回数](https://github.com/nynu2009-stack/xiangchang-product-studio/blob/main/netlify/lib/run-dify.mts#L54-L57)，保留下载入口 | 判断已有图片是否可用、是否补做 |
| 交付 | 提供图片预览和下载 | 对照原图检查商品细节和规格 |

如果停止请求没有得到确认，先提示核对后台状态，避免直接重新发起任务。[查看异常处理](https://github.com/nynu2009-stack/xiangchang-product-studio/blob/main/app/page.tsx#L154-L162)

[人工验收依据](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/03-%E4%BA%A7%E5%93%81%E5%86%B3%E7%AD%96/Evals-%E8%AF%84%E6%B5%8B%E4%B8%8E%E9%AA%8C%E6%94%B6)　·　[查看智能体实现](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/04-%E4%BA%A7%E5%93%81%E5%AE%9E%E7%8E%B0/Agent-%E6%99%BA%E8%83%BD%E4%BD%93)

---

[AI 业务转型](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/02-AI%E4%B8%9A%E5%8A%A1%E8%BD%AC%E5%9E%8B)　·　[按场景查找](https://github.com/nynu2009-stack/nynu2009-stack/tree/main/cases)　·　[回到主页](https://github.com/nynu2009-stack)
