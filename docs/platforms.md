# 平台配置

## 抖音

### 支持功能
- 视频发布 ✅
- 商品链接 ✅
- 定时发布 ✅

### CLI 命令

```bash
cd ~/social-auto-upload
source ~/.venv-sau/bin/activate

# 登录（弹出浏览器窗口扫码）
python sau_cli.py douyin login --account {账号名} --headed

# 验证 cookie
python sau_cli.py douyin check --account {账号名}

# 发布视频（--headed 手动确认发布，不加全自动）
python sau_cli.py douyin upload-video \
  --account {账号名} \
  --file /path/to/video.mp4 \
  --title "标题（30字内）" \
  --desc "简介" \
  --tags "标签1,标签2,标签3" \
  --headed
```

### 注意事项
- 视频大小：≤4GB
- 封面建议：1080×1920（竖屏）
- `--headed` 模式打开浏览器，手动点发布，适合验证流程
- 不加 `--headed` 为全自动发布

---

## 小红书

### 支持功能
- 视频发布 ✅

### CLI 命令

```bash
cd ~/social-auto-upload
source ~/.venv-sau/bin/activate

# 登录
python sau_cli.py xiaohongshu login --account {账号名} --headed

# 验证 cookie
python sau_cli.py xiaohongshu check --account {账号名}

# 发布视频
python sau_cli.py xiaohongshu upload-video \
  --account {账号名} \
  --file /path/to/video.mp4 \
  --title "标题" \
  --desc "简介" \
  --headed
```

### 注意事项
- 正文限制：1000字以内
- 标签限制：10个以内

---

## 快手

### 支持功能
- 视频发布 ✅

### CLI 命令

```bash
cd ~/social-auto-upload
source ~/.venv-sau/bin/activate

# 登录
python sau_cli.py ks login --account {账号名} --headed

# 发布视频
python sau_cli.py ks upload-video \
  --account {账号名} \
  --file /path/to/video.mp4 \
  --title "标题" \
  --desc "简介" \
  --headed
```

---

## 视频号

### 支持功能
- 视频发布 ❌（CLI 开发中）

### 当前方案
手动发布到视频号助手后台

---

## 平台对比

| 平台 | 自动发布 | CLI | Web UI | 定时发布 | 图文 |
|------|---------|-----|--------|---------|------|
| 抖音 | ✅ | ✅ | ✅ | ✅ | ❌ |
| 小红书 | ✅ | ✅ | ✅ | ❌ | ❌ |
| 快手 | ✅ | ✅ | ✅ | ❌ | ❌ |
| 视频号 | ❌ | ❌ | ❌ | ❌ | ❌ |
