# toutiao-daily

今日头条 AI 科技图文自动供稿仓库（由 Antigravity `toutiao-radar-daily` Skill 每日北京时间 **08:00** 和 **18:00** 自动更新，供 Meta Muse 每日 **08:30** 和 **18:30** 读取并发布）。

## 目录结构

```text
toutiao-daily/
├── latest/                # 固定路径，每次自动覆盖更新（不设永久底稿库）
│   ├── article.md         # 可直接发今日头条的纯成品图文（单一定稿标题 <= 30 字）
│   ├── meta.json          # 给 Muse 校验防重发与填图的元数据
│   └── images/            # 混搭配图（无字干净封面 + 官方实截原图 + 中文速查卡）
├── published_ids.txt      # 轻量已写雷达 ID 记录，防止重复选题
├── MUSE_SKILL.md          # 直接复制发给 Muse 的定时执行指令
└── README.md
```

## 工作流分工

1. **供稿端（Antigravity 定时任务，每日 BJ 08:00 & 18:00）**：直连 Supabase `radar_items` 选高热安全 AI 题材 → 多源核验一手官方资料 → 2× 高清截取官方原榜/曲线/演示图并混搭干净头图/中文速查卡 → 按今日头条科技精选排版写稿 → 覆盖推送到 `latest/`。
2. **发布端（Meta Muse，每日 BJ 08:30 & 18:30）**：读取固定路径 `latest/meta.json`、`latest/article.md` 与 `latest/images/` → 头条后台查重防重发 → 上传原图、设单图封面、填入正文与话题 → 存草稿或发布。
