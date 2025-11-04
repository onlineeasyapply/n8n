# Telegram 语音关键词分析工作流 - 配置指南

## 工作流概览

这是一个完整的 n8n 自动化工作流程，可以：
1. 接收 Telegram 语音消息
2. 使用 OpenAI Whisper 将语音转换为文字
3. 使用 AI 生成搜索查询
4. 执行 Google 搜索
5. 使用 AI 分析搜索结果并提取关键词
6. 将结果保存到 Google Sheets
7. 通过 Telegram 发送通知

## 工作流程图

```
Telegram Trigger
    ↓
检查是否为语音消息
    ↓
获取语音文件路径
    ↓
下载语音文件
    ↓
OpenAI Whisper 语音转文字
    ↓
AI 生成搜索查询
    ↓
拆分搜索查询
    ↓
循环处理每个查询 → 执行 Google 搜索
    ↓
聚合搜索结果
    ↓
AI 分析并提取关键词
    ↓
保存到 Google Sheets
    ↓
发送 Telegram 通知
```

## 前置准备

### 1. Telegram Bot Token

1. 打开 Telegram，搜索 [@BotFather](https://t.me/BotFather)
2. 发送 `/newbot` 命令
3. 按照提示设置机器人名称和用户名
4. 获取 API Token（格式：`123456789:ABCdefGHIjklMNOpqrsTUVwxyz`）

### 2. OpenAI API Key

1. 访问 [OpenAI Platform](https://platform.openai.com/)
2. 登录或注册账号
3. 进入 [API Keys](https://platform.openai.com/api-keys) 页面
4. 点击 "Create new secret key" 创建 API 密钥
5. 复制并保存密钥（格式：`sk-...`）

### 3. SerpAPI API Key（用于 Google 搜索）

1. 访问 [SerpAPI](https://serpapi.com/)
2. 注册账号（提供免费配额：100次搜索/月）
3. 进入 [Dashboard](https://serpapi.com/dashboard)
4. 复制 API Key

**替代方案**：如果不想使用 SerpAPI，可以使用：
- Google Custom Search JSON API（需要在 Google Cloud Console 配置）
- 直接让 AI 根据其知识库生成关键词（跳过搜索步骤）

### 4. Google Sheets

1. 创建一个新的 Google Sheet
2. 从浏览器地址栏复制 Spreadsheet ID
   - 地址格式：`https://docs.google.com/spreadsheets/d/{SPREADSHEET_ID}/edit`
3. 确保工作表名称为 `Sheet1`，或者修改工作流中的配置
4. 建议表头：`时间` | `查询的行业` | `关键词列表` | `聊天ID`

## n8n 配置步骤

### 步骤 1：导入工作流

1. 登录 n8n
2. 点击右上角 "+" 按钮
3. 选择 "Import from File" 或 "Import from URL"
4. 选择 `telegram-keyword-workflow.json` 文件
5. 工作流将被导入到你的 n8n 实例

### 步骤 2：配置凭证

#### 2.1 Telegram API 凭证

1. 在工作流中，点击任意 Telegram 节点
2. 在 "Credentials" 下拉菜单中，点击 "Create New Credential"
3. 输入：
   - **Credential Name**: `Telegram API`
   - **Access Token**: 粘贴你的 Telegram Bot Token
4. 点击 "Save"

#### 2.2 OpenAI API 凭证

1. 点击任意 OpenAI 节点
2. 创建新凭证：
   - **Credential Name**: `OpenAI API`
   - **API Key**: 粘贴你的 OpenAI API Key
3. 点击 "Save"

#### 2.3 SerpAPI 凭证

1. 点击 "执行 Google 搜索" 节点
2. 创建新凭证：
   - **Credential Name**: `SerpAPI`
   - **API Key**: 粘贴你的 SerpAPI Key
3. 点击 "Save"

#### 2.4 Google Sheets 凭证

1. 点击 "保存到 Google Sheets" 节点
2. 创建新凭证（使用 OAuth2）：
   - **Credential Name**: `Google Sheets OAuth2`
   - 点击 "Connect my account"
   - 使用 Google 账号授权
3. 点击 "Save"

### 步骤 3：修改配置参数

#### 3.1 更新 Google Sheets ID

在 "保存到 Google Sheets" 节点中：
- 将 `YOUR_SPREADSHEET_ID_HERE` 替换为你的实际 Spreadsheet ID

#### 3.2 更新 Telegram 通知中的链接

在 "发送 Telegram 通知" 节点中：
- 将消息文本中的 `YOUR_SPREADSHEET_ID_HERE` 替换为你的实际 Spreadsheet ID

### 步骤 4：激活工作流

1. 检查所有节点配置是否正确
2. 点击右上角的 "Inactive" 开关，改为 "Active"
3. n8n 将自动设置 Telegram Webhook

## 使用方法

1. 打开 Telegram，找到你创建的机器人
2. 发送一条语音消息，例如："我想了解咖啡店行业的营销关键词"
3. 等待 20-60 秒（取决于搜索次数和 API 响应时间）
4. 机器人会回复分析结果
5. 同时，结果会自动保存到你的 Google Sheet 中

## 工作流详细说明

### 节点 1: Telegram Trigger（Telegram 触发器）

- **功能**：监听所有发送给机器人的消息
- **配置**：
  - `updates`: `["message"]` - 监听所有消息类型

### 节点 2: 检查是否为语音消息（IF 节点）

- **功能**：过滤出语音消息
- **条件**：`$json.message.voice` 不为空

### 节点 3-4: 获取和下载语音文件

- **功能**：
  1. 通过 Telegram API 获取文件路径
  2. 下载语音文件的二进制数据
- **API**: `https://api.telegram.org/bot{token}/getFile`

### 节点 5: OpenAI Whisper 语音转文字

- **功能**：将语音文件转换为文字
- **API**: `https://api.openai.com/v1/audio/transcriptions`
- **模型**: `whisper-1`
- **语言**: `zh` (中文)
- **输出**: `{ "text": "转换后的文字" }`

### 节点 6: AI 生成搜索查询

- **功能**：根据识别的文字生成搜索查询
- **模型**: `gpt-4o`
- **温度**: `0.7` (适度创造性)
- **Prompt**:
  ```
  系统: 你是一名市场分析专家...
  用户: {{ 语音转换的文字 }}
  ```
- **输出**: 3个搜索查询，每行一个

### 节点 7-8: 拆分和循环搜索查询

- **功能**：
  1. 将 AI 返回的3个查询拆分为数组
  2. 使用 Split in Batches 节点逐个处理

### 节点 9: 执行 Google 搜索

- **功能**：通过 SerpAPI 执行搜索
- **参数**：
  - `engine`: `google`
  - `num`: `10` (返回10条结果)
  - `hl`: `zh-cn` (中文界面)

### 节点 10: 聚合搜索结果

- **功能**：将多次搜索的结果合并为一个数据集

### 节点 11: AI 分析并提取关键词

- **功能**：分析搜索结果，提取关键词
- **模型**: `gpt-4o`
- **温度**: `0.3` (更加精确)
- **输出**: 逗号分隔的关键词列表

### 节点 12: 保存到 Google Sheets

- **功能**：将分析结果保存到表格
- **操作**: `appendOrUpdate` (追加或更新)
- **列映射**：
  - 时间: `$now.toISO()`
  - 查询的行业: 语音转换的原始文字
  - 关键词列表: AI 提取的关键词
  - 聊天ID: 用户的 Telegram Chat ID

### 节点 13: 发送 Telegram 通知

- **功能**：回复用户，告知任务完成
- **消息内容**：
  - 任务完成提示
  - 查询的行业
  - 部分关键词预览
  - Google Sheet 链接

## 成本估算

基于中等使用量（每天10次查询）：

| 服务 | 免费额度 | 超出后成本 | 月度估算 |
|------|---------|-----------|---------|
| **OpenAI Whisper** | - | $0.006/分钟 | ~$0.60 (假设30秒/次) |
| **OpenAI GPT-4o** | - | $2.50/1M tokens | ~$2.00 (假设800 tokens/次) |
| **SerpAPI** | 100次/月 | $50/5000次 | $0 (在免费额度内) |
| **Google Sheets API** | 读写免费 | - | $0 |
| **Telegram Bot** | 完全免费 | - | $0 |
| **总计** | | | **~$2.60/月** |

## 优化建议

### 1. 从简化版本开始

如果是第一次使用，建议先测试简化版：
- 跳过 Google 搜索步骤
- 直接让 AI 根据行业知识生成关键词
- 验证 Telegram 和 Google Sheets 集成正常工作

### 2. 错误处理

添加错误处理节点：
- 在关键步骤后添加 "Error Trigger" 节点
- 配置错误通知（发送到 Telegram 或 Email）

### 3. 速率限制

添加节点来处理 API 速率限制：
- 在 HTTP Request 节点中设置重试逻辑
- 添加延迟节点（Wait 节点）

### 4. 数据验证

添加数据验证：
- 检查语音文件大小（Whisper 限制为 25MB）
- 验证 AI 返回的关键词格式

### 5. 多语言支持

修改 Whisper 节点的 `language` 参数：
- `zh`: 中文
- `en`: 英文
- `auto`: 自动检测（但可能增加成本）

## 故障排除

### 问题 1: Telegram Webhook 未激活

**解决方案**：
1. 确保工作流已激活
2. 检查 n8n 的 Webhook URL 是否可公开访问
3. 手动设置 Webhook：
   ```
   https://api.telegram.org/bot{YOUR_TOKEN}/setWebhook?url={N8N_WEBHOOK_URL}
   ```

### 问题 2: Whisper 转换失败

**可能原因**：
- 语音文件格式不支持
- 文件过大（>25MB）

**解决方案**：
- 添加文件格式转换节点
- 检查文件大小并提示用户

### 问题 3: Google Sheets 写入失败

**可能原因**：
- OAuth2 令牌过期
- Spreadsheet ID 错误
- 没有写入权限

**解决方案**：
- 重新授权 Google 凭证
- 检查 Spreadsheet ID
- 确保 Google 账号有编辑权限

### 问题 4: SerpAPI 配额用完

**解决方案**：
1. 升级 SerpAPI 计划
2. 使用 Google Custom Search API
3. 跳过搜索，直接让 AI 生成关键词

## 进阶功能

### 1. 添加缓存机制

使用 n8n 的 Redis 集成缓存搜索结果，避免重复查询相同行业。

### 2. 多个 Google Sheet

根据不同行业，自动选择不同的 Sheet 进行保存。

### 3. 定期报告

添加 Schedule Trigger，定期汇总分析结果并发送报告。

### 4. 图表生成

使用 Google Charts API 或 Chart.js 生成关键词趋势图。

## 许可证

本工作流程为示例代码，可自由使用和修改。

## 支持

如有问题，请：
1. 查看 [n8n 官方文档](https://docs.n8n.io/)
2. 访问 [n8n 社区论坛](https://community.n8n.io/)
3. 查看各 API 服务的官方文档

---

**创建日期**: 2025-11-04
**版本**: 1.0
**兼容 n8n 版本**: 1.0+
