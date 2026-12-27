> 本静态监测页已停止更新。小宇宙/YouTube 播客每日自动追踪与沉淀已迁移至 [podcast-daily-to-feishu](https://github.com/jiawen-w/podcast-daily-to-feishu)、[ai-living-book](https://github.com/jiawen-w/ai-living-book) 与 [ai-hot-radar](https://github.com/jiawen-w/ai-hot-radar)，本仓库已归档保留。

# 小宇宙科技播客 · 单集监测

每天自动监测一批小宇宙科技播客频道的最新单集，新增内容自动更新到此页面：

👉 **访问页面**：https://jiawen-w.github.io/xiaoyuzhou-tech-podcast-monitor/

## 监测频道

| 频道 | 简介 |
|---|---|
| 硅谷101 | 泓君主持的深度科技访谈，关注 AI 与产业前沿 |
| 声动早咖啡 | 声动活泼出品，工作日晨间商业科技轻解读 |
| What's Next｜科技早知道 | 声动活泼出品，全球科技与商业格局 |
| 商业就是这样 | 第一财经杂志，用易懂语言解读商业现象 |
| 疯投圈 | 投资人黄海、Rio 的投资视角商业讨论 |
| 硬地骇客 | 独立开发者/小生意方向的程序员播客 |
| 晚点聊 LateTalk | 晚点 LatePost 出品，一手科技访谈 |
| 乱翻书 | 潘乱主理，科技考古、行业观察、公司兴衰 |
| 三五环 | 刘飞主理，产品经理视角的局内人聊天 |
| 代码之外 Beyond Code | GeekPlux / Randy / 勾股 的程序员闲聊 |
| OnBoard! | 美元 VC Monica 主持，AI 创业与融资讨论 |
| 张小珺Jùn｜商业访谈录 | 张小珺的深度商业人物访谈 |

## 更新机制

- 豆包定时任务「小宇宙科技播客监测」每天 09:30 触发
- 抓取各频道小宇宙主页最新单集 → 与历史去重 → 新增条目追加到 `episodes.json` 并同步更新本仓库 → 自动 push，GitHub Pages 即时刷新
- 页面按发布日期倒序分组，支持按频道筛选

## 文件结构

| 文件 | 说明 |
|---|---|
| `index.html` | GitHub Pages 主页面（读取 `episodes.json` 渲染） |
| `episodes.json` | 结构化单集数据，每日追加 |
| `fetch_xiaoyuzhou.py` | 抓取脚本：拉取各频道主页 `__NEXT_DATA__` 解析最新单集 |
