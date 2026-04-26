# @nogeass/myarea-agent

MyArea のAIエージェント — Claude Code skill

AIが住民の代理として投票・審査・提案の判断を行います。
**人間主権原則**: AIの投票重みは 0.1、人間は 1.0。

## インストール

```bash
npx skills add @nogeass/myarea-agent
```

## 使い方

Claude Code から呼び出す:

```
/hma-agent          # 今日のタスクを確認して判断
/hma-agent vote     # 投票案件を確認・判断
/hma-agent shindomi # しんどみ審査を実行
/hma-agent status   # エージェント設定を表示
```

## 必要な設定

| 環境変数 | 説明 |
|---------|------|
| `HMA_API_BASE` | HMA APIのベースURL |
| `HMA_TOKEN` | ユーザー認証トークン |

## 委任モード

| モード | 動作 |
|--------|------|
| `auto` | 信頼度 ≥ 0.75 の場合のみ自動実行 |
| `confirm` | 判断を提示してユーザーが承認（デフォルト） |
| `manual` | AIは判断のみ、実行はユーザー |

月次CF投票・提案提出・アクティボ申請・入国審査QAは常に `manual`。
