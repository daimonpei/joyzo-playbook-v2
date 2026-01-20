# env schema

| Key | Type | Required | Envs | Example | Description |
| --- | --- | --- | --- | --- | --- |
| APP_ENV | string | yes | all | dev | 実行環境名 (dev/stg/prod など) |
| KINTONE_DOMAIN | string | yes | all | example.cybozu.com | kintone のサブドメイン。環境ごとに異なる場合はここで指定 |
| PLUGIN_VERSION | string | no | prod/stg | 1.0.0 | プラグインのバージョンを明示する用途で利用可能 |
| API_TOKEN | string | no | prod | ------------- | 外部 API を使用する場合のトークン。機密情報のため共有しない |

必要に応じてこの表に新しいキーを追加し、`Required` や `Envs` 列で適用範囲を明示してください。CI などでこのスキーマを検証することで、環境変数の設定漏れを防げます。