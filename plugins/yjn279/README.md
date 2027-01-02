# yjn279

どの会話でも働くフックで作業の進め方と応答の質を保ち、日常の作業の Skill をあわせて配布する Claude Code プラグインである。

## 導入

シェルで次を実行する。

```shell
claude plugin install yjn279 --marketplace yjn279/claude-plugins
```

## 前提

フックは `node`（`20.11` 以降）で動き、PATH にあるログイン済みの `claude` を呼び出す。導入すると、次のとおり利用枠を消費する。

- フックは、ユーザーの依頼のたびに `1` 回、応答のたびに最大 `3` 回 Haiku を呼ぶ。
- Skill `manage` は、サブエージェントの報告のたびに Fable を呼ぶ。

一部の機能には、次のものも要る。

| 対象 | 必要なもの |
| :-- | :-- |
| フック `auto-resume` | macOS と `python3`（動作確認のスクリプト）。ほかの OS では再開しない |
| Skill のスクリプト | `python3` |
| `git-flow` | ログイン済みの `gh` |
| `imagegen` | ログイン済みの Codex CLI |
| `ai-usage-report` | 手元の利用ログ、Claude のアプリが提供する利用枠の取得ツール |
| `ios-app-ship` | Trinity、macOS と Xcode、ログイン済みの EAS CLI、App Store Connect の API キー |
| `app-ops-org`・`app-growth-loop` | Trinity、macOS（定時の実行に launchd を使う）、ログイン済みの `gh` |
| `shopping` | Ego Lite（商品ページを開く）、macOS の `sips`（画像の縮小）、Artifact ツール（公開） |
| `slide-editing` | macOS の `qlmanage`（見た目の確認）。Google ドライブ上の資料には、Google Drive for desktop と Google Drive のコネクタ |
| `spec-tree` | Ego Lite（書き出した HTML を確かめる） |
| `markdown` | [Humanizer Skill](https://github.com/blader/humanizer)（文章を自然な表現に整える） |

## Skill

呼び出しは `/yjn279:<Skill 名>` の形になる。

| Skill | 役割 |
| :-- | :-- |
| `ai-usage-report` | Claude・Codex の使用量を 1 枚の HTML レポートに集計する |
| `app-growth-loop` | 運営する AI の組織で、キャンペーンの作成から承認・投稿・成果の判定・改善までを回す |
| `app-ops-org` | 公開済みのアプリを運営する AI の組織を立ち上げる |
| `communication` | 自分の名前で送る日本語のメッセージ全般を、書き方の決まりに沿って下書き・推敲する |
| `estimate` | 作業をポイントで見積もり、実時間の記録から現実の時間へ換算する |
| `git-flow` | ブランチ・worktree・Pull Request を運用する |
| `imagegen` | 画像を生成・編集する |
| `ios-app-ship` | Expo 製の iOS アプリを、構想から App Store での公開まで進める |
| `manage` | メインエージェントを管理役に徹させ、実務をサブエージェントへ任せる |
| `markdown` | Markdown とそれに準じた記法で書く |
| `offload` | 直近の会話記録から、人・上位モデル・モデルが担う作業を、エージェント・安いモデル・スクリプトへ移す提案を作る |
| `product-management` | 価値提供の指標と、作らずに済ませる判断を示す |
| `shopping` | 買うものを調べ、商品カードを並べた 1 枚のページにして公開する |
| `slide-editing` | 既存のスライド資料を、原本に触れずに複製で編集する |
| `spec-tree` | リポジトリの要求から実装までを、文で書いた 1 枚のツリーに書き出す |

## フック

呼び出しの設定は `hooks/hooks.json` にあり、実行ファイルはフックごとのフォルダに置く。

| フック | 働くとき | 役割 |
| :-- | :-- | :-- |
| `delegate-work` | ユーザーの依頼を受けたとき | 作業が要る依頼かを Haiku が判断し、要るときは実行を Sonnet のサブエージェントへ任せるよう促す。完了通知やサブエージェントの報告には働かない |
| `language-drift` | 応答を終えるとき | 応答の言語のずれを見つけて言い直させる |
| `report-gaps` | 応答を終えるとき | 報告に欠けた前提・結論を見つけて言い直させる |
| `keep-working` | 応答を終えるとき | 承認待ち・相談・早合点で止まった応答を見つけて作業へ戻す |
| [`auto-resume`](auto-resume/README.md) | 使用量の上限で止まったとき | 解除の時刻に、止まった会話を自動で再開する |

## 記録

次のファイルを `~/.claude/` に書く。

| 場所 | 書くもの |
| :-- | :-- |
| `~/.claude/resume-logs/` | `auto-resume` の判定と再開の記録 |
| `~/.claude/auto-resume/` | `auto-resume` の会話ごとの再開の状態 |
| `~/.claude/estimates.jsonl` | `estimate` の見積もりと実時間の記録 |
| `~/.claude/usage-data/ai-usage/` | `ai-usage-report` のレポートと集計値 |

## Skill の追加

`skills/<Skill 名>/SKILL.md` を置くと、プラグインに含まれる。Skill が自身のファイルを指すときは、`${CLAUDE_SKILL_DIR}` か、Skill のフォルダからの相対パスで書く。

## 変更の確認

リポジトリのルートで次を実行すると、手元の内容を読み込んだ Claude Code が起動する。

```shell
claude --plugin-dir plugins/yjn279
```
