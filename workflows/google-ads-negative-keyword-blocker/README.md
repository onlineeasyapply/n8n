# Google Ads · 搜索词自动否定关键词工作流

一个可导入 n8n 的工作流模板：自动扫描 Google Ads 搜索词报表，把**低流量、低点击率、低转化率、客服类词、非广告产品词**的搜索词整理成清单，
**人工审核通过后**再自动写入对应 Campaign 的否定关键词（negative keyword）。

> ⚠️ 这不是 n8n 核心功能，是一个业务自动化工作流模板（JSON），需要你导入自己的 n8n 实例后使用。

## 这不是全自动的“一键屏蔽”

按你的要求，写入 Google Ads 之前必须经过人工审核（把 Google Sheet 里的 `Approved` 列填 `Y`）。
如果你之后确认规则可靠、想改成全自动，可以自行去掉「等待审核」这一步（见文末「如何改成全自动」）。

## 工作流结构（两段式，同一个 workflow.json 里）

### 第一段：扫描并生成待审核清单（建议每周一次）
`Weekly Scan Trigger` → `Config` → 构建 GAQL 查询 → 调用 Google Ads API 拉取搜索词报表 →
按规则判定（低流量/低CTR/低转化率/客服词/非产品词黑名单）→ 规则没命中但花费较高的词，
交给 Claude（Anthropic Chat Model + Basic LLM Chain）结合你的业务描述做语义判断 →
合并两路命中结果 → 写入 Google Sheet「Pending Review」worksheet（新增/更新行，用 `RowId` 去重）→
发一封邮件提醒你去审核。

### 第二段：审核通过后自动写入否定关键词（建议每天一次）
`Daily Apply Trigger` → 读取审核表所有行 → 筛选出 `Approved=Y` 且 `Applied!=Y` 的行 → 按 Campaign 分组 →
调用 Google Ads API `campaignCriteria:mutate`，把每个词以建议的匹配类型加为该 **Campaign 级别**的否定关键词 →
把执行结果（成功/失败）写回表格的 `Applied` / `AppliedAt` / `Error` 列 → 发送执行结果确认邮件。
失败的行会保留、下次自动重试。

## 判定规则（默认阈值，均可在 `Config` 节点里调整）

| 类别 | 判定逻辑 | 默认阈值 |
| --- | --- | --- |
| 低流量 | 展示次数（impressions）低于阈值 | `minImpressions` = 10 |
| 低搜索/点击率 | 点击数 ≥ `minClicksForCtrCheck` 且 CTR 低于阈值 | `minClicksForCtrCheck`=5，`minCtr`=1% |
| 低转化率 | 点击数 ≥ `minClicksForConversionCheck` 且转化率低于阈值 | `minClicksForConversionCheck`=15，`minConversionRate`=0.5% |
| 客服类词 | 命中 `customerServiceKeywords` 黑名单关键词（子串匹配） | 内置一份中英文默认词表，可增删 |
| 非广告产品词 | 命中 `nonProductKeywords` 黑名单关键词 | 内置一份默认词表，可增删 |
| 客服词 / 非产品词（AI 复核） | 规则没命中、但该词花费 ≥ `aiReviewMinCostMicros` 时，交给 AI 结合 `businessDescription` 判断 | 默认花费门槛 5 元（按账户货币单位） |

统计周期由 `lookbackDays`（默认 30 天）决定，取的是 T-1 往前 N 天（避免当天数据不完整）。

命中「低流量/低CTR/低转化率」的词，默认建议用 **EXACT（完全匹配）** 否定，只精确拦截这个查询本身，风险较低；
命中「客服词/非产品词」的词，默认建议用 **PHRASE（词组匹配）** 否定，拦截范围更广。可在 `Config` 的
`matchTypePerformance` / `matchTypeSemantic` 里调整。

## 导入前必须配置

1. **导入工作流**：n8n 界面 → Workflows → Import from File → 选择 `workflow.json`。
2. **凭据（Credentials）**，需要分别在对应节点上绑定：
   - `Google Ads OAuth2 API`（n8n 内置凭据类型 `googleAdsOAuth2Api`）：用在两个 HTTP Request 节点上
     （「GAQL: 获取搜索词报表」「写入否定关键词(Google Ads API)」）。需要 OAuth 客户端 + Developer Token。
   - `Google Sheets OAuth2 API`：用在三个 Google Sheets 节点上。
   - `Gmail OAuth2`：用在两个 Gmail 节点上（也可以换成 Slack/飞书等其他通知方式）。
   - `Anthropic API`：用在 `Anthropic Chat Model` 节点上（如果你想换成 OpenAI/其他模型，替换该节点并重新连接
     `ai_languageModel` 连线即可）。
3. **打开 `Config` 节点**，至少要改：
   - `customerId` / `loginCustomerId`：你的 Google Ads 账号 ID（10 位数字，不带横线）。如果不是通过 MCC 管理账号，
     两个填一样即可；如果用 MCC 登录，`loginCustomerId` 填 MCC 的 ID。
   - `spreadsheetId`：用来存待审核清单的 Google Sheet 的 ID（网址中 `/d/` 和 `/edit` 之间那一串）。
   - `businessDescription`：换成你自己的产品/业务描述，这段文字会喂给 AI 用来判断「非产品相关词」。
   - `notifyEmail`：接收提醒邮件的地址。
   - 按需调整 `customerServiceKeywords` / `nonProductKeywords` 词表和各项阈值。
4. **`Config (Apply)` 节点**（第二段流程里）：把 `customerId` / `spreadsheetId` / `notifyEmail` 同步填成和上面一致。
5. **准备 Google Sheet**：新建一个表格，新增一个名为 `Pending Review` 的工作表（sheet/tab 名称要和 `Config` 里的
   `reviewSheetName` 一致），第一行填好表头（列名区分大小写，务必完全一致）：

   ```
   RowId | Date | CampaignId | CampaignName | AdGroupId | AdGroupName | SearchTerm | SuggestedMatchType |
   ReasonCode | ReasonDetail | Impressions | Clicks | CTR | Conversions | Cost | Approved | Applied | AppliedAt | Error
   ```

   审核时，你只需要在 `Approved` 列手动填 `Y`（大写）即可批准；不填或填其他内容都视为未批准。

6. 建议先手动点「手动测试运行」/「手动执行：写入已批准的词」跑一遍，确认表格数据和邮件内容符合预期，再启用定时触发器。

## 已知限制 / 后续可以加强的地方

- **分页**：Google Ads `search` 接口一次最多取 10000 行，本模板未实现翻页（`nextPageToken`）。如果账户搜索词行数
  超过一万行，需要自行加一个分页循环。
- **速率限制**：向 Google Ads 写入否定关键词是按 Campaign 分组、逐个调用的，账户 Campaign 特别多时建议在
  「写入否定关键词」节点前后加个 `Wait` 节点做限速。
- **共享否定关键词列表**：当前实现是写到触发该搜索词的**具体 Campaign**（你在澄清问题里选的方案）。如果之后想改成
  写入一个跨 Campaign 的共享否定关键词列表（Shared Negative Keyword List），需要把 `campaignCriteria:mutate`
  换成 `sharedSets` / `sharedCriteria:mutate`，并把清单和某个 shared set 关联。
- **AI 判断的可靠性**：AI 只处理「规则没命中、但花费较高」的词，返回的是模型对 JSON 的判断，理论上有极小概率解析失败
  （已做了容错，解析失败时该批次直接跳过，不会误伤）。建议前几次运行时人工抽查 AI 标记的行再批准。

## 如何改成全自动（跳过人工审核）

如果后续你验证规则稳定、想跳过审核，可以：
1. 把第一段末尾的「写入/更新审核表」节点后面，直接接一个 Code 节点把 `Approved` 设为 `'Y'`，再接上第二段里
   「按Campaign分组」往后的节点（构建 Mutate 请求体 → 调用 API → 更新执行状态 → 发送邮件），把两段接成一条线；
   或者更简单：改 `Config (Apply)` 的取数逻辑，把「筛选：已批准且未执行」的条件从 `Approved=Y` 改成不判断
   `Approved`，直接对当天新写入的候选词生效。
2. 不建议一开始就这样做，先跑几周人工审核模式，确认阈值和词表没有误伤正常流量的词，再考虑全自动。
