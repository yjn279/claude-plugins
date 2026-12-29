# CLAUDE.md

## 概要

これはアプリケーションではなく、マーケットプレイス `yjn279` として2つの Claude Code プラグインを配布するリポジトリである。

| プラグイン | 場所 | 中身 |
| :-- | :-- | :-- |
| `trinity` | ルート | マークダウンのプロンプト定義だけであり、依存関係も設定も持たない（`settings.json` はスキーマ宣言のみのまま変更しない） |
| `yjn279` | `plugins/yjn279/` | フックと Skill |

`trinity` は、導入するだけで設定なしに使えることと、最初の設計確認と最後の受け入れ確認（`--auto` では省く）を除いて人手なしで長時間走り切ることを、何より大切にする。

変更の前に必ず `/yjn279:product-management` スキルを適用する。KPI は仕様の少なさ・条件分岐の少なさ・コードの少なさ・定数の少なさであり、最善の実装は実装しないことである。

## 構成

内容はそれぞれのファイルを単一の正とし、ここには重複して書かない。

```text
.
├── .claude-plugin/      # マーケットプレイスの一覧と trinity の定義
├── README.md            # trinity の設計と確定仕様
├── commands/
│   ├── run.md           # Orchestrator の手順（設計確認・計画・実行・PR・受け入れ・後片付け）
│   ├── plan.md          # 計画だけを立てて確認し、進むなら run.md の実行以降へ続ける
│   ├── review.md        # 既存の PR・ブランチを評価する（--fix で合格するまで修正と再評価を繰り返し、--auto で合格したらマージまで行う）
│   └── fix.md           # 既存の PR・ブランチを最新の評価から、合格するまで修正と再評価を繰り返す（--auto で合格したらマージまで行う）
├── agents/              # サブエージェントのふるまいとモデル
│   ├── generator.md     # 計画のタスクを実装してコミットする
│   └── evaluator.md     # 1つの評価観点で成果を判定する
└── plugins/yjn279/      # プラグイン yjn279（README.md が説明の正）
```

`trinity` は、`plugins/yjn279/skills/` の `git-flow` と `product-management` を直接読む。

## 規約

- 見出しは日本語のシンプルな名詞とし、本文も日本語・一般的な用語で書く。造語を用いない。`plugins/yjn279/skills/` の中は、各 Skill の書き方に従う。
- 変更したら `claude plugin validate` を、`trinity` はルート、`yjn279` は `plugins/yjn279` に通す。挙動は `--plugin-dir` で対象のプラグインを入れた別プロジェクトで確認し、`trinity` は `/trinity:run` を小さく回す。
- コミット・PR タイトルは Conventional Commits 接頭辞付きの日本語命令形で書く（例: `feat: release-please でリリースを自動化する`）。release-please が接頭辞から `trinity` の版の増分（`fix:` は patch、`feat:` は minor、`feat!:` は major）を算出し、リリース PR のマージでバージョン反映・タグ・GitHub Release まで自動で行う。`plugin.json` の `version` は手で編集しない。
- `yjn279` の `plugin.json` には `version` を書かない。最新のコミットが版になり、マージした変更がそのまま届く。
- `trinity` は同梱した Skill を読むため、`plugins/yjn279/` だけの `feat:` と `fix:` でも `trinity` の版が上がり、導入済みの人に届く。
- このリポジトリに限り、`.trinity/` 配下の実行時に生成されたファイルはデバッグのため削除しない。
