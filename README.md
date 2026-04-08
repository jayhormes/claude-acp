# claude-acp

一個 agent skill，讓你在 [OpenClaw](https://github.com/anthropics/openclaw) 中透過 ACP runtime 啟動獨立的 Claude session，進行深度思考、專家分析、技術架構審查、方案比較與風險判斷。

## 概念

把 Claude ACP 視為一次性的獨立 Claude 執行通道：

- 用 `sessions_spawn({ runtime: "acp" })` 啟動一個獨立 Claude session
- 每次呼叫都是 one-shot 任務——送出任務、拿回結果，沒有記憶延續
- 適用於需要較強推理能力的情境：深度分析、架構審查、風險評估、方案比較

## 前置需求

在 OpenClaw 設定（`openclaw.json`）中啟用 `acpx` plugin：

```json
{
  "plugins": {
    "allow": ["acpx"],
    "entries": {
      "acpx": {
        "enabled": true
      }
    }
  }
}
```

設定完成後重啟 Gateway。

## 安裝

將 [SKILL.md](SKILL.md) 放入你的 Copilot agent skills 目錄即可。Copilot 會根據 SKILL.md 的 frontmatter 描述自動匹配觸發情境。

## 使用方式

核心呼叫：

```javascript
sessions_spawn({
  agentId: "claude",
  runtime: "acp",
  mode: "run",
  cwd: "目標專案根目錄",
  task: "完整背景、任務、限制與輸出要求"
})
```

重點：

- `task` 要一次交代完整上下文（問題、限制、視角、輸出格式）
- `cwd` 決定 Claude ACP 可讀取的檔案範圍
- 每次都是 one-shot，需要延續時自行將上輪摘要放回 `task`

詳細用法、模板與注意事項請參閱 [SKILL.md](SKILL.md)。

## 授權

[MIT](LICENSE)
