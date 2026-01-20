---
title: kintone プラグインカスタマイズのための JPC 利用ガイド
version: 1.0.0
last_updated: 2024-12-XX
priority: 7
prerequisites:
  - docs/ai/10_constitution.md
  - docs/ai/domains/kintone-plugin/40_playbook.md
domain: kintone-plugin
tags: [kintone, plugin, jpc, typescript, custom39, settings]
related_documents:
  - docs/ai/domains/kintone-plugin/40_playbook.md
  - docs/ai/10_constitution.md
  - docs/ai/60_troubleshooting.md
---

# kintone プラグインカスタマイズのための JPC 利用ガイド

このドキュメントでは、社内で使用している kintone プラグイン向けテンプレート（custom39 リポジトリ）の実装を元に、プラグインの設定画面と動作側を **JoyzoPluginConfig (JPC)** で統一的に構築するためのお作法を整理します。JPC はプラグインの設定定義、UI 描画、保存・取得を一括で提供するライブラリです。従来の `kintone.plugin` API と併用すると設定形式が一致しないため、本ガイドに沿って設定ファイルと取得方法を実装することが推奨されます。

## ファイル構成と使用技術

custom39 テンプレートでは、プラグインのソースコードとリソースを以下のように整理しています。特に `src/setting.ts` が設定項目定義、`src/config.ts` が設定画面用処理、`src/desktop.ts` がプラグイン動作側処理を担当します。

```
.
├── build/           # ビルドスクリプト
├── src/            # TypeScript ソース
│   ├── config.ts   # 設定画面用コード
│   ├── desktop.ts  # 動作側コード
│   ├── setting.ts  # 設定定義
│   └── manifest.*.json  # プラグインの manifest
├── static/         # 静的ファイル
│   ├── lib/        # コアライブラリ
│   │   ├── jpc/    # JoyzoPluginConfig バージョン別ファイル
│   │   ├── JoyzoPluginConfig.es.js  # ES モジュール (固定名)
│   │   └── JoyzoPluginConfig.es.css # スタイルシート
│   ├── css/        # サンプル CSS
│   ├── html/       # 設定画面テンプレート
│   └── image/      # 画像
└── dist/           # ビルド出力
```

テンプレートは ES モジュール形式の JPC ライブラリを採用しており、`import { JoyzoPluginConfigClass } from '../static/lib/JoyzoPluginConfig.es.js'` で読み込みます。プラグインは TypeScript で実装し、ビルドスクリプト（Rollup/Vite 等）でバンドルする構成です。

## `setting.ts` の書き方と構成

`src/setting.ts` では、プラグインの設定項目とレイアウトを定義します。これは JPC が生成する設定画面の設計図であり、以下のような構成を持つオブジェクト `settings` をエクスポートします。

### 必須プロパティ

- **pluginName** – プラグインを識別する名称。ログやデバッグ出力に使用されます。
- **configs** – 各設定項目をキーで定義するオブジェクト。キーは項目の ID として使用され、UI 上の名前ではありません。後述の項目定義を参照してください。
- **layout** – 設定画面の UI レイアウト。ヘッダーやフッター、タブの有無などを指定できます。

### 設定項目の定義例

```ts
export const settings = {
  pluginName: "kintone-customizer",
  configs: {
    text: {
      id: "text",                // 設定項目の識別子（必須、ユニーク）
      label: "文字列",              // 設定画面に表示されるラベル
      type: "FIELD_SELECT",        // 入力タイプ（下記参照）
      fieldTypes: ["SINGLE_LINE_TEXT", "MULTI_LINE_TEXT"], // 対象フィールド種別
      singleSelect: true,         // 単一選択か複数選択か
      displayCode: true           // コード（フィールドコード）表示の有無
    },
    // 他の項目をここに追加
  },
  layout: {
    headerControl: true,          // ヘッダーに Save/Cancel を表示
    footerControl: false,
    fullScreen: true,
    tab: {
      tabLabel: "setting",        // タブ名
      addable: { min: 0, max: 3 }, // タブ追加が可能な場合の制限
      sortable: true
    }
  }
};
```

#### type の種類【入力フィールドのタイプ】

`type` プロパティには、JPC が提供する入力フィールドの種類を指定します。設定項目の用途に応じて適切なタイプを選択してください。主なタイプは以下の通りです。

- `SINGLE_LINE_TEXT` – 1行の文字列を入力するテキストフィールド。
- `MULTI_LINE_TEXT` – 複数行の文字列を入力するテキストエリア。
- `NUMBER` – 数値を入力するフィールド。
- `RICH_TEXT` – 書式付きテキストを入力できるリッチテキストエディタ。
- `DATE` – 日付を選択するカレンダー入力。
- `DATETIME` – 日付と時刻を選択する入力。
- `TIME` – 時刻のみを選択する入力。
- `LINK` – URL 等のリンクを入力するフィールド。
- `DROP_DOWN` – 任意の選択肢を持つドロップダウン。`options` プロパティで値とラベルを定義します。
- `RADIO_BUTTON` – 単一選択のラジオボタン。
- `CHECK_BOX` – 複数選択可能なチェックボックス。
- `MULTI_SELECT` – 複数選択可能な選択フィールド。`useSelectAll` で全選択ボタンの有無を指定できます。
- `USER_SELECT` – ユーザー選択フィールド。
- `GROUP_SELECT` – グループ選択フィールド。
- `ORGANIZATION_SELECT` – 組織選択フィールド。
- `APP_SELECT` – kintone アプリを選択するフィールド。
- `FIELD_SELECT` – kintone アプリのフィールドを選択するフィールド。`fieldTypes` で選択可能なフィールド種別を制限します。
- `COLOR_PICKER` – カラーピッカーで色を選択するフィールド。
- `STATUS_SELECT` / `VIEW_SELECT` / `ACTION_SELECT` – ステータス・ビュー・アクションを選択する特殊ドロップダウン。
- `CUSTOM` – React コンポーネントなど独自 UI を埋め込むためのカスタムフィールド。

上記以外にも `FILE_UPLOAD` や `CODE_BLOCK` などの特殊タイプがあります。JPC のバージョンやライブラリの更新によってサポートされるタイプが追加される可能性があるため、最新の JPC ドキュメントやソースコードを参照してください。

項目が多く複雑になるほどメンテナンスが難しくなるため、設定画面は必要最低限の入力項目に絞り、明確なラベルやヘルプテキストを付与することが望ましいです。

## 設定画面の実装 (`config.ts`)

設定画面では `JoyzoPluginConfigClass` を初期化して画面を描画します。テンプレートでは次のように実装されています。

```ts
import './config.scss';
import '../static/lib/JoyzoPluginConfig.es.css';
import { JoyzoPluginConfigClass } from '../static/lib/JoyzoPluginConfig.es.js';
import { settings } from './setting';

((PLUGIN_ID: string) => {
  'use strict';
  // JPC インスタンスを初期化
  const JPC = new JoyzoPluginConfigClass({
    setting: settings,   // 先ほどの設定定義
    pluginId: PLUGIN_ID  // kintoneが提供するプラグインID
  });
  // 設定画面を描画
  JPC.init();
})(kintone.$PLUGIN_ID);
```

ここで `JPC.init()` は設定画面の生成と保存ボタンの処理を自動で行います。**manifest.json に JPC ライブラリの読み込みは不要** であり、ビルド時にバンドルされます。

## 動作側での設定取得 (`desktop.ts` 等)

プラグインの動作側（レコード一覧/詳細画面やイベントハンドラ）では、設定値を取得してロジックに反映します。JPC では以下のメソッドを用意しています。

- `getConfig()` – 非同期で現在の設定を取得します。JPC の内部で kintone.plugin.app.getConfig() を呼び出して設定を復元します。
- `getConfigSync()` – 設定を同期的に取得します。初期化完了後に利用してください。非同期処理が不要なため簡潔に書けます。

テンプレートの例では以下のように使用しています。

```ts
import { JoyzoPluginConfigClass } from '../static/lib/JoyzoPluginConfig.es.js';
import { settings } from './setting';

((PLUGIN_ID: string) => {
  'use strict';
  const JPC = new JoyzoPluginConfigClass({
    setting: settings,
    pluginId: PLUGIN_ID,
  });
  
  // 条件: レコード一覧画面が表示された時
  kintone.events.on('app.record.index.show', async (event) => {
    // 条件: JPCの初期化が完了している場合
    const configs = JPC.getConfigSync();
    
    // 設定値にアクセス: configs.<設定ID>
    // 例: configs.text で設定値を取得
    
    return event;
  });
})(kintone.$PLUGIN_ID);
```

JPC で設定データを保持すると、従来の `kintone.plugin.app.getConfig()` とは異なる独自形式で保存されます。**動作側で JPC の getConfig()/getConfigSync() を使用しないと設定オブジェクトを正しく復元できない** ため注意してください。取得したオブジェクトは `configs.<設定ID>` の形式で値にアクセスできます。

### 非同期取得の注意点

初期化直後やプラグインロード時に設定がまだ保存されていない場合は `getConfig()` を利用して非同期に読み込みます。`getConfigSync()` は設定が読み込まれている前提で利用してください。

### 設定値が未登録の場合の扱い方針

設定値が未登録（`undefined`）の場合の扱いは、以下の方針に従ってください。詳細は `docs/ai/domains/kintone-plugin/40_playbook.md` の「設定値が未登録の場合の扱い方針」を参照してください。

1. **実装時にデフォルト値の扱いを仕様として決める** - 各設定項目について、必須項目か任意項目か、デフォルト値が必要か、未設定時の動作を決定します。
2. **デフォルト値の指定がない場合は問い合わせる** - 仕様書にデフォルト値の指定がない場合、勝手にデフォルト値を決めず、ステークホルダーに問い合わせます。
3. **デフォルト値の指定がない場合はエラーハンドリングを適切に行う** - 必須項目の場合はエラーメッセージを表示、任意項目の場合は処理をスキップします。

#### ✅ 良い例: エラーハンドリングを含む設定取得

```ts
kintone.events.on('app.record.index.show', async (event) => {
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
});
```

#### ❌ 悪い例: 仕様確認なしにデフォルト値を決める

```ts
// ❌ 悪い例: 仕様を確認せずにデフォルト値を決める
kintone.events.on('app.record.index.show', async (event) => {
  const configs = JPC.getConfigSync();
  // 仕様確認なしにデフォルト値を決めている - これは間違い
  const targetField = configs.targetField || 'field1';
  // ...
  return event;
});
```

## 実装上のベストプラクティス

- **設定IDは英数字でユニークに** – 他のプラグインや今後追加する項目と衝突しない名前を付けます。
- **単一・複数選択を適切に設定** – `singleSelect` を true にするとドロップダウンなどが単一選択になります。
- **fieldTypes で対象フィールドを絞る** – フィールド選択型の場合、プラグインが意図しないフィールドタイプを選択できないようにします。
- **ヘッダー/フッター/タブを使い分ける** – `layout` プロパティで設定画面のユーザー体験を調整します。タブ数の最小値・最大値や並び替え可否も指定可能です。
- **JPC ライブラリのバージョン管理** – custom39 では `static/lib/jpc` にバージョン付きファイルを配置し、固定名ファイル (`JoyzoPluginConfig.es.js`) はシンボリックリンクで最新バージョンにリンクします。バージョンアップ時はライブラリを更新するだけでコードを修正する必要がありません。

## まとめ

JPC (JoyzoPluginConfig) を用いることで、kintone プラグインの設定画面生成と設定値の取得を統一的に扱えます。設定定義 (`setting.ts`) を正しく記述し、設定画面 (`config.ts`) で `JPC.init()` を呼び出すだけで UI が自動生成されます。また動作側では `getConfig()` / `getConfigSync()` を使って設定を取得し、独自形式の設定データをシームレスに利用します。custom39 テンプレートのファイル構成と実装を参考に、プラグインカスタマイズを進めてください。