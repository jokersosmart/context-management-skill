# Context Management Skill

一個可下載、可移植的 AI context 衛生與 context-window 管理 Skill，協助 AI 在長對話、長文件、研究、程式專案與多代理協作中，維持清楚、精簡、可追溯且可接續的工作脈絡。

## 這個 Skill 解決什麼問題？

長對話不一定要立刻結束，但當草稿、錯誤嘗試、重複回答、工具輸出與不同版本的需求混在一起時，AI 比較容易忽略限制、混淆版本或重複提問。本 Skill 提供一套可在日常對話中使用的 context 管理流程，包括：

- 固定規則、目前狀態、暫存草稿、待確認與作廢內容的分層。
- 長文件、逐字稿、資料集與程式碼的索引、分段、摘要與階層式合併。
- 滾動摘要、里程碑狀態、交接文件與外部記憶。
- 分支對話、按需載入、證據索引與 context 健檢。
- Sub-agent 的範圍控制、固定輸出格式與摘要閘門。
- 可直接複製的長文處理、交接、壓縮與版本控制提示語。

## 目錄結構

```text
skills/context-management/
├── SKILL.md
├── references/
│   ├── output_schemas.md
│   └── prompt_templates.md
└── templates/
    ├── handoff.md
    └── project_state.md
```

## 安裝方式

### 支援 Skill 套件的 AI 平台

下載或複製 `skills/context-management/` 整個目錄，放入該平台的 Skills 目錄。平台若支援 `SKILL.md` frontmatter，通常會自動依照 description 在 context 管理、長文處理、交接摘要、compaction 或 sub-agent 任務時載入本 Skill。

### 不支援原生 Skills 的平台

將 `skills/context-management/SKILL.md` 的內容加入系統提示、專案指令或自訂 AI 規則中。需要長文處理時，再按需要提供：

- `references/prompt_templates.md`：可複製提示語。
- `references/output_schemas.md`：分段摘要、合併分析與證據索引格式。
- `templates/handoff.md`：跨對話交接文件。
- `templates/project_state.md`：里程碑狀態文件。

不同平台對 context、memory、外掛與 agent 的支援方式不同，因此本 Skill 提供的是可移植的工作方法與指令，不保證每個平台都能真正刪除已經存在的聊天歷史。

## 快速開始

在長期任務的開頭加入：

```text
平常請使用 context 衛生模式：區分固定規則、目前狀態、暫存草稿、待確認與作廢內容。未確認的想法不要當成正式需求；每完成一個階段，請更新目前狀態，只保留後續工作需要的資訊。回答先給精簡版，不要重複背景或輸出無關的延伸內容。
```

當內容開始變長時加入：

```text
請暫停目前任務，建立一份交接摘要，保留目前目標、已定案規則、已完成事項、尚未完成事項、待確認問題、重要來源、風險與下一步。刪除重複內容、已作廢方向與原始工具輸出，限制在 500 字內，讓我可以貼到新對話繼續。
```

## 設計原則

本 Skill 採用以下原則：

1. 讓 AI 在每一個階段只看完成當前任務所需要的資訊。
2. 把原始對話與目前有效狀態分離。
3. 重要結論保留來源位置與不確定性。
4. Sub-agent 只回傳結構化、有限長度的結果，不回傳整段過程。
5. 需要真正清空歷史時，使用平台提供的新對話、context compaction 或 context editing；不要把「請忽略前文」誤當成刪除。

## 參考資料

- [Anthropic — Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Pinecone — Chunking Strategies for LLM Applications](https://www.pinecone.io/learn/chunking-strategies/)

## License

本 repository 以 MIT License 公開，詳見 [LICENSE](LICENSE)。

Maintained by Joker.
