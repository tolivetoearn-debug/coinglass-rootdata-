# Reverse Workflow Pack

这个仓库整理了两套已经验证过的逆向工作流，目标不是写“猜接口教程”，而是给人和 AI 一份可以直接接手的操作说明：

- `Coinglass` 热力图抓取工作流
- `RootData` 数据抓取工作流

内容分成两层：

1. `workflows/*.md`
   给人看的实战说明，重点讲稳定路径、失败路径、排查方法。
2. `workflows/ai-ingest/*.json`
   给 AI / agent / 自动化系统吃的结构化描述，方便直接转成任务流。

## 目录

- `workflows/coinglass-reverse-workflow.md`
- `workflows/rootdata-reverse-workflow.md`
- `workflows/ai-ingest/coinglass.workflow.json`
- `workflows/ai-ingest/rootdata.workflow.json`
- `workflows/ai-ingest/agent-brief.md`

## 适用原则

- 不把“能返回 200”误判成“已经拿到真实数据”
- 优先记录“浏览器上下文里真实发生了什么”
- 优先复用已经观察到的请求形状、页面状态、hook 点
- 遇到风控、403、空数据时，先回到浏览器/CDP/页面 hook 证据，不要盲猜

## 结论先看

### Coinglass

稳定路径不是硬拼接口，而是：

- 持久化登录浏览器
- 进入真实热力图页面
- 在页面侧注入 hook
- 拦截 `fetch / XHR / JSON.parse`
- 必要时只改 `liqHeatMap` 的查询参数，不重造整条调用链

### RootData

稳定路径不是直接 raw POST，而是：

- 在真实浏览器会话里打开站点
- 用 CDP / network capture 记录真实请求
- 先确认 endpoint、payload 形状、页面上下文
- 再考虑是否能重放

很多看起来像 API 的路径，脱离浏览器上下文后会直接 `403`，或者虽然返回 `200`，但 `data` 只是 `true`，并不是真实业务数据。

## 适合怎么喂给 AI

最简单的方式：

1. 把 `workflows/ai-ingest/agent-brief.md` 发给 AI
2. 同时附上对应站点的 `.workflow.json`
3. 如果 AI 需要更多上下文，再补对应的 `.md`

## 来源说明

这份整理来自已经存在的本地逆向结果与生产代码观察，重点保留：

- 已经验证过的稳定路径
- 已经踩过的坑
- 失败时怎么退回正确路径

