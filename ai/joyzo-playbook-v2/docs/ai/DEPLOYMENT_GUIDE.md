# プレイブックの配置・管理ガイド

このドキュメントでは、このプレイブックを各プロジェクトで効率的に管理・共有する方法を提案します。

## 問題点

### 従来の方法（各プロジェクトにコピー）の問題

- **メンテナンス性が低い**: 複数のプロジェクトにコピーすると、更新が大変
- **同期が困難**: 各プロジェクトで異なるバージョンが存在する可能性
- **重複**: 同じドキュメントが複数のリポジトリに存在

## 推奨される管理方法

### 方法1: Git Submodule（推奨）

各プロジェクトのリポジトリに、このプレイブックリポジトリをサブモジュールとして追加します。

#### メリット
- 一箇所で管理し、各プロジェクトから参照可能
- バージョン管理が可能（各プロジェクトで異なるバージョンを参照可能）
- 更新が容易（サブモジュールを更新するだけ）

#### デメリット
- サブモジュールの概念を理解する必要がある
- 初回セットアップが少し複雑

#### 実装手順

**1. プレイブックリポジトリをサブモジュールとして追加**

```bash
# 各プロジェクトのリポジトリで実行
git submodule add https://github.com/your-org/joyzo-playbook-v2.git docs/playbook
```

**2. 各プロジェクトでの参照**

各プロジェクトのREADMEや`.cursorrules`に以下を追加：

```markdown
## プレイブックの参照

このプロジェクトでは、共有プレイブックを使用しています。

プレイブックの場所: `docs/playbook/`

使用方法:
1. `docs/playbook/AI_START_HERE.md` を参照
2. `docs/playbook/docs/ai/QUICK_REFERENCE.md` を読み込む
```

**3. プレイブックの更新**

```bash
# 各プロジェクトで実行
cd docs/playbook
git pull origin main
cd ../..
git add docs/playbook
git commit -m "chore: update playbook submodule"
```

**4. 新規メンバー向けの初期化**

```bash
# リポジトリをクローンした後
git submodule update --init --recursive
```

#### `.gitmodules`の例

```
[submodule "docs/playbook"]
    path = docs/playbook
    url = https://github.com/your-org/joyzo-playbook-v2.git
    branch = main
```

### 方法2: 独立リポジトリ + 軽量な参照ファイル（推奨）

各プロジェクトには軽量な参照ファイルのみを配置し、実際のプレイブックは独立したリポジトリで管理します。

#### メリット
- 各プロジェクトのリポジトリが軽量
- プレイブックの更新が即座に反映される
- サブモジュールの複雑さを回避

#### デメリット
- 外部リポジトリへの依存
- オフライン環境では参照できない可能性

#### 実装手順

**1. 各プロジェクトに参照ファイルを配置**

各プロジェクトの`docs/playbook-reference.md`:

```markdown
# プレイブック参照

このプロジェクトでは、共有プレイブックを使用しています。

## プレイブックの場所

- リポジトリ: https://github.com/your-org/joyzo-playbook-v2
- ブランチ: main
- パス: `docs/ai/`

## 使用方法

1. **AI向け**: `AI_START_HERE.md` を参照
   - URL: https://github.com/your-org/joyzo-playbook-v2/blob/main/AI_START_HERE.md

2. **クイックリファレンス**: `docs/ai/QUICK_REFERENCE.md` を読み込む
   - URL: https://github.com/your-org/joyzo-playbook-v2/blob/main/docs/ai/QUICK_REFERENCE.md

3. **詳細ドキュメント**: 必要に応じて各ドキュメントを参照

## ローカル開発時

ローカルでプレイブックをクローンする場合:

```bash
git clone https://github.com/your-org/joyzo-playbook-v2.git ../playbook
```

その後、相対パスで参照:
- `../playbook/AI_START_HERE.md`
- `../playbook/docs/ai/QUICK_REFERENCE.md`
```

**2. `.cursorrules`の設定**

各プロジェクトの`.cursorrules`:

```
# プレイブックの参照

このプロジェクトでは、共有プレイブックを使用しています。

プレイブックの場所: https://github.com/your-org/joyzo-playbook-v2

使用方法:
1. `AI_START_HERE.md` を参照
2. `docs/ai/QUICK_REFERENCE.md` を読み込む

ローカル開発時は、`../playbook/` を参照してください。
```

### 方法3: npmパッケージ化

プレイブックをnpmパッケージとして公開し、各プロジェクトでインストールします。

#### メリット
- バージョン管理が明確
- 依存関係の管理が容易
- CI/CDでの自動更新が可能

#### デメリット
- npmパッケージの公開・管理が必要
- ドキュメントをパッケージ化するのは一般的でない

#### 実装手順

**1. `package.json`の作成**

```json
{
  "name": "@your-org/joyzo-playbook",
  "version": "1.0.0",
  "description": "Joyzo AI開発用Playbook",
  "main": "docs/ai/QUICK_REFERENCE.md",
  "files": [
    "docs/",
    "AI_START_HERE.md",
    "README.md"
  ],
  "repository": {
    "type": "git",
    "url": "https://github.com/your-org/joyzo-playbook-v2.git"
  }
}
```

**2. 各プロジェクトでのインストール**

```bash
npm install --save-dev @your-org/joyzo-playbook
```

**3. 参照方法**

```markdown
プレイブックの場所: `node_modules/@your-org/joyzo-playbook/`
```

### 方法4: シンボリックリンク（ローカル開発向け）

各プロジェクトにシンボリックリンクを作成し、共通のプレイブックを参照します。

#### メリット
- ローカル開発時に便利
- 即座に更新が反映される

#### デメリット
- Gitで管理できない（`.gitignore`に追加が必要）
- チーム全体での共有が困難

#### 実装手順

```bash
# 各プロジェクトで実行
ln -s /path/to/joyzo-playbook-v2 docs/playbook
```

`.gitignore`に追加:

```
docs/playbook
```

## 推奨される組み合わせ

### 本番環境: Git Submodule

- 各プロジェクトのリポジトリにサブモジュールとして追加
- バージョン管理が明確
- CI/CDでの自動更新が可能

### ローカル開発: シンボリックリンク + 独立リポジトリ

- ローカルではシンボリックリンクを使用
- プレイブックの更新が即座に反映される
- 開発効率が向上

## 実装例: Git Submodule + 参照ファイル

### 1. 各プロジェクトの構造

```
project-root/
├── docs/
│   └── playbook/          # Git Submodule
│       ├── AI_START_HERE.md
│       └── docs/
│           └── ai/
│               └── QUICK_REFERENCE.md
├── docs/
│   └── playbook-reference.md  # 軽量な参照ファイル
└── .cursorrules            # Cursor向けの設定
```

### 2. `docs/playbook-reference.md`の内容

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

### 3. `.cursorrules`の内容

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

## CI/CDでの自動更新

### GitHub Actionsの例

```yaml
name: Update Playbook

on:
  schedule:
    - cron: '0 0 * * 1'  # 毎週月曜日
  workflow_dispatch:

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
        with:
          submodules: recursive
      
      - name: Update submodule
        run: |
          cd docs/playbook
          git pull origin main
          cd ../..
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add docs/playbook
          git commit -m "chore: update playbook submodule" || exit 0
          git push
```

## バージョン管理戦略

### タグベースのバージョン管理

プレイブックリポジトリでタグを作成:

```bash
git tag -a v1.0.0 -m "Initial release"
git push origin v1.0.0
```

各プロジェクトで特定のバージョンを参照:

```bash
cd docs/playbook
git checkout v1.0.0
cd ../..
git add docs/playbook
git commit -m "chore: pin playbook to v1.0.0"
```

### ブランチベースの管理

- `main`: 最新の安定版
- `develop`: 開発版
- `v1.x`: メジャーバージョンごとのブランチ

各プロジェクトで適切なブランチを参照:

```bash
cd docs/playbook
git checkout main  # または v1.x
```

## まとめ

### 推奨される方法

1. **Git Submodule** - 本番環境での管理
2. **軽量な参照ファイル** - 各プロジェクトでの説明
3. **CI/CDでの自動更新** - 定期的な更新の自動化

### メリット

- ✅ 一箇所で管理し、各プロジェクトから参照可能
- ✅ バージョン管理が明確
- ✅ 更新が容易
- ✅ 各プロジェクトのリポジトリが軽量

### 注意点

- サブモジュールの概念を理解する必要がある
- 新規メンバー向けのセットアップ手順を用意する
- CI/CDでの自動更新を検討する
