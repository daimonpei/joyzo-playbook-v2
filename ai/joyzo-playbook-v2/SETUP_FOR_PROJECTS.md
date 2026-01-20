# 各プロジェクトでのセットアップ手順

このドキュメントは、各プロジェクトのリポジトリにこのプレイブックを追加する際の手順です。

## 前提条件

- Gitがインストールされていること
- このプレイブックリポジトリへのアクセス権があること

## セットアップ手順

### ステップ1: サブモジュールとして追加

各プロジェクトのリポジトリで実行:

```bash
# プロジェクトのルートディレクトリで実行
git submodule add https://github.com/your-org/joyzo-playbook-v2.git docs/playbook
```

### ステップ2: 参照ファイルを作成

各プロジェクトの`docs/playbook-reference.md`を作成:

```markdown
# プレイブック参照

このプロジェクトでは、共有プレイブックを使用しています。

## プレイブックの場所

- ローカル: `docs/playbook/`
- リモート: https://github.com/your-org/joyzo-playbook-v2

## 使用方法

1. **AI向け**: `docs/playbook/AI_START_HERE.md` を参照
2. **クイックリファレンス**: `docs/playbook/docs/ai/QUICK_REFERENCE.md` を読み込む

## プレイブックの更新

```bash
cd docs/playbook
git pull origin main
cd ../..
git add docs/playbook
git commit -m "chore: update playbook"
```
```

### ステップ3: `.cursorrules`を作成

各プロジェクトの`.cursorrules`を作成:

```
# プレイブックの参照

このプロジェクトでは、共有プレイブックを使用しています。

プレイブックの場所: `docs/playbook/`

使用方法:
1. `docs/playbook/AI_START_HERE.md` を参照
2. `docs/playbook/docs/ai/QUICK_REFERENCE.md` を読み込む

注意: 全ドキュメントを読み込む必要はありません。
クイックリファレンスで必要と判断した場合のみ、詳細ドキュメントを読み込んでください。
```

### ステップ4: READMEに追記

各プロジェクトのREADMEに以下を追記:

```markdown
## プレイブック

このプロジェクトでは、共有プレイブックを使用しています。

詳細は `docs/playbook-reference.md` を参照してください。
```

### ステップ5: コミット

```bash
git add docs/playbook docs/playbook-reference.md .cursorrules
git commit -m "chore: add playbook submodule"
git push
```

## 新規メンバー向けのセットアップ

リポジトリをクローンした後、サブモジュールを初期化:

```bash
git clone https://github.com/your-org/your-project.git
cd your-project
git submodule update --init --recursive
```

## プレイブックの更新

### 手動更新

```bash
cd docs/playbook
git pull origin main
cd ../..
git add docs/playbook
git commit -m "chore: update playbook"
git push
```

### 自動更新（CI/CD）

GitHub ActionsなどのCI/CDで自動更新を設定する場合は、`docs/ai/DEPLOYMENT_GUIDE.md`を参照してください。

## トラブルシューティング

### サブモジュールが空の場合

```bash
git submodule update --init --recursive
```

### サブモジュールのバージョンを固定したい場合

```bash
cd docs/playbook
git checkout v1.0.0  # 特定のタグやブランチを指定
cd ../..
git add docs/playbook
git commit -m "chore: pin playbook to v1.0.0"
```

### サブモジュールを削除したい場合

```bash
git submodule deinit -f docs/playbook
git rm -f docs/playbook
rm -rf .git/modules/docs/playbook
```

## まとめ

このセットアップにより、各プロジェクトでプレイブックを効率的に管理・共有できます。

- ✅ 一箇所で管理し、各プロジェクトから参照可能
- ✅ バージョン管理が明確
- ✅ 更新が容易
- ✅ 各プロジェクトのリポジトリが軽量
