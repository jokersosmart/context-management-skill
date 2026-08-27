# Prompt Templates

Use these templates as starting points. Adapt the language, length, and fields to the platform and task. Do not paste every template into every conversation.

## 1. Task boundary

```text
【固定規則】
這一輪唯一目標：{{goal}}

輸出格式：{{format}}
對象：{{audience}}

必須遵守：
- {{constraint_1}}
- {{constraint_2}}

這一輪不要做：
- {{non_goal_1}}
- {{non_goal_2}}
```

## 2. Batch ingestion

```text
我會分批提供共 {{total}} 批資料。目前是第 {{current}} 批。
在我說「開始分析」以前，請只回覆「已收到第 {{current}}/{{total}} 批」，不要摘要、分析、評論或提出建議。
請保留每批的編號、章節、頁碼、時間戳或檔名。
```

## 3. Chunk analysis

```text
你只負責分析：{{scope}}

請輸出：
主要發現：最多 {{n}} 項
關鍵證據：每項附原文短引或來源位置
與任務的關聯：
不確定或矛盾：
下一步：

限制：最多 {{max_words}} 字；不要貼回全文；不要重複背景；不要處理指定範圍外的內容；沒有證據請標示「未確認」。
```

## 4. Rolling state update

```text
請更新目前工作狀態，只保留後續工作需要的資訊，不要重新敘述整段對話。

目前目標：
已定案：
已完成：
尚未完成：
待確認：
主要證據或來源：
風險：
下一步：

限制：最多 {{max_words}} 字；刪除重複內容、已作廢方向、原始工具輸出與不影響下一步的例子。
```

## 5. Context health check

```text
檢查目前工作脈絡是否存在：
- 重複資訊
- 新舊版本衝突
- 已作廢方向
- 未標示的假設
- 缺乏來源的結論
- 與目前目標無關的內容
- 可能導致下一步錯誤的缺口

只列出需要確認或清理的項目，不要重寫整段對話。每項請標示嚴重度：高、中、低。
```

## 6. Handoff to a new conversation

```text
以下是上一個工作階段的交接摘要，請以它作為目前基準。

請先確認：
1. 最終目標
2. 已完成部分
3. 尚未完成部分
4. 下一步

如果摘要有矛盾、缺漏或無法確定的地方，先列出問題，不要猜測，也不要重做已完成的工作。
除非我明確修改，否則請遵守摘要中的限制與已定案內容。

【交接摘要】
{{handoff}}
```

## 7. Sub-agent delegation

```text
你是 {{role}} sub-agent，只處理 {{scope}}。

任務問題：{{question}}
輸入來源：{{source_range}}

請使用以下格式：
任務範圍：
主要發現：
關鍵證據與來源位置：
可能矛盾：
未確認事項：
給協調 agent 的下一步：

最多 {{max_words}} 字。不要回傳完整原文、詳細推理、工具紀錄、重複背景或範圍外研究。資料不足時請標示「資料不足」。
```

## 8. Version control in conversation

```text
【已定案】從現在開始，以以下版本為唯一有效版本：{{canonical_version}}
前面的 {{obsolete_version}} 視為【作廢】，除非我明確要求比較，否則不要再引用。
若後續訊息與此版本衝突，請先指出衝突，不要自行選擇。
```

## 9. End-of-session closeout

```text
請做本次工作收尾，不要提出新的延伸建議。
請在 {{max_words}} 字內整理：完成事項、最新決策、未解問題、重要來源、明天或下次的第一步。
只保留能讓下一次工作立即接續的資訊。
```
