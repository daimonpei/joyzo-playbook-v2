# トラブルシューティングガイド

このドキュメントでは、kintone開発やAI開発でよくある問題とその解決方法をまとめます。問題に遭遇した際は、まずこのガイドを参照してください。

## 目次

- [kintoneカスタマイズ関連](#kintoneカスタマイズ関連)
- [kintoneプラグイン関連](#kintoneプラグイン関連)
- [環境変数関連](#環境変数関連)
- [ビルド・デプロイ関連](#ビルドデプロイ関連)
- [AI開発関連](#ai開発関連)

## kintoneカスタマイズ関連

### イベントが発火しない

**症状**: イベントハンドラが登録されているのに、イベントが発火しない

**原因と解決方法**:

1. **イベント名のタイポ**
   - `app.record.create.show` と `app.record.create.submit` を混同していないか確認
   - [kintoneイベント一覧](https://developer.cybozu.io/hc/ja/articles/202166310)を確認

2. **イベントハンドラの登録タイミング**
   - `kintone.events.on()` は、DOMContentLoadedの前に実行する必要がある
   - プラグインの場合は、プラグインの読み込みタイミングを確認

3. **return文の欠如**
   - イベントハンドラは必ず `return event;` を返す必要がある
   - 非同期処理の場合は `async` 関数として `await` 後に `return event;` を返す

```typescript
// ❌ 悪い例：returnがない
kintone.events.on('app.record.create.show', (event) => {
  event.record.field.value = { value: 'test' };
  // returnがない！
});

// ✅ 良い例：returnがある
kintone.events.on('app.record.create.show', (event) => {
  event.record.field.value = { value: 'test' };
  return event;
});
```

### 設定が反映されない

**症状**: カスタマイズの設定を変更したが、反映されない

**原因と解決方法**:

1. **キャッシュの問題**
   - ブラウザのキャッシュをクリアする
   - ハードリロード（Ctrl+Shift+R / Cmd+Shift+R）を実行

2. **設定ファイルの読み込みエラー**
   - ブラウザのコンソールでエラーを確認
   - ファイルパスが正しいか確認

3. **環境差分の混入**
   - 開発環境の設定が本番環境に残っていないか確認
   - `.env` ファイルの設定を確認

### 他カスタマイズとの競合

**症状**: 他のカスタマイズやプラグインと競合して、動作が不安定になる

**原因と解決方法**:

1. **グローバル名前空間の汚染**
   - 変数や関数をグローバルスコープに定義しない
   - IIFE（即時関数）でスコープを閉じる

```typescript
// ❌ 悪い例：グローバル変数
let config = {};

// ✅ 良い例：IIFEでスコープを閉じる
((PLUGIN_ID: string) => {
  'use strict';
  const config = {};
  // 処理...
})(kintone.$PLUGIN_ID);
```

2. **DOM操作の競合**
   - セレクタを具体的にする（IDやクラスを使用）
   - 既存の要素を確認してから操作する

3. **イベントの重複登録**
   - 同じイベントに複数回登録されていないか確認
   - 必要に応じて `kintone.events.off()` で解除してから再登録

## kintoneプラグイン関連

### プラグインが読み込まれない

**症状**: プラグインをインストールしたが、動作しない

**原因と解決方法**:

1. **manifest.jsonのエラー**
   - manifest.jsonの構文エラーを確認
   - 必須フィールドが正しく設定されているか確認

2. **ビルドファイルのパス**
   - manifest.jsonの `js` や `css` のパスが正しいか確認
   - ビルド後のファイルが正しい場所に出力されているか確認

3. **プラグインの有効化**
   - kintoneのプラグイン設定画面でプラグインが有効になっているか確認
   - 対象アプリにプラグインが適用されているか確認

### 設定画面が表示されない

**症状**: プラグインの設定画面を開こうとすると、エラーが表示される

**原因と解決方法**:

1. **JPCライブラリの読み込みエラー**
   - `static/lib/JoyzoPluginConfig.es.js` が正しく配置されているか確認
   - ビルド時にライブラリがバンドルされているか確認

2. **設定定義のエラー**
   - `setting.ts` の構文エラーを確認
   - `settings` オブジェクトが正しくエクスポートされているか確認

3. **プラグインIDの取得エラー**
   - `kintone.$PLUGIN_ID` が正しく取得できているか確認
   - プラグインIDが正しく設定されているか確認

```typescript
// ✅ 設定画面の実装例
import '../static/lib/JoyzoPluginConfig.es.css';
import { JoyzoPluginConfigClass } from '../static/lib/JoyzoPluginConfig.es.js';
import { settings } from './setting';

((PLUGIN_ID: string) => {
  'use strict';
  const JPC = new JoyzoPluginConfigClass({
    setting: settings,
    pluginId: PLUGIN_ID,
  });
  JPC.init();
})(kintone.$PLUGIN_ID);
```

### JPCの設定取得エラー

**症状**: `getConfigSync()` や `getConfig()` でエラーが発生する

**原因と解決方法**:

1. **初期化前の呼び出し**
   - `getConfigSync()` は初期化完了後に呼び出す
   - 初期化前の場合は `await JPC.getConfig()` を使用

2. **設定が保存されていない**
   - 設定画面で一度保存しているか確認
   - デフォルト値を設定する処理を追加

```typescript
// ✅ 設定取得の実装例
const JPC = new JoyzoPluginConfigClass({
  setting: settings,
  pluginId: PLUGIN_ID,
});

kintone.events.on('app.record.index.show', async (event) => {
  const configs = JPC.getConfigSync();
  // 設定値が未定義の場合のデフォルト値設定
  const targetField = configs.targetField || '';
  if (!targetField) {
    console.warn('設定が保存されていません');
    return event;
  }
  // 処理...
  return event;
});
```

3. **設定IDの不一致**
   - `setting.ts` で定義した設定IDと取得時のIDが一致しているか確認
   - 設定IDは英数字でユニークである必要がある

## 環境変数関連

### 環境変数が読み込まれない

**症状**: `.env` ファイルに設定した環境変数が読み込まれない

**原因と解決方法**:

1. **ファイル名の間違い**
   - `.env` ファイルが正しい場所にあるか確認
   - `.env.example` と `.env` を混同していないか確認

2. **環境変数の読み込み方法**
   - 使用しているライブラリ（dotenvなど）が正しく設定されているか確認
   - ビルドツールの設定で環境変数が正しく注入されているか確認

3. **環境変数の命名規則**
   - 環境変数名が正しいか確認（大文字小文字を区別）
   - `env.schema.md` で定義された命名規則に従っているか確認

### 環境差分の混入

**症状**: 開発環境の設定が本番環境に混入している

**原因と解決方法**:

1. **ハードコードされた値**
   - コード内に環境固有の値がハードコードされていないか確認
   - すべての環境差分を環境変数で管理する

2. **`.env` ファイルのコミット**
   - `.env` ファイルが `.gitignore` に含まれているか確認
   - `.env.example` のみをコミットし、実値は含めない

3. **環境変数の検証**
   - CIで環境変数のスキーマ検証を実施
   - 必須環境変数が設定されているか確認

## ビルド・デプロイ関連

### ビルドエラー

**症状**: `npm run build` や `yarn build` でエラーが発生する

**原因と解決方法**:

1. **TypeScriptの型エラー**
   - 型エラーの詳細を確認
   - `tsconfig.json` の設定を確認

2. **依存関係の不整合**
   - `package.json` の依存関係を確認
   - `node_modules` を削除して再インストール（`rm -rf node_modules && npm install`）

3. **ビルドツールの設定エラー**
   - RollupやViteの設定ファイルを確認
   - エラーメッセージの詳細を確認

### デプロイ失敗

**症状**: デプロイが失敗する、またはデプロイ後に動作しない

**原因と解決方法**:

1. **ファイルパスの問題**
   - デプロイ先のファイルパスが正しいか確認
   - 相対パスと絶対パスの使い分けを確認

2. **権限の問題**
   - デプロイ先のディレクトリに書き込み権限があるか確認
   - 実行権限が正しく設定されているか確認

3. **環境変数の設定**
   - デプロイ先の環境変数が正しく設定されているか確認
   - CI/CDの設定で環境変数が正しく注入されているか確認

## AI開発関連

### API呼び出しのエラー

**症状**: AI APIの呼び出しが失敗する

**原因と解決方法**:

1. **認証エラー**
   - APIキーが正しく設定されているか確認
   - APIキーの有効期限を確認

2. **レート制限**
   - レート制限エラーの場合は、指数バックオフでリトライ
   - リクエスト頻度を制限する

```typescript
// ✅ レート制限対応の実装例
async function callAIAPIWithRetry(prompt: string, maxRetries = 3) {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await callAIAPI(prompt);
    } catch (error) {
      if (error.code === 'RATE_LIMIT' && i < maxRetries - 1) {
        const waitTime = Math.pow(2, i) * 1000; // 指数バックオフ
        await new Promise(resolve => setTimeout(resolve, waitTime));
        continue;
      }
      throw error;
    }
  }
}
```

3. **タイムアウト**
   - タイムアウト時間を適切に設定
   - 長時間かかる処理は非同期で実行

### コストが予想以上に高い

**症状**: AI APIのコストが予想を超えている

**原因と解決方法**:

1. **リクエスト頻度の確認**
   - 不要なAPI呼び出しがないか確認
   - キャッシュを活用してリクエスト数を削減

2. **トークン数の確認**
   - 入力トークン数が適切か確認
   - 不要な情報を含めていないか確認

3. **モデルの選択**
   - 用途に応じて適切なモデルを選択
   - 高精度が必要ない場合は、コストの低いモデルを使用

### レスポンスが遅い

**症状**: AI APIのレスポンスが遅い

**原因と解決方法**:

1. **タイムアウト設定の確認**
   - タイムアウト時間が適切に設定されているか確認
   - 長時間かかる処理は非同期で実行

2. **キャッシュの活用**
   - 同じ入力に対する結果をキャッシュ
   - キャッシュの有効期限を適切に設定

3. **バッチ処理の検討**
   - 複数のリクエストをまとめて処理
   - バッチサイズを最適化

## その他の問題

### ログに機密情報が出力される

**症状**: ログにAPIキーや個人情報が出力されている

**原因と解決方法**:

1. **ログ出力の確認**
   - ログ出力前に機密情報をマスキング
   - 本番環境では詳細なログを出力しない

```typescript
// ✅ 機密情報のマスキング例
function maskSensitiveData(data: string): string {
  return data
    .replace(/\b[\w.-]+@[\w.-]+\.\w+\b/g, '[EMAIL]')
    .replace(/\b\d{2,4}-\d{2,4}-\d{4}\b/g, '[PHONE]')
    .replace(/sk-[a-zA-Z0-9]{32,}/g, '[API_KEY]');
}

console.log('Request:', maskSensitiveData(request));
```

2. **環境変数の確認**
   - 環境変数がログに出力されていないか確認
   - エラーメッセージに機密情報が含まれていないか確認

## 問題が解決しない場合

1. **ドキュメントの確認**
   - 関連するプレイブックやガイドラインを再確認
   - `00_READ_FIRST.md` から順に確認

2. **ログの確認**
   - ブラウザのコンソールでエラーを確認
   - サーバーログでエラーを確認

3. **チームへの相談**
   - 問題を整理してチームに相談
   - 解決方法をドキュメントに追加

## まとめ

このトラブルシューティングガイドは、実際の問題解決経験を積み重ねて更新していきます。新しい問題や解決方法を見つけた場合は、このドキュメントに追加してください。

## 関連ドキュメント

- [共通プレイブック](40_playbook.md) - 実践的なチェックリスト
- [kintoneカスタマイズプレイブック](domains/kintone-customize/40_playbook.md) - kintoneカスタマイズのガイド
- [kintoneプラグインプレイブック](domains/kintone-plugin/40_playbook.md) - kintoneプラグインのガイド
- [AI開発ガイドライン](25_ai_development.md) - AI開発特有の注意点
- [用語集](90_glossary.md) - 専門用語の定義
