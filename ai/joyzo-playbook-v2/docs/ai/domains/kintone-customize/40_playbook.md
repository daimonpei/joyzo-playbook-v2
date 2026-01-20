---
title: kintone カスタマイズプレイブック
version: 1.0.0
last_updated: 2024-12-XX
priority: 6
prerequisites:
  - docs/ai/10_constitution.md
  - docs/ai/40_playbook.md
domain: kintone-customize
tags: [kintone, customize, javascript, event-handler]
related_documents:
  - docs/ai/40_playbook.md
  - docs/ai/10_constitution.md
  - docs/ai/30_workflow.md
  - docs/ai/60_troubleshooting.md
  - docs/ai/env/00_env_overview.md
---

# kintone カスタマイズプレイブック

このドキュメントは、kintone の「プラグインではない」カスタマイズ（カスタム JavaScript）を開発・運用する際の実践ガイドです。イベントハンドラの作法、複数カスタマイズが共存する前提での設計、環境差分の扱いなど、現場でよくある落とし穴をあらかじめ回避することを目的としています。共通プレイブックに記載されているチェックリストに加え、ここでは kintone 固有の観点を補足します。

## 1. イベントハンドラの原則

- **event オブジェクトを壊さない** – kintone が渡す `event` オブジェクトは読み取り専用と考え、`event.record` 以外のプロパティを書き換えないようにします。特に配列やオブジェクトを代入してすげ替えるのではなく、必要なフィールドだけを更新してください。
- **必ず event を return する** – ハンドラの最後に `return event;` を忘れないでください。非同期処理を行う場合は `async` 関数として `await` 後に `return event;` を返します。返さない場合、他のカスタマイズや標準動作に悪影響を及ぼします。
- **同一イベントが複数回走ることを想定する** – 他のカスタマイズやプラグインが同じイベントに登録されている場合や、kintone の仕様変更によりイベントが複数回発火する場合に備えます。同じ処理が繰り返し実行されても副作用が増えないように（冪等性）設計します。
- **非同期処理を適切に扱う** – REST API 呼び出しなどの非同期処理を行う場合、`async/await` を用いてエラーを捕捉します。失敗した場合はエラーメッセージをユーザーに伝えるか、処理を中断してイベントを返します。

### イベントハンドラの実装例

#### ✅ 良い例: 基本的なイベントハンドラ

```javascript
kintone.events.on('app.record.create.show', (event) => {
  // 条件: レコード作成画面が表示された時
  // 処理: フィールドの値を設定
  
  event.record.field.value = { value: 'デフォルト値' };
  
  // 必ず event を返す
  return event;
});
```

#### ✅ 良い例: 非同期処理を含むイベントハンドラ

```javascript
kintone.events.on('app.record.create.show', async (event) => {
  try {
    // 条件: 非同期処理が必要な場合
    // 処理: REST APIを呼び出してデータを取得
    
    const response = await kintone.api('/k/v1/records', 'GET', {
      app: kintone.app.getId(),
      query: 'order by $id desc limit 1'
    });
    
    if (response.records.length > 0) {
      const lastRecord = response.records[0];
      event.record.field.value = { value: lastRecord.field.value };
    }
    
    // 必ず event を返す
    return event;
  } catch (error) {
    // エラーハンドリング: エラーを捕捉してユーザーに通知
    console.error('データ取得エラー:', error);
    event.error = 'データの取得に失敗しました。しばらく待ってから再試行してください。';
    return event;
  }
});
```

#### ✅ 良い例: 冪等性を考慮した実装

```javascript
kintone.events.on('app.record.create.show', (event) => {
  // 条件: DOM要素を追加する場合
  // 処理: 既に存在しないか確認してから追加（冪等性を保証）
  
  const targetElement = document.querySelector('#custom-button');
  if (!targetElement) {
    // 存在しない場合のみ追加
    const button = document.createElement('button');
    button.id = 'custom-button';
    button.textContent = 'カスタムボタン';
    document.querySelector('.recordlist-gaia').appendChild(button);
  }
  
  return event;
});
```

#### ❌ 悪い例: return文がない

```javascript
// ❌ 悪い例: return文がない
kintone.events.on('app.record.create.show', (event) => {
  event.record.field.value = { value: 'デフォルト値' };
  // return event; がない - これは間違い
});
```

#### ❌ 悪い例: eventオブジェクトを壊している

```javascript
// ❌ 悪い例: eventオブジェクトをすげ替えている
kintone.events.on('app.record.create.show', (event) => {
  // event.record を新しいオブジェクトで置き換えている - これは間違い
  event.record = {
    field: {
      value: { value: 'デフォルト値' }
    }
  };
  return event;
});
```

#### ❌ 悪い例: エラーハンドリングがない非同期処理

```javascript
// ❌ 悪い例: エラーハンドリングがない
kintone.events.on('app.record.create.show', async (event) => {
  // try-catchがない - エラーが発生すると処理が中断される
  const response = await kintone.api('/k/v1/records', 'GET', {
    app: kintone.app.getId()
  });
  event.record.field.value = { value: response.records[0].field.value };
  return event;
});
```

## 2. 競合を前提とした設計

自分以外の開発者やパートナー企業が同じアプリにカスタマイズやプラグインを導入している場合があるため、**第三者のコードが存在する前提**で実装します。

- **Isolation (孤立化)** – DOM 操作やフィールド操作は必要最小限に留め、他カスタマイズと干渉しないようにします。グローバル名前空間を汚染せず、関数や変数はモジュールスコープ内に閉じ込めます。
- **Idempotent (冪等性)** – 同じ処理が複数回呼ばれても結果が壊れないようにします。例えば DOM 要素を追加する場合は既に存在しないか判定してから挿入します。
- **Fail-safe (フェイルセーフ)** – 予期せぬエラーや前提が崩れた場合は、安全に処理を中断するか、何もしないままイベントを返します。例外を握りつぶすのではなく、ユーザーにわかりやすいメッセージを表示するかログに残します。

## 3. 環境差分の扱い

開発環境、検証環境、本番環境など複数の環境に同じカスタマイズをデプロイする場合、環境固有の設定値（サブドメインやアプリ ID など）をコードにハードコードしないようにします。

- 設定値は `.env` や別ファイルにまとめ、**環境変数**として管理します。`docs/ai/env/env.schema.md` にキーと意味、適用環境を定義してください。
- 開発用のプレビューサブドメインやテストアプリ ID をコードに残したまま本番にデプロイしないように、`env.example` を更新し、開発者に必要な設定を共有します。

## 4. レコード更新の選択と注意点

kintone のレコードを更新する方法としては、フロントエンド側から `kintone.app.record.set()` を用いて画面の値を変える方法と、REST API を用いてバックエンドでレコードを更新する方法があります。それぞれの違いと注意点を理解し、適切な手段を選択してください。

- **画面を更新したい場合** – ユーザーが入力中の画面に反映したい場合は `kintone.app.record.set()` を使用します。更新時には `value` の型やプロパティ名が正しいか（特にテーブル形式の場合）を確認してください。
- **データのみ更新したい場合** – 一括更新や非表示での更新など、画面に反映する必要がない場合は REST API (`kintone.api()` または `Kintone REST API Client`) を使用します。保存タイミングやバリデーションに注意して、エラー時のロールバックも検討します。
- **submit 系イベントとの組み合わせ** – 保存処理（`app.record.create.submit` や `app.record.edit.submit` など）と併用する際は、イベントの前後関係と `event` の戻り値に注意し、保存を中断する場合は `event.error` にメッセージを設定してください。

### submit系イベントの実装例

#### ✅ 良い例: バリデーションを含むsubmitイベント

```javascript
kintone.events.on('app.record.create.submit', (event) => {
  // 条件: レコード作成時の保存処理
  // 処理: バリデーションを実行
  
  const fieldValue = event.record.field.value;
  
  // 条件: 必須項目が空の場合
  if (!fieldValue || fieldValue.value === '') {
    // エラーハンドリング: 保存を中断してエラーメッセージを表示
    event.error = '必須項目が入力されていません。';
    return event;
  }
  
  // バリデーション通過
  return event;
});
```

#### ❌ 悪い例: エラーメッセージを設定していない

```javascript
// ❌ 悪い例: エラーメッセージを設定せずにreturnしている
kintone.events.on('app.record.create.submit', (event) => {
  const fieldValue = event.record.field.value;
  if (!fieldValue || fieldValue.value === '') {
    // event.error を設定していない - ユーザーにエラーが伝わらない
    return event;
  }
  return event;
});
```

## 5. ロギングとユーザーフィードバック

開発中は `console.log()` でデバッグすることがありますが、運用環境では機密情報や長大なログを出力しないように注意してください。また、ユーザーが次に取るべき行動がわかるよう、エラーメッセージやロード中表示を工夫します。

- エラーを捕捉したら日本語で分かりやすく表示し、問い合わせ先や再試行方法を案内します。
- 機密情報（API キーやトークン）は絶対にログ出力しないように、`catch` ブロック内でメッセージを置き換えます。
- 認証エラーや権限不足の場合、ユーザーに想定される権限設定や環境差分を知らせる文言を用意します。

## 6. まとめ

このプレイブックは、kintone のカスタマイズに携わる開発者がイベントハンドラの基本を守りつつ、第三者との競合や環境差分に配慮して実装できるようにすることを目的としています。共通プレイブックと合わせて活用し、プロジェクトの特性に応じて適宜更新してください。

## 関連ドキュメント

- [共通プレイブック](../../40_playbook.md) - ドメインを問わず共通のチェックリスト
- [憲法](../../10_constitution.md) - 共通で守るべき絶対ルール
- [ワークフロー](../../30_workflow.md) - 実装からリリースまでの流れ
- [トラブルシューティング](../../60_troubleshooting.md) - kintoneカスタマイズ関連の問題と解決方法
- [環境変数管理](../../env/00_env_overview.md) - 環境差分の管理方法