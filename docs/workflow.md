# 工作流

## 两种运营方式

### 方式一：纯 CLI（适合定时任务）

全自动化，cronjob 触发：

```bash
# 读取视频文件 + 调用 sau_cli.py 发布
python sau_cli.py douyin upload-video \
  --account {账号} \
  --file ~/Videos/latest.mp4 \
  --title "{标题}" \
  --desc "{简介}" \
  --tags "{标签}"
```

### 方式二：Web UI（适合手动审核）

人工预览后再发布：

1. 打开 `http://localhost:5173`
2. 账号管理 → 确认账号状态正常
3. 发布中心 → 选择平台 → 上传视频 → 填标题
4. 选择账号 → 声明原创（可选）→ 发布

---

## 定时发布配置

```bash
# 每天早上 9 点生成内容（配合 tea-daily skill）
hermes cron add \
  --name "content-gen" \
  --schedule "0 9 * * *" \
  --prompt "执行今日内容生成，保存到 ~/tea-content/"

# 每天下午 6 点发布视频
hermes cron add \
  --name "auto-publish" \
  --schedule "0 18 * * *" \
  --prompt "读取 ~/Videos 最新视频，发布到抖音和小红书"
```

---

## 手动发布流程

### 发布前检查清单

- [ ] 视频画面清晰稳定
- [ ] 封面有吸引力
- [ ] 标题符合平台风格（抖音≤30字）
- [ ] 标签数量合适（抖音8-10个，小红书5-8个）
- [ ] 无敏感词

### 发布步骤

1. **生成/获取视频** → 保存到 `~/Videos/`
2. **生成文案** → tea-copy skill 生成多平台标题+正文
3. **发布** → CLI 或 Web UI
4. **复盘** → 一周后查看播放数据，调整选题方向
