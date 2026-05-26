# OKR 續命器

把零散日常工作變成有意義的 OKR 週報。每週花 10 分鐘，倒垃圾進，出週報。

## 安裝

```bash
# 1. Clone 到 Claude Code skills 目錄
git clone <repo-url> ~/.claude/skills/okr-life-extender/

# 2. 重啟 Claude Code 即可
```

## 使用

| 你想做什麼 | 跟 Claude 說 |
|------------|-------------|
| 第一次設定本季 OKR | 「定義 OKR」 |
| 每週三／四倒工作 | 「寫週報」或「OKR 續命」 |
| 查看進度 | 「OKR 進度」 |

## 檔案結構

```
vault/OKR/
  okr-2026Q2.md        ← 你的季度 OKR
  work-logs/            ← 每週的工作記錄
  reports/              ← 生成的週報（可複製到 Slack/Notion）

~/.claude/skills/okr-life-extender/
  SKILL.md              ← skill 本身
  templates/            ← 模板
  README.md             ← 本文件
```

## 給主管看的週報長什麼樣

> **一句話摘要**：CI/CD 優化大幅提升開發效率，build 時間縮短 51%。
>
> **各目標進度**：表格一目瞭然
>
> **本週亮點**：具體數字 + 結果，不是「持續優化」
>
> **遇到的阻礙**：需要協助的事直接說
>
> **下週重點**：讓主管知道你在軌道上

## 最佳效果

- 每週固定時間（週三晚／週四早）
- KR 要有數字（不要寫「提升品質」，寫「bug 從 50 降到 20」）
- 不怕寫流水帳，越多越準
- 誠實記錄，沒進展也是一種資訊
