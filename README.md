# 低空物流可视化仪表板

本目录是一组围绕上海及长三角低空物流、无人机配送和产业分析制作的静态仪表板页面，另带一个独立的报告配图生成器示例。页面不连接实时业务数据或后端数据库。

## 打开仪表板

从项目根目录启动静态文件服务：

```bash
python3 -m http.server 8000
```

浏览器打开 <http://127.0.0.1:8000/>，从首页选择页面。也可以直接打开 `index.html`；使用静态服务时，`dashboard-overview.html` 内的链接可在此项目的子路径下正常工作。

首页提供 16 个入口，覆盖：

- 配送与物流：上海无人机配送、医疗配送、工业应用、长三角特色经济带、市场增长和特色行业
- 运营与用户：运行状态监控、用户画像、商家应用格局
- 产业分析：医疗应用标准、政府支持、收入模式、成本结构和核心价值

此外，根目录还有 `advanced-dashboard.html`、`dashboard-overview.html`、`echarts-dashboard.html`、`investment-dashboard.html`、`medical-logistics-dashboard.html`、`policy-support-dashboard.html`、`regional-comparison-dashboard-backup.html`、`technology-trends-dashboard.html`、供应链专题页面，以及若干标为 backup 或 test 的历史页面。它们可从文件名直接打开；backup 与 test 页面是存档或调试入口。

## 报告配图生成器

这是与静态仪表板分开的 Node.js 示例服务。它根据表单内容生成图片 URL，图片由外部 Pollinations 服务提供；需要可访问该服务的网络，离线环境不能生成图片。

```bash
npm ci
npm start
```

然后打开 <http://127.0.0.1:3000/image-generator.html>。默认端口是 `3000`，可通过 `PORT` 环境变量更改。当前实现没有调用 OpenAI SDK，`.env.example` 中的 `OPENAI_API_KEY` 不参与这条生成流程。

## 目录入口

| 文件 | 用途 |
|---|---|
| `index.html` | 仪表板集合首页 |
| `dashboard-overview.html` | 低空物流概览及专题入口 |
| `advanced-dashboard.html` | 综合指挥中心 |
| `image-generator.html` | 报告配图生成器前端 |
| `image-generator-server.js` | 配图生成器的 Express 服务 |
| `*-backup.html`、`test-*.html` | 历史备份或调试页面 |

静态仪表板无需安装 Node 依赖。只有使用图片生成器服务时才需要执行 `npm ci`。
