---
title: kintone プラグインプレイブック
version: 1.0.0
last_updated: 2024-12-XX
priority: 6
prerequisites:
  - docs/ai/10_constitution.md
  - docs/ai/40_playbook.md
domain: kintone-plugin
tags: [kintone, plugin, jpc, typescript, custom39]
related_documents:
  - docs/ai/40_playbook.md
  - docs/ai/domains/kintone-plugin/50_jpc_customization.md
  - docs/ai/10_constitution.md
  - docs/ai/30_workflow.md
  - docs/ai/60_troubleshooting.md
  - docs/ai/env/00_env_overview.md
---

# kintone プラグインプレイブック

ここでは、kintone プラグインを開発する際の実践的なガイドラインとチェックリストをまとめます。特に **JoyzoPluginConfig (JPC)** を利用したプラグインの場合、設定画面と動作コードの両方に共通の作法があります。このプレイブックでは、custom39 テンプレートをもとにファイル構成、設定定義、設定取得のポイントを整理し、現場で迷いがちな部分を補足します。

## 1. ファイル構成の全体像

custom39 リポジトリのテンプレートでは、プラグインは以下のような構造で管理します。

```
├── src/            # TypeScript ソース
│   ├── setting.ts  # JPC 設定定義（必須）
│   ├── config.ts   # 設定画面用コード
│   ├── desktop.ts  # プラグイン本体の動作コード
│   └── manifest.***.json # プラグイン manifest
├── static/         # 静的リソース
│   └── lib/        # JPC ライブラリ等
└── dist/           # ビルド出力
```

設定画面や動作コードは TypeScript で記述し、ビルドツール（Rollup や Vite など）でバンドルします。`manifest.json` は kintone に登録するためのファイルであり、JPC のライブラリは `static/lib` 以下に配置されます。

## 2. 設定定義 (`setting.ts`)

プラグインの設定項目やレイアウトは `src/setting.ts` 内でエクスポートする `settings` オブジェクトで定義します。主なポイントは次の通りです。

- **pluginName** – プラグインを識別する名称。ログ出力や設定取得時の識別に利用します。
- **configs** – 設定項目の定義。項目 ID をキーとし、`label` や `type`（`FIELD_SELECT`、`INPUT` など）を指定します。必要に応じて `fieldTypes` や `options` を設定します。
- **layout** – 設定画面のレイアウト。ヘッダー・フッター表示やタブ構成、追加可能数などを細かく制御できます。

各項目の詳細やサンプルは `docs/ai/domains/kintone-plugin/50_jpc_customization.md` にまとまっています。実装時はそちらを参照し、必要な項目だけを取り込んでください。

## 3. 設定画面の実装 (`config.ts`)

設定画面では、JPC クラスを初期化して UI を描画します。

```ts
import '../static/lib/JoyzoPluginConfig.es.css';
import { JoyzoPluginConfigClass } from '../static/lib/JoyzoPluginConfig.es.js';
import { settings } from './setting';

((PLUGIN_ID: string) => {
  const JPC = new JoyzoPluginConfigClass({
    setting: settings,
    pluginId: PLUGIN_ID,
  });
  JPC.init();
})(kintone.$PLUGIN_ID);
```

ポイントは以下の通りです。

- ライブラリのスタイルシート（`.es.css`）をインポートして設定画面のスタイルを適用します。
- `JPC.init()` で Save/Cancel ボタンやタブなどを含む設定画面が自動生成されます。
- manifest への JPC ライブラリ読み込みの記述は不要です。ビルドでバンドルされるため、`static/lib` に置いたファイルをインポートするだけで動作します。

## 4. プラグイン動作側 (`desktop.ts`) での設定取得

JPC を用いたプラグインでは、設定値の取得に **JPC のメソッド** を利用します。従来の `kintone.plugin.app.getConfig()` は JPC が保持する設定データ形式と互換性がないため使用しないでください。

```ts
import { JoyzoPluginConfigClass } from '../static/lib/JoyzoPluginConfig.es.js';
import { settings } from './setting';

((PLUGIN_ID: string) => {
  const JPC = new JoyzoPluginConfigClass({
    setting: settings,
    pluginId: PLUGIN_ID,
  });
  
  kintone.events.on('app.record.index.show', async (event) => {
    // 条件: JPCの初期化が完了している場合
    const configs = JPC.getConfigSync(); // 同期取得（初期化後）
    
    // 設定値にアクセス: configs.<設定ID>
    // 例: configs.targetField で設定値を取得
    
    return event;
  });
})(kintone.$PLUGIN_ID);
```

### ✅ 良い例: エラーハンドリングを含む完全な実装

```ts
import { JoyzoPluginConfigClass } from '../static/lib/JoyzoPluginConfig.es.js';
import { settings } from './setting';

((PLUGIN_ID: string) => {
  'use strict';
  const JPC = new JoyzoPluginConfigClass({
    setting: settings,
    pluginId: PLUGIN_ID,
  });
  
  kintone.events.on('app.record.index.show', async (event) => {
    try {
      // 条件: JPCの初期化が完了している場合
      const configs = JPC.getConfigSync();
      
      // 条件: 必須設定項目が未設定の場合
      if (configs.targetField === undefined) {
        // エラーハンドリング: ユーザーに設定が必要であることを通知
        event.error = 'プラグインの設定が完了していません。設定画面で「対象フィールド」を選択してください。';
        return event;
      }
      
      // 処理を続行
      // configs.targetField を使用した処理
      
      return event;
    } catch (error) {
      // エラーハンドリング: 予期しないエラーを捕捉
      console.error('プラグイン実行エラー:', error);
      event.error = 'プラグインの実行中にエラーが発生しました。';
      return event;
    }
  });
})(kintone.$PLUGIN_ID);
```

### ❌ 悪い例: エラーハンドリングがない実装

```ts
// ❌ 悪い例: エラーハンドリングがない
kintone.events.on('app.record.index.show', async (event) => {
  const configs = JPC.getConfigSync();
  // 設定値が undefined の場合の処理がない
  // エラーが発生する可能性がある
  const value = configs.targetField.value; // エラー: Cannot read property 'value' of undefined
  return event;
});
```

主な注意点は次の通りです。

- **getConfigSync()** は JPC の初期化完了後に利用してください。初期化前や非同期な処理が必要な場合は `await JPC.getConfig()` を使用します。
- 取得した設定オブジェクトは `configs.<設定ID>` の形式で参照します。`event` に直接設定値が入っているわけではないので注意してください。
- **設定値が未登録の場合の扱い**: 設定値が未登録の場合は `undefined` になります。デフォルト値の扱いは実装時に仕様として決定し、仕様に従って実装してください。

### 設定値が未登録の場合の扱い方針

設定値が未登録（`undefined`）の場合の扱いは、以下の方針に従ってください。

#### 1. 実装時にデフォルト値の扱いを仕様として決める

実装前に、各設定項目について以下を決定します：
- 必須項目か任意項目か
- デフォルト値が必要か、必要ならその値は何か
- 未設定時の動作（エラー表示、デフォルト値使用、処理スキップなど）

#### 2. デフォルト値の指定がない場合は問い合わせる

仕様書や要件定義にデフォルト値の指定がない場合、**勝手にデフォルト値を決めず**、以下のいずれかを実施します：
- ステークホルダー（プロダクトオーナー、設計者など）に問い合わせる
- PRやコメントに「デフォルト値の扱いについて確認が必要」と明記する
- 仕様書を更新してデフォルト値の扱いを明確にする

#### 3. デフォルト値の指定がない場合はエラーハンドリングを適切に行う

デフォルト値が仕様として決まっていない場合、以下のいずれかの方法でエラーハンドリングを行います：

**パターンA: 必須項目の場合 - エラーメッセージを表示**

```ts
kintone.events.on('app.record.index.show', async (event) => {
  const configs = JPC.getConfigSync();
  
  // 条件: 必須項目が未設定の場合
  if (configs.targetField === undefined) {
    // エラーハンドリング: ユーザーに設定が必要であることを通知
    const errorMessage = 'プラグインの設定が完了していません。設定画面で「対象フィールド」を選択してください。';
    event.error = errorMessage;
    return event;
  }
  
  // 処理を続行
  // ...
  return event;
});
```

**パターンB: 任意項目の場合 - 処理をスキップ**

```ts
kintone.events.on('app.record.index.show', async (event) => {
  const configs = JPC.getConfigSync();
  
  // 条件: 任意項目が未設定の場合
  if (configs.optionalField === undefined) {
    // エラーハンドリング: 処理をスキップ（エラーは出さない）
    console.log('オプション設定が未設定のため、処理をスキップします');
    return event;
  }
  
  // 処理を続行
  // ...
  return event;
});
```

**パターンC: 仕様でデフォルト値が決まっている場合**

```ts
kintone.events.on('app.record.index.show', async (event) => {
  const configs = JPC.getConfigSync();
  
  // 条件: 仕様でデフォルト値が決まっている場合
  // 注意: このデフォルト値は仕様書で定義されている必要がある
  const maxRecords = configs.maxRecords ?? 100; // 仕様で決まったデフォルト値: 100
  
  // 処理を続行
  // ...
  return event;
});
```

#### ❌ 悪い例: 仕様を確認せずにデフォルト値を決める

```ts
// ❌ 悪い例: 仕様を確認せずにデフォルト値を決める
const targetField = configs.targetField || 'field1'; // 仕様確認なしにデフォルト値を決めている
```

このような実装は避けてください。デフォルト値が必要な場合は、必ず仕様として決定してから実装します。

## 5. 設定 ID と入力タイプのベストプラクティス

- **ID は英数字でユニークに** – 他プラグインや今後追加する項目と衝突しないように、プロジェクト固有のプレフィックスを付与することも検討します。
- **用途に適した type を選択** – フィールド選択 (`FIELD_SELECT`) は `fieldTypes` で対象フィールド種別を絞り、単一選択 (`singleSelect: true`) か複数選択かを明示します。固定選択肢には `SELECT` と `options` を利用します。
- **設定画面はシンプルに** – 項目が多くなるとユーザーの負担やバグの原因になります。最低限の入力に絞り、ラベルやヘルプテキストで補足説明を提供します。

## 6. JPC ガイドラインの参照

より詳細な実装例や注意点は、別ドキュメント `50_jpc_customization.md` にまとめています。このプレイブックと併せて参照し、JPC を活用したプラグイン開発を標準化してください。

## 7. まとめ

このプレイブックは、kintone プラグイン開発における基本的なファイル構成、設定定義、JPC による設定画面生成、設定取得の流れを示しました。共通プレイブックや憲法に沿って開発を進めつつ、JPC を利用する場合は本プレイブックのチェックリストと `50_jpc_customization.md` を活用し、統一的かつ安全なプラグイン開発を実現してください。

## 関連ドキュメント

- [共通プレイブック](../../40_playbook.md) - ドメインを問わず共通のチェックリスト
- [JPC利用ガイド](50_jpc_customization.md) - JPCの詳細な実装ガイド
- [憲法](../../10_constitution.md) - 共通で守るべき絶対ルール
- [ワークフロー](../../30_workflow.md) - 実装からリリースまでの流れ
- [トラブルシューティング](../../60_troubleshooting.md) - kintoneプラグイン関連の問題と解決方法
- [環境変数管理](../../env/00_env_overview.md) - 環境差分の管理方法