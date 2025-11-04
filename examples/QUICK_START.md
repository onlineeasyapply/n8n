# Telegram 语音关键词分析工作流 - 快速开始指南

## 🚀 5分钟快速部署（简化版）

### 你需要准备的：

1. **Telegram Bot Token**
   - 和 [@BotFather](https://t.me/BotFather) 对话创建机器人
   - 获取 API Token

2. **OpenAI API Key**
   - 访问 [OpenAI Platform](https://platform.openai.com/api-keys)
   - 创建 API Key

3. **Google Sheet**
   - 创建一个新的 Google Sheet
   - 复制 Spreadsheet ID（在 URL 中）

### 步骤：

#### 1️⃣ 导入工作流

```bash
# 如果你有 n8n CLI
n8n import:workflow --input=./examples/telegram-keyword-workflow-simple.json

# 或者在 n8n Web UI 中
# Import from File → 选择 telegram-keyword-workflow-simple.json
```

#### 2️⃣ 配置凭证

在 n8n 中配置以下3个凭证：

**A. Telegram API**
- Access Token: `你的Bot Token`

**B. OpenAI API**
- API Key: `sk-...`

**C. Google Sheets OAuth2**
- 点击 "Connect my account" 授权

#### 3️⃣ 修改配置

在工作流中找到这两处，替换为你的 Spreadsheet ID：

1. "保存到 Google Sheets" 节点 → `YOUR_SPREADSHEET_ID_HERE`
2. "发送 Telegram 通知" 节点 → 消息中的链接

#### 4️⃣ 激活工作流

点击右上角开关：`Inactive` → `Active`

#### 5️⃣ 测试

1. 打开 Telegram，找到你的机器人
2. 发送语音："我想了解咖啡店的营销关键词"
3. 等待20秒左右
4. 收到关键词分析结果！

---

## 🔥 完整版（带 Google 搜索）

### 额外需要：

4. **SerpAPI Key** （免费100次/月）
   - 访问 [SerpAPI](https://serpapi.com/)
   - 注册并获取 API Key

### 使用完整版工作流：

导入 `telegram-keyword-workflow.json` 而不是简化版，然后配置 SerpAPI 凭证。

---

## 📊 两个版本的区别

| 功能 | 简化版 | 完整版 |
|------|--------|--------|
| 语音转文字 | ✅ | ✅ |
| AI 生成关键词 | ✅（基于知识库） | ✅（基于实际搜索） |
| Google 搜索 | ❌ | ✅ |
| 存入 Google Sheets | ✅ | ✅ |
| Telegram 通知 | ✅ | ✅ |
| 所需 API | 2个 | 3个 |
| 月成本估算 | ~$1.5 | ~$2.6 |
| 准确度 | 较好 | 更好 |

---

## 💡 使用技巧

### 语音消息示例

好的语音消息示例：
- ✅ "我想了解咖啡店的营销关键词"
- ✅ "帮我分析健身房行业的推广策略"
- ✅ "生成在线教育平台的 SEO 关键词"

不好的示例：
- ❌ "关键词"（太简短）
- ❌ 发送文本消息（必须是语音）

### Google Sheet 建议格式

| 时间 | 查询的行业 | 关键词列表 | 聊天ID | 用户名 |
|------|-----------|-----------|--------|-------|
| 2025-11-04 | 咖啡店 | 手冲咖啡, 精品咖啡... | 123456 | 张三 |

---

## ⚠️ 常见问题

### Q1: 机器人没有响应？

**检查清单：**
- [ ] 工作流是否已激活？
- [ ] Webhook 是否正确设置？
- [ ] 凭证是否配置正确？

**解决方法：**
```bash
# 手动设置 Telegram Webhook
curl "https://api.telegram.org/bot{YOUR_TOKEN}/setWebhook?url={N8N_WEBHOOK_URL}"
```

### Q2: 语音转文字失败？

**可能原因：**
- 语音太短（<1秒）
- 语音太长（>25MB）
- 背景噪音太大

**解决方法：**
- 说话清晰，时长3-30秒
- 在安静环境录制

### Q3: Google Sheets 写入失败？

**检查：**
- Spreadsheet ID 是否正确？
- 是否有编辑权限？
- OAuth2 是否授权？

### Q4: 成本会不会很高？

**成本控制：**
- 使用简化版：无需 SerpAPI
- OpenAI Whisper：$0.006/分钟（30秒 ≈ $0.003）
- GPT-4o：每次约 $0.01-0.02
- 每天10次查询 ≈ 月成本 $1.5

---

## 📚 更多资源

- **完整配置指南**: `telegram-keyword-workflow-README.md`
- **n8n 文档**: https://docs.n8n.io/
- **OpenAI API 文档**: https://platform.openai.com/docs
- **Telegram Bot API**: https://core.telegram.org/bots/api

---

## 🎯 下一步

完成基础配置后，你可以：

1. **添加错误处理** - 配置错误通知
2. **优化 Prompt** - 调整 AI 指令以获得更好的结果
3. **添加缓存** - 避免重复查询相同行业
4. **多语言支持** - 修改 Whisper 的 language 参数
5. **定期报告** - 添加 Schedule Trigger 生成周报

---

**需要帮助？**
- 查看完整文档：`telegram-keyword-workflow-README.md`
- 访问 n8n 社区：https://community.n8n.io/

**祝你使用愉快！** 🎉
