# Playbook使用ガイド - AI向け最適化

このドキュメントは、生成AIがこのplaybookを効率的に使用するためのガイドです。

## 問題: ドキュメント量の課題

現在のplaybookは約2,369行、約100KBのドキュメントがあります。プロジェクトごとに毎回すべてを読み込むのは非効率です。

## 解決策: 階層的な読み込み戦略

### レベル1: クイックリファレンス（必須）

**ファイル**: `QUICK_REFERENCE.md`  
**サイズ**: 約2,000文字（約500トークン）  
**用途**: すべてのプロジェクトで最初に読み込む

**内容**:
- 憲法の要約
- 方向性の要約
- 対象ドメインのプレイブック要約
- 基本的なチェックリスト

### レベル2: ドメイン別プレイブック（必要に応じて）

**ファイル**: `domains/<domain>/40_playbook.md`  
**サイズ**: 約200-300行  
**用途**: 実装時に詳細が必要な場合

**読み込むタイミング**:
- 実装を開始する時
- 具体的な実装例が必要な時
- 技術的な詳細を確認する時

### レベル3: 詳細ガイド（必要に応じて）

**ファイル**: `domains/<domain>/50_*.md` など  
**サイズ**: 約200-400行  
**用途**: 特定の技術やライブラリについて深く理解する必要がある場合

**読み込むタイミング**:
- JPCの詳細な使い方を確認する時
- 特定のライブラリの実装方法を確認する時

### レベル4: トラブルシューティング（問題発生時）

**ファイル**: `60_troubleshooting.md`  
**サイズ**: 約400行  
**用途**: 問題が発生した時のみ

**読み込むタイミング**:
- エラーが発生した時
- 期待通りに動作しない時
- よくある問題に遭遇した時

## 推奨される読み込みパターン

### パターン1: 新規プロジェクト開始時

```
1. QUICK_REFERENCE.md（必須）
2. 対象ドメインの40_playbook.md（必要に応じて）
```

**推定トークン数**: 約1,000-2,000トークン

### パターン2: 実装中

```
1. QUICK_REFERENCE.md（必須）
2. 対象ドメインの40_playbook.md（必須）
3. 特定技術のガイド（必要に応じて）
```

**推定トークン数**: 約2,000-4,000トークン

### パターン3: 問題発生時

```
1. QUICK_REFERENCE.md（必須）
2. 60_troubleshooting.md（必須）
3. 関連するドメイン別プレイブック（必要に応じて）
```

**推定トークン数**: 約2,500-4,500トークン

## メタデータの活用

各ドキュメントのYAMLフロントマターを活用して、必要なドキュメントを選択できます。

### 例: kintoneプラグイン開発の場合

```yaml
# 40_playbook.mdのメタデータから
prerequisites:
  - docs/ai/10_constitution.md
  - docs/ai/40_playbook.md
domain: kintone-plugin
tags: [kintone, plugin, jpc, typescript]
```

この情報から、以下を判断できます：
- 前提となるドキュメント（憲法、共通プレイブック）
- 対象ドメイン（kintone-plugin）
- 関連タグ（jpcを使用する場合はJPCガイドも必要）

## 効率的な検索戦略

### 1. タグベースの検索

メタデータの`tags`を活用して、関連ドキュメントを検索：

```yaml
# jpcタグを持つドキュメントを検索
tags: [jpc] → 50_jpc_customization.md
```

### 2. ドメインベースの検索

メタデータの`domain`を活用して、対象ドメインのドキュメントを検索：

```yaml
# kintone-pluginドメインのドキュメントを検索
domain: kintone-plugin → 40_playbook.md, 50_jpc_customization.md
```

### 3. 優先順位ベースの読み込み

メタデータの`priority`を活用して、優先順位順に読み込み：

```yaml
priority: 1 → 10_constitution.md（最優先）
priority: 2 → 20_direction.md
priority: 6 → domains/kintone-plugin/40_playbook.md
```

## 実装例: AIアシスタント向けの読み込みロジック

```typescript
// 疑似コード
function loadPlaybook(projectType: string, needs: string[]) {
  const documents = [];
  
  // レベル1: クイックリファレンス（常に必要）
  documents.push('QUICK_REFERENCE.md');
  
  // レベル2: ドメイン別プレイブック（プロジェクトタイプに応じて）
  if (projectType === 'kintone-plugin') {
    documents.push('domains/kintone-plugin/40_playbook.md');
  } else if (projectType === 'kintone-customize') {
    documents.push('domains/kintone-customize/40_playbook.md');
  }
  
  // レベル3: 特定のニーズに応じて
  if (needs.includes('jpc')) {
    documents.push('domains/kintone-plugin/50_jpc_customization.md');
  }
  if (needs.includes('ai-development')) {
    documents.push('25_ai_development.md');
  }
  
  // レベル4: 問題発生時のみ
  if (needs.includes('troubleshooting')) {
    documents.push('60_troubleshooting.md');
  }
  
  return documents;
}
```

## トークン消費の比較

### 全ドキュメントを読み込む場合

- **推定トークン数**: 約25,000-30,000トークン
- **コスト**: 高（毎回全量を読み込む）

### クイックリファレンスのみの場合

- **推定トークン数**: 約500トークン
- **コスト**: 低（必要最小限）
- **カバー率**: 基本ルールとチェックリストの80-90%

### 推奨パターン（クイックリファレンス + ドメイン別プレイブック）

- **推定トークン数**: 約1,500-2,500トークン
- **コスト**: 中（実装に必要な情報をカバー）
- **カバー率**: 実装に必要な情報の95%以上

## まとめ

1. **常に読み込む**: `QUICK_REFERENCE.md`（約500トークン）
2. **必要に応じて読み込む**: ドメイン別プレイブック（約1,000-2,000トークン）
3. **問題発生時のみ**: トラブルシューティングガイド（約2,000トークン）

この戦略により、トークン消費を約1/10に削減しながら、必要な情報をカバーできます。
