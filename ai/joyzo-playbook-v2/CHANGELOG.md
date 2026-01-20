# Changelog

このプロジェクトの変更履歴を記録します。

## [Unreleased]

### Added
- AI開発ガイドライン (`docs/ai/25_ai_development.md`) を追加
- トラブルシューティングガイド (`docs/ai/60_troubleshooting.md`) を追加
- 用語集 (`docs/ai/90_glossary.md`) を追加
- README.md を追加
- PRテンプレート (`.github/pull_request_template.md`) を追加
- ADRテンプレート (`adr/template.md`) を追加
- 評価レポート (`docs/ai/EVALUATION_REPORT.md`) を追加
- 改善サマリー (`docs/ai/IMPROVEMENT_SUMMARY.md`) を追加
- 生成AI向け可読性評価レポート (`docs/ai/AI_READABILITY_EVALUATION.md`) を追加
- **クイックリファレンス** (`docs/ai/QUICK_REFERENCE.md`) を追加 - AI向けの要約版（約500トークン）
- **Playbook使用ガイド** (`docs/ai/USAGE_GUIDE.md`) を追加 - 効率的な読み込み戦略のガイド
- **AI_START_HERE.md** を追加 - AI向けの開始ガイド
- **配置・管理ガイド** (`docs/ai/DEPLOYMENT_GUIDE.md`) を追加 - 各プロジェクトでの管理方法
- **セットアップ手順** (`SETUP_FOR_PROJECTS.md`) を追加 - 各プロジェクトでのセットアップ手順
- **.cursorrules** を追加 - Cursor IDE向けの設定
- 各ドキュメントにYAMLフロントマター（メタデータ）を追加
- イベントハンドラの実装例（良い例と悪い例の対比）を追加
- 設定値が未登録の場合の扱い方針を追加

### Changed
- `docs/ai/00_READ_FIRST.md` にAI開発ガイドラインへの参照を追加
- 各ドキュメントに関連ドキュメントへのリンクを追加（相互参照の強化）
- kintoneプラグインプレイブックに設定値未登録時の扱い方針を追加
- kintoneカスタマイズプレイブックにイベントハンドラの具体例を追加
- JPC利用ガイドに設定値未登録時の扱い方針を追加
- コード例に条件分岐のコメントを追加（AIの解釈精度向上）

### Removed
- ルートディレクトリの重複ファイル `jpc_plugin_customization.md` を削除
- `50_jpc_customization.md` から不要な参照ID表記を削除

## [1.0.0] - 2024-XX-XX

### Added
- 憲法 (`docs/ai/10_constitution.md`)
- 方向性 (`docs/ai/20_direction.md`)
- ワークフロー (`docs/ai/30_workflow.md`)
- 共通プレイブック (`docs/ai/40_playbook.md`)
- kintoneカスタマイズプレイブック (`docs/ai/domains/kintone-customize/40_playbook.md`)
- kintoneプラグインプレイブック (`docs/ai/domains/kintone-plugin/40_playbook.md`)
- JPC利用ガイド (`docs/ai/domains/kintone-plugin/50_jpc_customization.md`)
- 環境変数管理 (`docs/ai/env/`)

---

## フォーマット

このCHANGELOGは [Keep a Changelog](https://keepachangelog.com/ja/1.0.0/) の形式に従っています。

### カテゴリ

- **Added**: 新機能の追加
- **Changed**: 既存機能の変更
- **Deprecated**: 非推奨になった機能
- **Removed**: 削除された機能
- **Fixed**: バグ修正
- **Security**: セキュリティに関する変更
