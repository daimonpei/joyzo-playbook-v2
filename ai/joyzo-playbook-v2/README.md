# Joyzo AI開発用Playbook

kintoneを活用したSIer向けのAI開発用playbookです。このリポジトリには、kintoneカスタマイズやプラグイン開発における開発ルール、ワークフロー、ベストプラクティスがまとめられています。

## 📚 ドキュメント構成

このプロジェクトのドキュメントは以下の階層構造で整理されています：

```
docs/ai/
├── 00_READ_FIRST.md          # 📖 まず最初に読む：ドキュメントの読み順
├── 10_constitution.md         # ⚖️ 憲法：共通で守るべき絶対ルール
├── 20_direction.md            # 🧭 方向性：開発の価値観と優先事項
├── 30_workflow.md             # 🔄 ワークフロー：依頼からリリースまでの流れ
├── 25_ai_development.md       # 🤖 AI開発ガイドライン：AI開発特有の注意点
├── 40_playbook.md             # 📋 共通プレイブック：実践的なチェックリスト
├── 60_troubleshooting.md      # 🔧 トラブルシューティング：よくある問題と解決方法
├── 90_glossary.md             # 📖 用語集：専門用語の定義
├── domains/                   # 🎯 ドメイン別ガイド
│   ├── kintone-customize/     # kintoneカスタマイズ（カスタムJavaScript）
│   │   └── 40_playbook.md
│   └── kintone-plugin/        # kintoneプラグイン開発
│       ├── 40_playbook.md
│       └── 50_jpc_customization.md  # JPC利用ガイド
└── env/                       # 🔐 環境変数管理
    ├── 00_env_overview.md
    ├── env.example
    └── env.schema.md
```

## 🚀 クイックスタート

### 1. 初めてこのプロジェクトで作業する場合

1. **`docs/ai/00_READ_FIRST.md`** を読む
   - ドキュメントの読み順と使い方を理解する

2. **`docs/ai/10_constitution.md`** を読む
   - プロジェクト全体で守るべきルールを理解する

3. **作業対象のドメインを決定**
   - kintoneカスタマイズ → `domains/kintone-customize/40_playbook.md`
   - kintoneプラグイン → `domains/kintone-plugin/40_playbook.md`

4. **`docs/ai/30_workflow.md`** を読む
   - 開発からリリースまでの流れを理解する

5. **`docs/ai/40_playbook.md`** を読む
   - 実践的なチェックリストを確認する

### 2. 既存メンバーの場合

作業開始前に以下を確認：
- 作業対象のドメイン別プレイブック
- 環境変数の設定（`docs/ai/env/`）
- 最新の変更履歴（CHANGELOGがあれば）

## 🎯 このPlaybookの目的

このplaybookは以下の目的で作成されています：

1. **品質の統一**: チーム全体で一貫した開発品質を保つ
2. **効率化**: よくある落とし穴を事前に回避し、開発効率を向上させる
3. **知識共有**: ベストプラクティスを文書化し、チーム全体で共有する
4. **AI開発の標準化**: AI開発における特有の注意点を明確化する

## 📖 ドキュメントの読み方

### 優先順位

ドキュメントは以下の順序で参照してください：

1. **憲法** (`10_constitution.md`) - 絶対的なルール
2. **方向性** (`20_direction.md`) - 価値観と優先事項
3. **ワークフロー** (`30_workflow.md`) - 開発の流れ
4. **共通プレイブック** (`40_playbook.md`) - 実践的なチェックリスト
5. **ドメイン別プレイブック** (`domains/<domain>/40_playbook.md`) - 領域固有のガイド

### 使い方

- **作業前**: 共通プレイブックとドメイン別プレイブックのチェックリストを確認
- **実装中**: ドメイン別プレイブックの技術的なガイドラインを参照
- **PR作成前**: 共通プレイブックのPR前チェックリストを確認
- **迷った時**: 憲法と方向性に立ち返って判断

## 🔧 対象技術

- **kintone**: サイボウズのクラウドサービス
  - カスタマイズ（カスタムJavaScript）
  - プラグイン開発
- **JoyzoPluginConfig (JPC)**: 社内プラグイン開発用ライブラリ
- **TypeScript**: プラグイン開発の主要言語
- **Node.js**: ビルドツールやLambda関数の実行環境

## 📝 コントリビューション

このplaybookは完璧ではありません。改善点や追加すべき内容があれば、チームで議論して更新してください。

### 更新時の注意

- 憲法や方向性の変更は、チーム全体の合意が必要です
- ドメイン別プレイブックは、該当ドメインの経験を積んだメンバーが更新します
- 変更内容は明確な理由と共に記載してください

## 📞 サポート

質問や不明点がある場合は：
1. まず関連するドキュメントを確認
   - 問題が発生した場合 → [トラブルシューティング](docs/ai/60_troubleshooting.md)
   - 用語が不明な場合 → [用語集](docs/ai/90_glossary.md)
2. チーム内で質問・議論
3. 必要に応じてドキュメントを更新

## 📝 その他のリソース

### AI向けリソース

- [クイックリファレンス](docs/ai/QUICK_REFERENCE.md) - **推奨**: 必要最小限の情報をまとめた要約版（約500トークン）
- [Playbook使用ガイド](docs/ai/USAGE_GUIDE.md) - 効率的な読み込み戦略のガイド

### その他

- [評価レポート](docs/ai/EVALUATION_REPORT.md) - このplaybookの評価結果
- [改善サマリー](docs/ai/IMPROVEMENT_SUMMARY.md) - 改善提案のサマリー
- [PRテンプレート](.github/pull_request_template.md) - Pull Requestのテンプレート
- [ADRテンプレート](adr/template.md) - アーキテクチャ決定記録のテンプレート
- [CHANGELOG](CHANGELOG.md) - 変更履歴

## 💡 AI向けの使用推奨

**重要**: 生成AIがこのplaybookを使用する場合は、**まず `AI_START_HERE.md`（プロジェクトルート）を参照してください**。

生成AIがこのplaybookを使用する場合：

1. **まず**: `AI_START_HERE.md` を読み込む（効率的な読み込み方法の指示）
2. **次に**: `docs/ai/QUICK_REFERENCE.md` を読み込む（約500トークン）
3. **必要に応じて**: 対象ドメインのプレイブックを読み込む
4. **問題発生時**: トラブルシューティングガイドを参照

詳細は `docs/ai/USAGE_GUIDE.md` を参照してください。

## 📦 各プロジェクトでのセットアップ

このプレイブックを各プロジェクトで使用する場合のセットアップ手順：

1. **セットアップ手順**: `SETUP_FOR_PROJECTS.md` を参照
2. **配置・管理方法**: `docs/ai/DEPLOYMENT_GUIDE.md` を参照

### 推奨される方法

- **Git Submodule**: 各プロジェクトのリポジトリにサブモジュールとして追加
- **軽量な参照ファイル**: 各プロジェクトに`docs/playbook-reference.md`を配置
- **CI/CDでの自動更新**: 定期的な更新の自動化

詳細は `docs/ai/DEPLOYMENT_GUIDE.md` を参照してください。

## 📄 ライセンス

このplaybookは社内利用を目的としています。

---

**最終更新**: 2024年（随時更新）
