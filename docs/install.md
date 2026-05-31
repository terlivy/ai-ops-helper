# 安装指南

## 前置要求

- Python 3.14（必须，不能用系统 Python）
- macOS / Linux
- Git

## 第一步：克隆项目

```bash
git clone https://github.com/terlivy/ai-ops-helper.git
cd ai-ops-helper
```

## 第二步：安装 social-auto-upload

```bash
# 克隆 social-auto-upload（上游项目）
cd ~
git clone https://github.com/dreammis/social-auto-upload.git
cd social-auto-upload

# 创建虚拟环境（必须 Python 3.14）
python3.14 -m venv ~/.venv-sau
source ~/.venv-sau/bin/activate

# 安装依赖
pip install -r requirements.txt

# 安装 Playwright 浏览器
playwright install chromium
```

## 第三步：配置代理（国内必须）

```bash
# ClashX Pro 默认端口 7890
export https_proxy=http://127.0.0.1:7890
export http_proxy=http://127.0.0.1:7890
```

## 第四步：创建必要目录

```bash
mkdir -p ~/social-auto-upload/{cookiesFile,videoFile,db}
```

## 第五步：初始化数据库

```bash
cd ~/social-auto-upload
source ~/.venv-sau/bin/activate
python sau_backend/createTable.py
```

## 第六步：登录平台账号

```bash
cd ~/social-auto-upload
source ~/.venv-sau/bin/activate
export https_proxy=http://127.0.0.1:7890
export http_proxy=http://127.0.0.1:7890

# 抖音登录（弹出浏览器窗口扫码）
python sau_cli.py douyin login --account {你的账号名} --headed

# 小红书登录
python sau_cli.py xiaohongshu login --account {你的账号名} --headed

# 验证
python sau_cli.py douyin check --account {你的账号名}
```

## 第七步：同步账号到 Web UI

CLI 登录后需要同步到 Web UI，详见 `skills/cookie-sync.md`

## 第八步：启动 Web UI（可选）

```bash
cd ~/social-auto-upload
source ~/.venv-sau/bin/activate

# 终端1：后端
python sau_backend.py

# 终端2：前端
cd sau_frontend && npm install && npm run dev
```

访问 `http://localhost:5173`

## 验证安装

```bash
source ~/.venv-sau/bin/activate
cd ~/social-auto-upload

# 检查抖音 cookie
python sau_cli.py douyin check --account {账号名}

# 检查小红书 cookie
python sau_cli.py xiaohongshu check --account {账号名}
```

## 常见问题

### `playwright install chromium` 失败

```bash
playwright install chromium --registry https://npmmirror.com/mirrors/playwright/
```

### `sau_cli.py` 找不到

确保在 `~/social-auto-upload/` 目录下运行，且虚拟环境已激活。

### 扫码登录后 cookie 过期

重新扫码登录即可，cookie 会自动更新。

### Web UI 账号选择为空

运行 `cookie-sync` 脚本同步账号，详见对应 skill。
