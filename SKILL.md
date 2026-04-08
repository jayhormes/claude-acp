---
name: claude-acp
description: 在 OpenClaw 中以 Claude ACP 啟動獨立 Claude session 進行深度思考、專家分析、技術架構審查、方案比較與風險判斷。適用於需要較強推理能力的情境。常見觸發語句包含「請深度思考」「需要專家分析」「請幫我分析」或明確要求用 Claude ACP / ACP runtime 處理。
---

# Claude ACP

## What

把 Claude ACP 視為一次性的獨立 Claude 執行通道。

- 用 `sessions_spawn({ runtime: "acp" })` 啟動一個獨立 Claude session。
- 這不是一般本地 agent，也不是聊天室內持續對話的機器人，而是一次提交任務、一次拿回結果的執行方式。
- 在需要深度思考、專家分析、技術架構審查、方案比較、風險判斷時用它。
- 把每次呼叫都視為 one-shot 任務。上一輪內容不會自動延續。

## How

### 0. 前置需求：啟用 acpx plugin

使用 Claude ACP 前，需要在 OpenClaw 設定中啟用 `acpx` plugin。

**啟用方式：**

在 `openclaw.json` 的 `plugins.entries` 中加入：

```json
"acpx": {
  "enabled": true
}
```

如果 `plugins.allow` 中沒有 `acpx`，也要一併加入：

```json
"allow": ["acpx", ...其他]
```

設定完成後，請重啟 Gateway 讓設定生效。

**驗證方式：**
執行一次 Claude ACP smoke test，確認收到回覆（任意內容）即表示成功。

> 延伸說明：如果無法自行修改設定（如使用受管環境），請聯繫 OpenClaw 管理員協助啟用。

### 1. 固定使用這組核心參數

```javascript
sessions_spawn({
  agentId: "claude",
  runtime: "acp",
  mode: "run",
  cwd: "你的 OpenClaw workspace 路徑或目標專案根目錄",
  task: "請在這裡放入完整背景、任務、限制與輸出要求"
})
```

這幾個核心值不要改。

- `agentId: "claude"` 代表使用 Claude agent。
- `runtime: "acp"` 代表透過 ACP runtime 啟動，而不是本地直接執行。
- `mode: "run"` 代表單次執行，送出任務後等待結果，不建立長駐互動 session。

如果讀者不熟 OpenClaw：

- `sessions_spawn(...)` 是用來建立新 agent 執行工作的工具呼叫。
- `runtime: "acp"` 表示這次工作交給 ACP 連線的 Claude 執行。
- `task` 是要交給 Claude 的完整任務說明。

### 2. 把背景與任務一次寫進 task

`task` 要一次交代完整上下文，至少包含：

- 這次要回答的具體問題。
- 需要遵守的限制。
- 希望採用的分析視角，例如資深工程師、架構審查者、風險評估者。
- 期望輸出格式。

可直接用這個模板：

```text
你是一位負責技術判斷與方案審查的資深顧問。
請用深度分析的方式回答下面問題。

任務：
{{在這裡寫清楚問題}}

限制：
- 不要脫離現有技術棧
- 先指出風險，再給建議
- 必要時明確說不知道

輸出：
1. 結論
2. 理由
3. 建議方案
4. 風險
```

不要假設 Claude ACP 會自動記得前情。每次都重送必要背景。

### 3. 用 cwd 控制可讀範圍

`cwd` 不是裝飾，它會影響 Claude ACP 能讀到哪些檔案。

- 把 `cwd` 指到需要分析的專案根目錄。
- 想讓它讀某個 repo，就把 `cwd` 放在該 repo 根目錄。
- 若只是一般討論，可用你的 OpenClaw workspace 路徑，例如 `~/.openclaw/workspace` 或實際專案路徑。
- 不確定時，先用最小必要範圍，避免把無關檔案暴露進去。

已驗證：Claude ACP 可讀取 `cwd` 範圍內可存取的檔案。

### 4. 依 one-shot 流程處理回傳

每次呼叫都走這個流程：

1. 準備完整 `task`。
2. 呼叫 `sessions_spawn`。
3. 等待該次結果回來。
4. 直接擷取結論或整理成回覆。
5. 若要追問，重新啟動一次，並把上一輪必要摘要重新放進 `task`。

## Gotchas

### ❌ 不要在需要長駐互動的 thread 情境依賴 `mode="session" + thread=true`

在聊天 thread 內，這種組合目前不適合拿來綁定可持續互動的 Claude ACP session，實務上可能無法正常附著或延續。

結論：如果你是在 thread 中使用 Claude ACP，優先用 `mode: "run"` 做單次任務。

### ❌ 不要先把問題歸咎於 ACP 啟動設定

已知可工作的基本路徑是：

- `agentId: "claude"`
- `runtime: "acp"`
- `mode: "run"`

先用這組最小可行配置確認行為，再考慮其他設定。

### ⚠️ `mode="run"` 是 non-interactive

已驗證：`mode: "run"` 適合讀取、分析、審查與產出建議，但遇到需要互動確認的寫入操作時，可能卡在確認步驟。

所以：

- 優先用在分析、審查、方案討論、讀碼。
- 若任務涉及實際寫檔、修改 repo、執行需要互動確認的動作，先預期需要額外處理。
- 把 Claude ACP 當成高品質思考與審查器，不要先假設它是穩定可寫入的自動修改器。

### ⚠️ 每次都是 one-shot，沒有記憶延續

不要假設下一次啟動知道上一次說了什麼。

需要延續時：

- 自己整理上一輪摘要。
- 把摘要連同新問題一起放回 `task`。
- 只放必要資訊，避免背景過長。

## 已驗證事實

- ACP smoke test ✅ 可正常執行
- 模型來源確認 ✅ 可連到 Claude 能力
- Repo 讀取測試 ✅ 可讀取 `cwd` 範圍內檔案
- 寫入權限 ⚠️ `mode="run"` 偏向 non-interactive，寫入需額外注意
- Session + thread ⚠️ thread 內不適合依賴長駐 session 綁定
- Persona / role prompt 測試 ✅ 可透過 `task` 正確載入指定角色與視角

## 最短操作準則

1. 只有在需要 Claude 深度思考或專家分析時才用這個 skill。
2. 預設使用 `agentId: "claude"`, `runtime: "acp"`, `mode: "run"`。
3. 永遠把完整背景、問題、限制寫進 `task`。
4. 永遠把每次呼叫當成 one-shot。
5. 涉及寫入時，先預期需要額外互動處理。
