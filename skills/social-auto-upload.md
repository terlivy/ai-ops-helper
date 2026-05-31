# social-auto-upload 多平台自动发布

**用途**：通过 `social-auto-upload` 自动发布视频到抖音/小红书/快手，支持 CLI 和 Web UI 两种方式。

## 项目结构

```
~/social-auto-upload/
├── cookies/              # CLI cookie（扫码后自动写入）
├── cookiesFile/         # Web UI cookie（需手动同步）
├── db/database.db       # SQLite：账号表 + 文件表
├── videoFile/           # 上传视频目录
├── sau_backend.py       # Flask 后端（端口 5409）
├── sau_frontend/        # Vue3 前端（端口 5173）
├── myUtils/postVideo.py # 发布核心逻辑
└── uploader/
    ├── douyin_uploader/main.py
    ├── xiaohongshu_uploader/main.py
    ├── tencent_uploader/main.py
    └── ks_uploader/main.py
```

**CLI 和 Web UI 使用两套独立的 cookie 系统**，需通过 `cookie-sync` skill 同步。

---

## 启动

```bash
cd ~/social-auto-upload
source ~/.venv-sau/bin/activate

# 后端
python sau_backend.py &

# 前端（开发用）
cd sau_frontend && npm run dev &
```

访问 `http://localhost:5173`

---

## 快速发布

```bash
cd ~/social-auto-upload
source ~/.venv-sau/bin/activate

# 抖音发布
python sau_cli.py douyin upload-video \
  --account {ACCOUNT} \
  --file /path/to/video.mp4 \
  --title "{标题}" \
  --desc "{简介}" \
  --tags "{标签1},{标签2}" \
  --headed    # 手动确认（推荐首次）

# 小红书发布
python sau_cli.py xiaohongshu upload-video \
  --account {ACCOUNT} \
  --file /path/to/video.mp4 \
  --title "{标题}" \
  --desc "{简介}" \
  --headed

# 快手发布
python sau_cli.py ks upload-video \
  --account {ACCOUNT} \
  --file /path/to/video.mp4 \
  --title "{标题}" \
  --desc "{简介}" \
  --headed
```

---

## 账号登录

```bash
cd ~/social-auto-upload
source ~/.venv-sau/bin/activate

# 扫码登录（--headed 弹出浏览器窗口）
python sau_cli.py douyin login --account {ACCOUNT} --headed
python sau_cli.py xiaohongshu login --account {ACCOUNT} --headed
python sau_cli.py ks login --account {ACCOUNT} --headed

# 验证 cookie 有效
python sau_cli.py douyin check --account {ACCOUNT}
```

---

## Web UI 发布流程

1. 启动后端和前端（见上）
2. 打开 `http://localhost:5173`
3. **账号管理** → 添加账号（扫码或手动导入 cookie）
4. **发布中心** → 选择平台 → 上传视频 → 填标题 → 选择账号 → 发布

---

## 数据库结构

### user_info（账号表）

| 列 | 类型 | 说明 |
|----|------|------|
| id | INTEGER | 主键自增 |
| type | INTEGER | 1=小红书, 2=视频号, 3=抖音, 4=快手 |
| filePath | TEXT | cookie 文件名 |
| userName | TEXT | 显示名称 |
| status | INTEGER | 0=异常, 1=正常, -1=验证中 |

### file_records（文件表）

| 列 | 类型 | 说明 |
|----|------|------|
| id | INTEGER | 主键 |
| filename | TEXT | 原始文件名 |
| filesize | REAL | MB |
| file_path | TEXT | 保存文件名（含 UUID）|

---

## API 端点

| 端点 | 方法 | 说明 |
|------|------|------|
| `/getAccounts` | GET | 快速获取账号列表（不验证） |
| `/getValidAccounts` | GET | 获取账号并验证 cookie |
| `/upload` | POST | 上传视频到 `videoFile/` |
| `/postVideo` | POST | 发布视频 |
| `/getFiles` | GET | 获取已上传文件列表 |
| `/deleteFile` | GET | 删除文件和记录 |

---

## 常见问题

**「选择账号」弹窗为空**
1. 后端是否运行：`curl -s http://localhost:5409/getAccounts`
2. 数据库有数据：`sqlite3 ~/social-auto-upload/db/database.db "SELECT * FROM user_info"`
3. 账号 type 和平台是否匹配

**上传失败**：确认 `videoFile/` 目录存在
**后端 404**：确认 Flask 在正确目录启动

---

## 已修复 Bug

**抖音发布死循环**：原代码 `publish_clicked = True` 在 `try` 块内，`wait_for_url` 超时抛异常时该行被跳过，导致每次循环重重点发布按钮。

**修复**：`publish_clicked = True` 移到 `wait_for_url` 调用**之前**。
