*[English version](ai_customer_support_workflow.en.md)*

# 新世代 AI 客服流程系統設計

> 這份客服流程設計主要是建立在雙方以電話或 meeting 的形式來討論專業應用 SaaS 中遇到的複雜情境，或 experienced customer 所舉發的 bug。即便不是以通話方式處理，所想要表達的「讓客服更有效率」的工作邏輯，也同樣適用於語音或文字回覆的場景。

## 1. 設計目標

| 痛點 | 對應解法 |
|---|---|
| 通話結束後還要花時間補寫 summary / escalation，效率低 | 通話中即時生成逐字稿、摘要與工單，結束即完成 |
| 人為惰性導致 summary 過於簡略，工程端要再回頭跟客戶確認細節 | AI 即時整理結構化內容，細節不靠記憶 |
| Tier 1 不清楚這個客戶過去的 ticket / bug 處理進度，通話中無法即時回應 | 通話中即時比對歷史 ticket + JIRA 狀態，side panel 提示 |
| 下一次 meeting 方向不明確，客戶與我方對「下一步」認知不同步 | AI 自動產出 follow-up 項目與建議時間窗，並推送預約工具 |
| Ticket 何時該關、何時還沒解決，缺乏追蹤機制 | 以「主 ticket + 子 ticket（follow-up item）」結構管理，子項全清才關主單 |
| 補償客戶的彈性不足，需要層層簽核才能安撫客戶 | 給予 Tier 1 一定額度內的「自助核發 demo / 訂閱期」權限 |

---

## 2. 系統架構總覽

```
┌─────────────────────────────────────────────────────────────────┐
│                         通話 / 會議發生中                          │
│                                                                   │
│  客戶語音 ──▶ [Real-time STT] ──▶ [贅字清除/口語正規化]           │
│                                       │                          │
│                                       ▼                          │
│                          [Real-time 摘要 Agent]                  │
│                                       │                          │
│                    ┌──────────────────┴───────────────────┐      │
│                    ▼                                      ▼      │
│        [歷史比對 Agent]                          [話術提示 Agent]  │
│        - 過去 meeting 記錄                        - 下一句該問什麼  │
│        - CRM 客戶資料                             - 該避免說的話   │
│        - JIRA bug/工單狀態                         - 風險警示      │
│                    │                                      │      │
│                    └──────────────┬───────────────────────┘      │
│                                   ▼                              │
│                     [Support Agent 側邊面板 UI]                  │
│                     （即時顯示提示、歷史脈絡、建議話術）            │
└─────────────────────────────────────────────────────────────────┘
                                   │
                          通話結束 / 掛斷
                                   ▼
┌─────────────────────────────────────────────────────────────────┐
│                       通話後自動產出（即時）                       │
│                                                                   │
│  [Ticket 生成 Agent] ──▶ 主 Ticket + Escalation（如需要）          │
│  [Follow-up 拆解 Agent] ──▶ 子 Ticket（待辦事項清單）              │
│  [下一步建議 Agent] ──▶ 建議 follow-up 時間窗 + 形式（會議/email）  │
│  [CRM 同步 Agent] ──▶ 寫入客戶時間軸、待辦狀態                     │
└─────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌─────────────────────────────────────────────────────────────────┐
│                          客戶側互動                                │
│                                                                   │
│  - 自動發送 Calendly 式預約連結（依建議時間窗）                     │
│  - 或：若判定無需會議，直接發送 email 回覆（含摘要與下一步）         │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. 流程階段拆解

### Phase 0：通話前準備（Pre-call Brief）
- 系統偵測到即將與某客戶通話/開會（從日曆或來電號碼辨識客戶身份）。
- **Pre-call Agent** 自動拉取：
  - 該客戶所有未結 ticket 與子項狀態
  - 上次 meeting 摘要與承諾事項（commitments）
  - JIRA 對應 bug 的最新工程進度
- 產出一份「30 秒讀完」的通話前簡報，推送給 support 人員。

### Phase 1：通話中（Real-time Processing）
1. **STT 即時轉錄**：語音轉文字，雙方分軌（speaker diarization）。
2. **贅字清除 / 正規化**：去除「呃」「那個」「就是說」等填充詞，但保留語意與情緒線索（如客戶語氣轉強硬）。
3. **Rolling Summary**：每隔一段對話（如 30–60 秒或一個話題段落）滾動更新摘要，而非等通話結束才總結。
4. **歷史比對 Agent**（背景持續執行）：
   - 將目前對話內容與過去 meeting 記錄、CRM 備註做語意比對
   - 偵測「客戶提到的內容是否與過去承諾矛盾或重複」
   - 偵測「客戶提到的 bug/問題」是否已有對應 JIRA ticket，並拉取最新狀態
5. **話術提示 Agent**（呈現在 support 螢幕側邊欄）：
   - 提示應該追問的關鍵問題（例如：客戶提到效能問題但未說明使用情境 → 提示「請問是哪個功能、什麼時間發生？」）
   - 提示工程進度可直接回覆的內容（例如：「該 bug 已於 v2.3 修復，建議客戶更新版本」）
   - 風險提示（例如：「此客戶上次已表達不滿，避免重複道歉話術，建議直接給解決方案」）
   - 合規/話術紅線提示（不可承諾的事項）

### Phase 2：通話結束即時產出（Auto-wrap-up）
通話結束瞬間（或客戶掛斷後數秒內）自動完成：
1. **逐字稿 + 結構化摘要**：背景/動機/客戶情緒/已解決事項/未解決事項
2. **主 Ticket 生成或更新**：若是既有問題的延續，更新原 ticket；若是新問題，建立新 ticket 並自動帶入逐字稿關鍵段落、嚴重度建議
3. **Escalation 判斷**：AI 依規則（情緒強度、SLA 違反、重複次數、客戶等級）判斷是否需要 escalation，並自動填寫 escalation 表單草稿（人員可一鍵確認送出，而非從零打字）
4. **子 Ticket（Follow-up Items）拆解**：將通話中產生的所有「待辦/承諾」拆成獨立子項，每項標註：
   - 負責方（我方 / 客戶 / 工程端）
   - 預計完成時間
   - 對應的主 ticket
5. **下一步建議 Agent**：
   - 根據未解決子項的緊急度與類型，建議下一次 follow-up 的時間窗（如「3 個工作日內」「需等待工程修復後」）
   - 判斷下一步形式：需要會議 → 觸發預約小工具；只需簡單回覆 → 直接生成 email 草稿

### Phase 3：客戶側收尾
- **需要會議**：系統依建議時間窗，自動發送類 Calendly 預約連結，客戶自行選時段，成功預約後寫回 CRM 與主 ticket。
- **不需要會議**：AI 生成 email 草稿（含摘要、已解決事項、下一步說明），support 人員審核後一鍵發送。
- 補償機制：若判定需要安撫客戶（情緒分析 + 問題嚴重度），AI 在側邊欄提示「可發送 X 天 demo / 訂閱延長」，support 人員在自己的權限額度內一鍵核發，系統自動記錄核發原因與額度使用情況（供之後稽核與額度調整參考）。

### Phase 4：追蹤與關單
- 主 Ticket 的狀態 = 所有子 Ticket（follow-up items）狀態的彈性聚合：
  - 全部子項完成 → 主 ticket 才可關閉
  - 任一子項逾期未完成 → 自動提醒負責人，並在下次與該客戶互動前重新浮現在 pre-call brief
- CRM 客戶時間軸上以「卡片」形式呈現每個 follow-up item 及其狀態（待處理／進行中／已完成），讓 account owner 一眼看出對這個客戶還欠什麼。

---

## 4. AI Agent 角色分工

| Agent 名稱 | 職責 | 主要輸入 | 主要輸出 |
|---|---|---|---|
| Pre-call Brief Agent | 通話前彙整客戶背景 | CRM、過去 ticket、JIRA | 簡報卡片 |
| STT / Normalization Agent | 即時轉錄、去贅字 | 語音串流 | 結構化逐字稿 |
| Rolling Summary Agent | 滾動式摘要 | 逐字稿 | 分段摘要 |
| Context-Matching Agent | 比對歷史內容、偵測矛盾/重複 | 逐字稿、過去記錄 | 比對結果、警示 |
| JIRA Bridge Agent | 查詢/同步工程端進度 | 客戶提及的 bug/功能關鍵字 | JIRA ticket 狀態 |
| Prompting Agent（話術提示） | 即時建議該問的問題、該說的話 | 逐字稿、比對結果、JIRA 狀態 | 側邊欄提示卡 |
| Risk & Compliance Agent | 偵測情緒風險、合規紅線 | 逐字稿、情緒分析 | 警示、補償建議 |
| Ticket Drafting Agent | 通話後生成主 ticket / escalation 草稿 | 完整逐字稿與摘要 | Ticket / Escalation 表單 |
| Follow-up Decomposition Agent | 拆解承諾事項為子 ticket | 摘要 | 子 ticket 清單 |
| Next-Step Recommendation Agent | 建議下一步形式與時間窗 | 子 ticket 緊急度 | 會議邀請 / email 草稿 |
| CRM Sync Agent | 寫回所有資訊到 CRM 時間軸 | 上述所有輸出 | CRM 更新 |

---

## 5. 資料模型（簡化）

```
Ticket (主工單)
 ├─ id, customer_id, status (open/closed), severity
 ├─ source_call_id (關聯通話/會議紀錄)
 ├─ summary, transcript_ref
 ├─ jira_links: [JIRA-1234, ...]
 ├─ escalation: { needed: bool, reason, status }
 └─ follow_up_items: [FollowUpItem]

FollowUpItem (子工單)
 ├─ id, parent_ticket_id
 ├─ description（待辦內容）
 ├─ owner（我方 / 客戶 / 工程端）
 ├─ due_date（建議完成時間）
 ├─ status（待處理/進行中/完成/逾期）
 └─ resolution_note

CallRecord
 ├─ id, customer_id, participants, datetime
 ├─ transcript（含 speaker diarization）
 ├─ rolling_summaries: [{timestamp, summary}]
 ├─ sentiment_trace
 └─ compensation_issued: { type: demo/subscription_extension, duration, issued_by, reason }
```

---

## 6. 權限與補償機制設計

- Support 人員依職級擁有「補償額度」（例如：Tier 1 可自行核發最長 7 天 demo / 訂閱延長，超過則需 Tier 2 簽核）。
- 核發時必須選擇「原因分類」（如：服務延遲、bug 影響使用、誤解溝通造成），供日後分析補償成本與根因關聯。
- 系統按月／季彙總補償使用率，供主管評估是否該調整額度或優先修復某類高補償成本的問題。

---

## 7. 成功指標（KPI）建議

- 通話後人工補寫摘要/escalation 的平均耗時（目標：趨近 0）
- 工程端因 escalation 資訊不全而需回頭詢問客戶細節的比例
- 客戶 follow-up 逾期率（子 ticket 逾期 / 全部子 ticket）
- 同一客戶重複開立相同性質 ticket 的比例（驗證歷史比對是否有效降低重複問題）
- 補償核發後客戶滿意度 / 續約率變化
- Pre-call brief 使用率與通話中提示採用率（驗證 AI 提示是否真的被使用）

---

## 8. 風險與注意事項

- **隱私與合規**：通話逐字稿涉及客戶個資與商業機密，需明確告知錄音/轉錄並取得同意，且存取權限分級管理。
- **AI 提示的可信度**：話術提示若基於錯誤的 JIRA 比對或過時資料，可能誤導 support 對客戶承諾錯誤訊息，需設計「信心分數」與「資料來源時間戳」顯示，讓人員判斷是否採信。
- **過度依賴 AI 摘要**：仍需保留人員一鍵編輯/補充摘要的環節，避免 AI 誤判語意造成記錄失真。
- **JIRA 數據新鮮度**：需確保 JIRA Bridge Agent 拉取的是即時狀態，而非快取的舊資料，否則提示會誤導客戶。
- **補償濫用風險**：需有額度上限與事後稽核機制，避免被濫用或造成客戶間補償不公平觀感。

---

## 9. 分階段落地建議（Roadmap）

| 階段 | 範圍 | 說明 |
|---|---|---|
| Phase 1 | 通話後自動摘要 + 主 ticket 草稿生成 | 先解決「事後補寫」效率問題，風險最低、價值最直接 |
| Phase 2 | 接入 JIRA + 歷史比對，加上通話中話術提示側邊欄 | 需要先有穩定的逐字稿與 ticket 資料才能比對 |
| Phase 3 | Follow-up 子 ticket 拆解 + 下一步建議 + 預約小工具串接 | 建立在 ticket 結構完善之後 |
| Phase 4 | 補償自助核發機制 + 額度稽核儀表板 | 需先有信任基礎與管理規則才開放此權限 |

---

## 10. 小結

整體精神是把「人腦在通話中即時做的事」（記憶過去脈絡、判斷該問什麼、事後寫報告）系統化成可被 AI agent 接手的標準流程，讓 support 人員把精力放在「對話與判斷」而非「記錄與行政」。核心關鍵在於 ticket 結構要設計成「主單 + 子單」，才能讓 follow-up 追蹤與通話前簡報自然串接成一個閉環。
