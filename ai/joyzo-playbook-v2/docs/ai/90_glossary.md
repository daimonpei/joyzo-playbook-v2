# 用語集

このドキュメントでは、このplaybookで使用される専門用語や略語を定義します。

## A

### ADR (Architecture Decision Record)
アーキテクチャの決定を記録する文書。重要な設計判断や方針変更を記録し、後で参照できるようにします。詳細は `adr/template.md` を参照してください。

### AI開発
人工知能（AI）を活用した開発。このplaybookでは、AI APIを利用した機能実装や、AIを活用した開発支援を指します。

## C

### カスタマイズ（kintoneカスタマイズ）
kintoneの「カスタマイズ」機能を使用した機能拡張。カスタムJavaScriptを記述して、kintoneの動作を変更します。プラグインとは異なり、kintoneの標準機能として提供されています。

## D

### ドメイン
このplaybookでは、開発対象となる領域を指します。現在は以下のドメインが定義されています：
- `kintone-customize`: kintoneのカスタマイズ（カスタムJavaScript）
- `kintone-plugin`: kintoneプラグイン開発

## E

### イベントハンドラ
kintoneのイベント（レコード作成、編集、表示など）を処理する関数。`kintone.events.on()` で登録し、イベントが発火した際に実行されます。必ず `event` オブジェクトを返す必要があります。

```typescript
// イベントハンドラの例
kintone.events.on('app.record.create.show', (event) => {
  // 処理...
  return event; // 必ず返す
});
```

### 環境変数
環境ごとに異なる設定値（サブドメイン、APIキーなど）を管理するための変数。`.env` ファイルで管理し、コードにハードコードしないようにします。詳細は `docs/ai/env/` を参照してください。

## J

### JPC (JoyzoPluginConfig)
社内で使用しているkintoneプラグイン向けの設定管理ライブラリ。プラグインの設定定義、UI描画、保存・取得を一括で提供します。詳細は `docs/ai/domains/kintone-plugin/50_jpc_customization.md` を参照してください。

## K

### kintone
サイボウズが提供するクラウド型の業務アプリ作成プラットフォーム。このplaybookでは、kintoneを活用した開発を対象としています。

## P

### プラグイン（kintoneプラグイン）
kintoneの「プラグイン」機能を使用した機能拡張。JavaScriptやCSSをパッケージ化して、kintoneに追加機能を提供します。カスタマイズとは異なり、プラグインストアで配布することも可能です。

### プレイブック
開発における実践的なガイドラインやチェックリスト。このplaybookでは、共通プレイブックとドメイン別プレイブックが定義されています。

## R

### REST API
kintoneのレコードを操作するためのAPI。フロントエンドから `kintone.api()` で呼び出すか、バックエンドからHTTPリクエストで呼び出します。

## S

### 設定定義（setting.ts）
JPCを使用したプラグイン開発において、設定項目とレイアウトを定義するファイル。`src/setting.ts` に配置され、`settings` オブジェクトをエクスポートします。

## その他

### 憲法
このplaybookにおける絶対的なルール。すべての判断・作業は憲法に従う必要があります。詳細は `docs/ai/10_constitution.md` を参照してください。

### 方向性
プロジェクトの価値観や優先事項を示す指針。技術選定や設計判断に迷った場合の判断基準となります。詳細は `docs/ai/20_direction.md` を参照してください。

### ワークフロー
依頼を受けてからPRを出しリリースするまでの基本的な流れ。詳細は `docs/ai/30_workflow.md` を参照してください。

---

この用語集は、新しい用語が追加されるたびに更新していきます。不明な用語があれば、このドキュメントに追加してください。

## 関連ドキュメント

- [00_READ_FIRST](00_READ_FIRST.md) - ドキュメントの読み順
- [共通プレイブック](40_playbook.md) - 実践的なチェックリスト
- [トラブルシューティング](60_troubleshooting.md) - よくある問題と解決方法
