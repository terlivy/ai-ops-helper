# cookie-sync：CLI cookie → Web UI 同步

## 用途

`social-auto-upload` 的 CLI 和 Web UI 使用**两套独立的 cookie 系统**：

| 系统 | Cookie 位置 | 账号信息 |
|------|------------|---------|
| CLI | `cookies/*.json` | 文件名即账号名 |
| Web UI | `cookiesFile/*.json` + SQLite | `db/database.db` 的 `user_info` 表 |

每次 CLI 扫码登录新账号后，需要运行本脚本同步到 Web UI。

---

## 同步脚本

```python
import sqlite3, shutil, os
from pathlib import Path

BASE = Path.home() / "social-auto-upload"
SRC  = BASE / "cookies"
DEST = BASE / "cookiesFile"
DB   = BASE / "db" / "database.db"

# ── 配置区（每次改这里）─────────────────────────────────
PLATFORM_MAP = {"douyin": 3, "xiaohongshu": 1, "ks": 4, "tencent": 2}
platform_key = "douyin"   # ← douyin | xiaohongshu | ks | tencent
account_name = "tea_shop" # ← 显示名称
# ──────────────────────────────────────────────────────

cookie_files = [f for f in os.listdir(SRC)
                if f.startswith(platform_key) and f.endswith(".json")]

if not cookie_files:
    print(f"❌ 未找到 {platform_key} 的 cookie 文件")
    exit(1)

for cf in cookie_files:
    shutil.copy2(SRC / cf, DEST / cf)
    print(f"✅ 已复制 {cf}")

conn = sqlite3.connect(DB)
cur = conn.cursor()
cur.execute("""
    INSERT OR IGNORE INTO user_info (type, filePath, userName, status)
    VALUES (?, ?, ?, 1)
""", (PLATFORM_MAP[platform_key], cookie_files[0], account_name))
conn.commit()
conn.close()

print(f"✅ 数据库更新完成")
print(f"   type={PLATFORM_MAP[platform_key]}, filePath={cookie_files[0]}, userName={account_name}")
```

---

## 平台类型码

| platform_key | type 值 | 平台 |
|-------------|---------|------|
| `douyin` | 3 | 抖音 |
| `xiaohongshu` | 1 | 小红书 |
| `ks` | 4 | 快手 |
| `tencent` | 2 | 视频号 |

---

## 验证

```bash
# 1. 确认 cookie 文件已复制
ls ~/social-auto-upload/cookiesFile/

# 2. 确认数据库记录
sqlite3 ~/social-auto-upload/db/database.db "SELECT * FROM user_info"

# 3. 刷新 Web UI 账号管理页，应能看到对应账号
```

---

## 一键同步所有已登录账号

```python
import sqlite3, shutil, os
from pathlib import Path

BASE = Path.home() / "social-auto-upload"
SRC  = BASE / "cookies"
DEST = BASE / "cookiesFile"
DB   = BASE / "db" / "database.db"

PLATFORM_MAP = {"douyin": 3, "xiaohongshu": 1, "ks": 4, "tencent": 2}

conn = sqlite3.connect(DB)
cur = conn.cursor()

for platform_key, type_val in PLATFORM_MAP.items():
    cookie_files = [f for f in os.listdir(SRC)
                    if f.startswith(platform_key) and f.endswith(".json")]
    for cf in cookie_files:
        shutil.copy2(SRC / cf, DEST / cf)
        cur.execute("""
            INSERT OR IGNORE INTO user_info (type, filePath, userName, status)
            VALUES (?, ?, ?, 1)
        """, (type_val, cf, platform_key))
        print(f"✅ {cf}")

conn.commit()
conn.close()
print("🎉 全部同步完成")
```
