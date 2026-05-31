# ai-ops-helper

**多平台内容运营工具箱**——用 AI 自动发布视频到抖音/小红书/视频号/快手，支持 CLI 和 Web UI。

一个项目，多个行业通用。按平台/账号分组组织，无需重复造轮子。

## 支持平台

| 平台 | CLI | Web UI | 定时发布 |
|------|-----|--------|---------|
| 抖音 | ✅ | ✅ | ✅ |
| 小红书 | ✅ | ✅ | ✅ |
| 快手 | ✅ | ✅ | ✅ |
| 视频号 | ⬜ | ⬜ | ❌ |

## 快速开始

```bash
# 克隆项目
git clone https://github.com/terlivy/ai-ops-helper.git
cd ai-ops-helper

# 跟着 docs/install.md 操作
```

## 核心 Skill

| Skill | 用途 |
|-------|------|
| `social-auto-upload` | 多平台自动发布（核心） |
| `cookie-sync` | CLI cookie → Web UI 自动同步 |
| `multi-platform-post` | 定时批量发布 |

## 项目结构

```
ai-ops-helper/
├── skills/              # Hermes Skills（通用模板）
├── scripts/             # 运营脚本
├── docs/                # 安装和配置文档
└── templates/           # 各行业示例
    └── tea-shop/        # 茶叶店完整配置示例
```

## 各平台文档

- [安装指南](docs/install.md)
- [平台配置](docs/platforms.md)
- [工作流](docs/workflow.md)
