# 小拾山茶事 · 茶叶店 AI 运营配置

**行业**：茶叶零售 / 社区店
**定位**：小区邻里茶店，温馨烟火风
**主营**：红茶、绿茶、白茶，到店下午茶，文创手工作品
**客群**：上班族、宝妈、小区长辈、年轻文艺群体
**视频规格**：竖屏 9:16，时长 15-30秒，4K超清

---

## 门店信息

- 店名：小拾山茶事
- 定位：小区社区茶店
- 主营：红茶、绿茶、白茶，手工文创
- 风格：温馨、治愈、邻里感
- 视频规格：竖屏 9:16，15-30秒

---

## 账号

| 平台 | 账号名 | 说明 |
|------|--------|------|
| 抖音 | `tea_shop` | 创作者账号，已登录验证 |
| 小红书 | `tea_shop` | 专业号，已登录验证 |

---

## 每日工作流

### 早上 9:00（自动）

1. Hermes 调用 `tea-daily` skill 生成当日内容
2. 内容保存到 `~/tea-content/YYYY-MM-DD/`

### 白天（人工）

1. 打开 Happy Horse
2. 复制 `prompt.txt` 中的视频提示词
3. 生成视频，下载到 `~/Videos/`

### 下午 6:00（自动）

1. Hermes 调用 `social-auto-upload` 发布到抖音和小红书
2. 发布成功后推送通知

---

## 文件目录

```
~/tea-content/
└── 2026-05-31/
    ├── topic.txt              # 选题
    ├── prompt.txt             # HappyHorse 提示词
    ├── copy-douyin.txt       # 抖音文案
    └── copy-xiaohongshu.txt   # 小红书文案

~/Videos/
└── 小拾山茶事_20260531.mp4

~/social-auto-upload/
├── cookies/                   # CLI cookie
├── cookiesFile/               # Web UI cookie（已同步）
└── db/database.db            # 账号数据库
```

---

## 发布命令

```bash
cd ~/social-auto-upload
source ~/.venv-sau/bin/activate
export https_proxy=http://127.0.0.1:7890
export http_proxy=http://127.0.0.1:7890

# 发布到抖音（--headed 手动确认）
python sau_cli.py douyin upload-video \
  --account tea_shop \
  --file ~/Videos/小拾山茶事_20260531.mp4 \
  --title "..." \
  --desc "..." \
  --tags "茶叶,茶文化,下午茶,喝茶日常,小区茶店" \
  --headed

# 发布到小红书
python sau_cli.py xiaohongshu upload-video \
  --account tea_shop \
  --file ~/Videos/小拾山茶事_20260531.mp4 \
  --title "..." \
  --desc "..." \
  --headed
```

---

## 定时任务

```bash
# 每天早上9点生成内容
hermes cron add \
  --name "tea-daily-content" \
  --schedule "0 9 * * *" \
  --prompt "调用 tea-daily skill，生成当日内容到 ~/tea-content/"

# 每天下午6点发布视频
hermes cron add \
  --name "tea-publish" \
  --schedule "0 18 * * *" \
  --prompt "读取 ~/Videos 最新视频，发布到抖音和小红书"
```

---

## 相关 Skills

- `tea-topic` — 选题策划
- `tea-prompt` — HappyHorse 视频提示词
- `tea-copy` — 多平台文案生成
- `tea-reply` — 评论自动回复
- `tea-daily` — 每日定时调度
- `social-auto-upload` — 多平台自动发布
- `cookie-sync` — 账号同步脚本
