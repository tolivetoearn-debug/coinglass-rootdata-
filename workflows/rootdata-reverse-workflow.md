# RootData 逆向工作流

## 目标

稳定获取 RootData 页面中的项目、榜单、详情等数据，并且尽量减少“看起来有接口，实际拿不到真数据”的试错。

## 先说结论

RootData 这类站点，最稳的路径不是直接用独立 HTTP 客户端去 POST 猜测的接口，而是：

1. 真实浏览器打开页面
2. 用 CDP / network capture 记录真实请求
3. 先确认真实 endpoint、body 形状、页面上下文
4. 只在证据充分时才重放

## 为什么 direct API 不稳

已经观察到多条典型情况：

- 浏览器外部直接 POST，返回 `403`
- 浏览器上下文里同路径返回 `200`
- 但 `data` 可能只是 `true`
- 说明仅知道 endpoint 远远不够，还需要页面态、参数形状、调用时机，甚至可能还有额外校验

## 已确认的失败样本

以下路径在直接 raw POST 时出现过 `403`：

- `pc/data2/currency/list_page`
- `pc/lang/market/plan/token/page`
- `pc/market/token/list`
- `pc/data2/recent_onboarded_projects`
- `pc/data/sc_ser_list_v5`
- `pc/data/test_nw_rank`

这说明：

- endpoint 不是不能访问
- 而是“脱离真实浏览器上下文后的访问方式”不成立

## 已确认的浏览器上下文路径

在真实页面加载过程中观察到过的 POST 请求包括：

- `/pc/data2/currency/list_page`
- `/pc/lang/eval/point_menu_config`
- `/pc/data/test_nw_rank`
- `/pc/lang/data/get_kt_event`
- `/pc/lang/data/main_nw_rank`
- `/pc/lang/eval/rise_rank`
- `/pc/lang/data/x_rank_home`
- `/pc/twitter/entity/latest/following/home/list`
- `/pc/data2/transparency_rank`
- `/pc/auth/get_version`
- `/pc/lang/market/plan/token/page`
- `/pc/data2/recent_onboarded_projects`
- `/pc/lang/eval/point_task_list`
- `/pc/eval/eval_chart_by_time_v2`
- `/pc/data/ads/list`
- `/pc/data2/last_one/event_list`
- `/pc/data2/currency/exchange_rate`

这些请求能证明：

- 页面确实存在较丰富的数据接口
- 但是否能脱离浏览器重放，要逐个验证

## 关于“200 但没真数据”

浏览器上下文下，有些猜测调用虽然返回 `200`，但内容只是：

- `data: true`
- `result: 1`
- 或者直接 `500`

这类响应不能当成真实业务数据。

说明什么：

1. endpoint 对了，不代表 body 对了
2. body 对了，不代表调用时机对了
3. 调用时机对了，也不代表页面上下文满足了

## 已拿到的高价值数据类型

通过浏览器路径，已经确认可以抓到比较丰富的项目详情结构，包含：

- `coreMetrics`
- `team`
- `investors`
- `exchanges`
- `radarScores`
- `tagRank`
- `rdRank`
- `similarProjects`
- `onchain`
- `twitter`
- `community`
- `score`
- `latestEvent`

这说明 RootData 的真正价值不在“猜几个榜单 API”，而是在于：

- 通过真实页面链路拿到细粒度项目实体数据

## 推荐工作流

### 阶段 1：先抓真实页面

1. 打开目标页面
2. 使用 CDP / DevTools Protocol 订阅 network
3. 记录：
   - 请求 URL
   - method
   - headers
   - request body
   - response body
   - 调用先后顺序

### 阶段 2：找出“真数据请求”

不要盯着所有请求看，优先筛：

1. 返回体中包含结构化业务数据的接口
2. 页面切换 tab、搜索、打开详情时新增出现的接口
3. 同一路径但不同 body 的行为差异

### 阶段 3：把页面动作和请求绑定

建立映射：

- 打开首页时会触发什么
- 搜索项目时会触发什么
- 打开某项目详情时会触发什么
- 进入某榜单时会触发什么

这样才能判断一个接口究竟属于：

- 首页初始化
- 搜索
- 详情拉取
- 排名榜单
- 周边统计

### 阶段 4：谨慎重放

只有满足下面条件，才值得尝试浏览器外重放：

1. 你已经拿到完整 body
2. 你知道它由哪个页面动作触发
3. 你确认它不是只返回占位布尔值
4. 你确认 headers / cookies / origin / referer 不缺关键项

否则优先继续用浏览器上下文抓。

## 不推荐的路径

### 1. 只根据接口名猜用途

比如名字看起来像“list_page”，但不代表直接 POST 就能拿数据。

### 2. 只看 status code

`200` 不代表有真实业务数据，`data: true` 也不代表成功。

### 3. 跳过页面动作上下文

如果不知道“这个请求是在点击什么之后触发的”，后面很难稳定复现。

## 成功判定

RootData 一条逆向链路要算稳定，至少要满足：

1. 你知道它对应哪类页面动作
2. 你能稳定拿到真实业务字段，而不是布尔值
3. 你能说明它是否依赖浏览器上下文
4. 失败时能回退到网络捕获重看

## 常见失败模式

### 1. 直接 403

原因：

- 脱离浏览器上下文
- 缺 cookies / headers / origin / referer
- 触发站点风控

处理：

- 回到浏览器会话里抓真实请求
- 先对齐真实请求形状，再考虑重放

### 2. 200 但只有 `true`

原因：

- body 不完整
- 参数类型不对
- 页面对接口有额外前置动作

处理：

- 找对应页面动作
- 比较真实请求体和你重放的差异

### 3. 500

原因：

- body 虽然“像样”，但仍不符合后端预期
- 站点要求的上下文没建立

处理：

- 回看请求顺序
- 不要孤立分析单个 endpoint

## AI 接手时最重要的原则

如果 AI 继续做 RootData 逆向，优先级应该是：

1. 先抓真实浏览器网络事件
2. 先把页面动作和接口绑定
3. 先确认哪类响应是真数据
4. 最后才尝试抽离成浏览器外请求

## 可直接提给 AI 的任务描述

你要维护一个 RootData 抓取工作流。不要把“能请求到某个 endpoint”当成成功。优先依赖真实浏览器 + CDP 抓包，建立页面动作与请求的映射，找出真正返回结构化业务数据的接口。只有在完整确认请求形状和上下文后，才尝试浏览器外重放。

