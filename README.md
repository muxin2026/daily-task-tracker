# 每日功课追踪器

## 🌐 在线访问

**GitHub Pages**: [https://muxin2026.github.io/daily-task-tracker/](https://muxin2026.github.io/daily-task-tracker/)

> ⚠️ **注意**: 如果无法访问,请在 GitHub 仓库设置中启用 Pages 功能:
> 1. 访问 [Settings > Pages](https://github.com/muxin2026/daily-task-tracker/settings/pages)
> 2. Source 选择 "Deploy from a branch"
> 3. Branch 选择 "main" + "/ (root)"
> 4. 点击 Save,等待 2-5 分钟即可访问

---

## 功能说明

本应用现已支持**GitHub Gist云端存储**,实现:
- ✅ 多人多设备数据同步
- ✅ 数据永久保存在云端
- ✅ 实时统计汇总
- ✅ 自动备份

## 设置步骤

### 1. 获取GitHub Personal Access Token

1. 访问 [GitHub Tokens页面](https://github.com/settings/tokens)
2. 点击 **"Generate new token (classic)"**
3. 填写Note(如: "Daily Task Tracker")
4. 勾选权限:
   - ✅ **gist** (必须)
5. 点击 **"Generate token"**
6. **复制生成的Token**(只显示一次,请妥善保存!)

### 2. 启用云端存储

1. 打开 `daily-task-tracker.html`
2. 首次打开时会提示输入GitHub Token
3. 粘贴刚才复制的Token
4. 系统会自动创建Gist并启用云端存储

### 3. 分享使用

**其他用户使用方式**:
1. 将HTML文件发送给其他人
2. 他们打开时输入**同一个GitHub Token**
3. 所有人共享同一份云端数据!

## 工作原理

- **本地存储**: 数据同时保存在浏览器localStorage(离线可用)
- **云端同步**: 每次操作后自动同步到GitHub Gist
- **冲突处理**: 最后保存的版本为准

## 数据安全

- Gist默认设为**私有**(private)
- 只有知道Token的人才能访问
- 建议只在信任的团队成员间分享Token

## 常见问题

### Q: 不想用云端存储怎么办?
A: 首次打开时留空Token,即可使用纯本地存储

### Q: 如何切换回本地存储?
A: 清除浏览器的localStorage中的 `daily_task_github_token`

### Q: 数据会丢失吗?
A: 不会,数据同时保存在本地和云端,双重保障

### Q: GitHub Gist有容量限制吗?
A: 单个Gist最大10MB,足够存储多年的打卡数据

## 技术支持

如遇问题,请检查:
1. Token是否正确
2. 网络连接是否正常
3. 浏览器控制台是否有错误信息

---
**注意**: Token具有写入权限,请妥善保管,不要泄露给陌生人!
