# Code Standards Enforcer

社内コード規約の自動適用ツール - コード規約違反の検出・修正、タイポ修正、PR作成までを自動化

## 概要

Code Standards Enforcerは、開発完了後のコードに対して、社内のコード規約を自動的に適用し、PRの作成までを効率化するClaude Codeプラグインです。

### 主な機能

- コード規約違反の自動検出と修正
- タイポの自動検出と修正
- 段階的なコミット（規約修正とタイポ修正を分離）
- PR作成の自動化
- タスク管理チケット用のサマリー生成
- CI/CDでの自動チェック

### 設計思想

- **ユーザーの手作業を最小化**: 自動化できる部分は自動化
- **安全性を最優先**: 既存の動作に影響する可能性がある修正は必ず確認
- **判断が必要な作業はユーザーに確認**: 不確実な修正は実行しない

## アーキテクチャ

```
┌─────────────────────────────────────────────────────┐
│ Plugin: code-standards-enforcer                     │
├─────────────────────────────────────────────────────┤
│ ├─ Skills: コード規約の知識ベース                      │
│ ├─ Commands: ユーザー起動のワークフロー                │
│ ├─ Agents: 専門タスク処理                             │
│ ├─ GitHub/File Access: gh CLI/ファイルシステム       │
│ └─ Hooks: 自動化トリガー（オプション）                 │
└─────────────────────────────────────────────────────┘
```

### コンポーネント

| コンポーネント | 役割 | ファイル |
|--------------|------|---------|
| **Skill** | コード規約の定義と知識ベース | `skills/company-coding-standards/SKILL.md` |
| **Agent** | 規約チェック専門エージェント | `agents/standards-checker.md` |
| **Agent** | タイポ修正専門エージェント | `agents/typo-fixer.md` |
| **Command** | メインワークフロー | `commands/enforce-standards.md` |
| **Command** | チェックのみ実行 | `commands/standards-check-only.md` |
| **GitHub CLI** | GitHub操作 (PR作成、API利用) | `gh` コマンド |
| **Hooks** | 自動化トリガー | `hooks/hooks.json` |
| **GHA** | CI/CDでの自動チェック | `.github/workflows/code-standards-check.yml` |

## セットアップ

### 1. 前提条件

- Claude Code がインストール済み
- Git がインストール済み
- GitHub CLI (`gh`) がインストール済み（PR作成機能を使用する場合）
- Node.js 18以上

### 2. プラグインのインストール

#### 方法1: プラグインマーケットプレイスから（推奨）

```bash
# Claude Codeのプラグインマーケットプレイスからインストール
/plugin marketplace add company/claude-plugins
/plugin install code-standards-enforcer@company
```

#### 方法2: ローカルからインストール

```bash
# このリポジトリをクローン
git clone https://github.com/company/code-standards-enforcer.git
cd code-standards-enforcer

# Claude Codeのプラグインディレクトリにリンク
/plugin install ./
```

### 3. GitHub CLIの認証

```bash
# GitHub CLIで認証
gh auth login

# 認証状態を確認
gh auth status
```

### 4. コード規約ファイルの準備

以下のいずれかの方法で規約ファイルを配置:

#### 方法1: GitHubリポジトリに配置（推奨）

```bash
# 規約ファイル専用のリポジトリを作成
# 例: company/coding-standards

# リポジトリ構造:
coding-standards/
└── standards/
    └── coding-standards.docx

# 注: gh CLIでリポジトリにアクセス可能であることを確認
gh api repos/company/coding-standards/contents/standards/coding-standards.docx
```

#### 方法2: ローカルに配置

```bash
# ホームディレクトリに配置
mkdir -p ~/.company-standards
cp /path/to/coding-standards.docx ~/.company-standards/
```

### 5. プロジェクトの設定

プロジェクトのルートディレクトリに `.claude/settings.json` を作成:

```json
{
  "codeStandards": {
    "defaultTargetBranch": "plan",

    "standardsFile": {
      "github": {
        "repo": "company/coding-standards",
        "path": "standards/coding-standards.docx",
        "branch": "main"
      },
      "local": {
        "path": "~/.company-standards/coding-standards.docx"
      }
    }
  }
}
```

**重要**: すべての設定は `.claude/settings.json` に集約されています。
このファイルを編集するだけで、コード規約ファイルの場所やその他の動作を変更できます。

## 使用方法

### 基本的な使用フロー

#### 1. 開発完了後、コミット

```bash
# 通常通り開発を進める
# 実装が完了したら、すべての変更をコミット
git add .
git commit -m "feat: implement new feature"
```

#### 2. コード規約を適用してPRを作成

```bash
# Claude Codeで以下のコマンドを実行
/enforce-standards
```

このコマンドは以下を自動実行します:

1. マージ先ブランチの確認
2. コード規約ファイルの取得
3. 差分の取得と分析
4. 規約違反の検出と修正（自動 + ユーザー確認）
5. コミット（規約修正）
6. タイポの検出と修正
7. コミット（タイポ修正）
8. リモートへのプッシュ
9. PR作成
10. 修正内容のサマリー生成

#### 3. サマリーをタスクチケットに記載

コマンド実行後、生成されたサマリーをコピーしてタスク管理チケットに貼り付けます。

### コマンド一覧

#### `/enforce-standards`

コード規約を適用し、PRを作成するメインワークフロー

```bash
# 基本的な使用方法
/enforce-standards

# マージ先ブランチを指定
/enforce-standards --base develop
```

**実行内容:**
- 規約違反の検出と修正
- タイポの検出と修正
- コミット作成（2件: 規約修正、タイポ修正）
- プッシュ
- PR作成
- サマリー生成

#### `/standards-check-only`

規約チェックのみを実行（修正なし）

```bash
# 基本的な使用方法
/standards-check-only

# サマリーのみ表示
/standards-check-only --summary

# JSON形式で出力（CI/CD用）
/standards-check-only --json
```

**用途:**
- 開発中の規約確認
- pre-commitフックでの警告
- CI/CDでの自動チェック

## 設定

### プロジェクト設定（.claude/settings.json）

**すべての設定はこのファイルに集約されています。**

```json
{
  "codeStandards": {
    // マージ先ブランチ（デフォルト）
    "defaultTargetBranch": "plan",

    // ⭐ コード規約Wordファイルの場所（一元管理）
    "standardsFile": {
      "github": {
        "repo": "company/coding-standards",      // GitHubリポジトリ
        "path": "standards/coding-standards.docx", // ファイルパス
        "branch": "main"                          // ブランチ
      },
      "local": {
        "path": "~/.company-standards/coding-standards.docx" // ローカルパス
      }
    },

    // 実行時の動作設定
    "allowUncommittedChanges": true,  // 未コミット変更があっても続行

    // 自動修正の設定
    "autoFixSafeViolations": true,
    "skipUserConfirmationForTypos": true,

    // PR作成の設定
    "autoPush": false,
    "autoCreatePR": true,
    "prTemplate": "default",

    // チェックのみの設定
    "checkOnly": {
      "defaultFormat": "detailed",
      "showAutoFixableOnly": false,
      "exitOnViolation": true
    },

    // 除外パターン
    "excludePatterns": [
      "**/node_modules/**",
      "**/vendor/**",
      "**/dist/**",
      "**/build/**",
      "**/target/**",
      "**/*.min.*",
      "**/*.generated.*",
      "**/*_pb.*",
      "**/*.bundle.*"
    ]
  },

  "github": {
    "defaultReviewer": [],
    "defaultLabels": ["code-standards"],
    "prBodyTemplate": "default"
  },

  // フック設定もここに統合
  "hooks": {
    "preCommit": {
      "enabled": false,
      "command": "/standards-check-only --summary"
    },
    "postCommit": {
      "enabled": false,
      "command": "echo 'コミット完了。/enforce-standardsでPRを作成できます。'"
    }
  }
}
```

### 設定オプションの説明

#### `allowUncommittedChanges` (デフォルト: `true`)

未コミット・未ステージの変更がある状態で `/enforce-standards` を実行した際の動作を制御します。

- **`true`**: 警告を表示して自動的に続行
  - ローカル環境での開発値やテスト用の変更を保持したまま実行可能
  - 既にコミット済みのコードのみが規約チェックの対象

- **`false`**: ユーザーに確認を求める
  - より慎重な運用が可能
  - 未コミット変更の存在を明示的に確認

**推奨設定**: ローカル開発環境では `true`、CI/CD環境では `false`

---

### 設定変更時の注意

コード規約Wordファイルの場所を変更する場合、`.claude/settings.json` の `standardsFile` セクションのみを編集してください。
他のファイル（コマンドファイルなど）を変更する必要はありません。

### Hooks設定

**注意**: Hooks設定は `.claude/settings.json` に統合されました。
`hooks/hooks.json` は後方互換性のために残していますが、新しい設定は `.claude/settings.json` の `hooks` セクションを使用してください。

**Hooksを有効化する場合:**

`.claude/settings.json` を編集:
```json
{
  "hooks": {
    "preCommit": {
      "enabled": true,
      "command": "/standards-check-only --summary"
    }
  }
}
```

## CI/CDでの使用

### GitHub Actions

プロジェクトに `.github/workflows/code-standards-check.yml` を配置することで、PR作成時に自動でコード規約チェックが実行されます。

#### 必要なシークレット

GitHubリポジトリのSettings > Secrets and variablesで以下を設定:

- `ANTHROPIC_API_KEY`: Claude Code APIキー

#### ワークフローの動作

1. PRが作成・更新されたときに自動実行
2. ベースブランチとの差分を取得
3. コード規約をチェック
4. 違反が見つかった場合:
   - PRにコメントで通知
   - 詳細レポートをArtifactsにアップロード
   - チェックを失敗させる
5. 違反がない場合:
   - PRにコメントで成功を通知
   - チェックを成功させる

## ワークフロー詳細

### 1. マージ先ブランチの確認

設定ファイルに `defaultTargetBranch` が指定されている場合はそれを使用。
指定されていない場合は、ユーザーに確認します。

```
📋 マージ先ブランチを教えてください

例: plan, develop, main

マージ先ブランチ名:
>
```

### 2. コード規約の取得

以下の優先順位で規約ファイルを取得:

1. GitHubリポジトリから
2. ローカルパスから
3. ユーザーに確認

### 3. 規約違反の検出と修正

`@standards-checker` エージェントが差分コードを分析し、規約違反を検出します。

**自動修正可能な項目:**
- インデント
- トレーリングスペース
- 改行コード
- 依存関係インポート文の順序

**ユーザー確認が必要な項目:**
- 条件式の変更
- 変数名の変更
- 関数のシグネチャ変更

### 4. タイポの検出と修正

`@typo-fixer` エージェントがコメント、文字列リテラル、変数名のタイポを検出します。

**修正対象:**
- 明白なタイポ（例: `recieve` → `receive`）
- コメント内のスペルミス
- ユーザー向けメッセージのタイポ

**修正対象外:**
- 専門用語・技術用語
- 外部ライブラリの名前
- 意図的な短縮形

### 5. PR作成

以下の情報を含むPRを自動作成:

- **タイトル**: ブランチ名から生成
- **本文**:
  - 変更内容の概要
  - 主な変更点
  - コード規約対応の詳細
  - テストチェックリスト

### 6. サマリー生成

タスク管理チケット用の簡潔なサマリーを生成:

```
【対応内容】
・新機能の実装
・既存機能の改善

【品質対応】
・コード規約違反修正 5件
・タイポ修正 3件

【PR】
https://github.com/company/repo/pull/123
```

## トラブルシューティング

### 規約ファイルが見つからない

```
⚠️ コード規約ファイルが見つかりません
```

**対処方法:**
1. GitHubリポジトリが存在するか確認
2. ローカルパスが正しいか確認
3. `.claude/settings.json` の設定を確認

### Git関連のエラー

```
❌ ベースブランチが見つかりません
```

**対処方法:**
```bash
# リモートブランチを取得
git fetch origin

# ブランチの存在を確認
git branch -r
```

### PR作成に失敗

```
❌ PRの作成に失敗しました
```

**対処方法:**
```bash
# GitHub CLIの認証を確認
gh auth status

# 再認証
gh auth login
```

### GitHub Actionsでのエラー

**GitHub CLIの認証が必要:**

ワークフロー内で `gh` コマンドを使用する場合、GitHub Actionsのデフォルトトークンを使用するか、Personal Access Tokenを設定してください。

```yaml
env:
  GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

## ベストプラクティス

### 1. 段階的な導入

最初は `/standards-check-only` で規約違反を確認し、チームで修正方針を合意してから `/enforce-standards` を使用することをお勧めします。

### 2. Hooksは慎重に有効化

pre-commitフックは開発フローを阻害する可能性があるため、チームの成熟度に応じて有効化してください。

### 3. 規約ファイルの更新

コード規約は定期的に見直し、プロジェクトの実態に合わせて更新してください。

### 4. CI/CDでの必須化

GitHub Actionsでのチェックを必須化することで、規約違反のあるコードがマージされるのを防げます。

## FAQ

### Q: 既存のコードも修正されますか？

A: いいえ。このツールはマージ先ブランチとの差分のみを対象とするため、既存コードには手を加えません。

### Q: 修正を元に戻すことはできますか？

A: はい。コミットは段階的に作成されるため、`git revert` で簡単に元に戻せます。

### Q: どのプログラミング言語に対応していますか？

A: コード規約ファイルで定義されている言語すべてに対応します。言語固有の規約は規約ファイルで定義してください。

### Q: タイポ修正が不要な場合は？

A: `.claude/settings.json` で `skipUserConfirmationForTypos: false` に設定することで、タイポ修正の確認を有効化できます。

### Q: CI/CDでのチェックを無効化できますか？

A: はい。`.github/workflows/code-standards-check.yml` を削除するか、特定のブランチを除外設定に追加してください。

## ライセンス

MIT License

## コントリビューション

バグ報告や機能要望は、GitHubのIssuesで受け付けています。

## サポート

問題が発生した場合は、以下を確認してください:

1. [ドキュメント](./README.md)
2. [GitHub Issues](https://github.com/company/code-standards-enforcer/issues)
3. 社内のSlackチャンネル: #code-standards-enforcer

## バージョン履歴

### v1.0.0 (2025-11-01)

初回リリース

- コード規約の自動適用
- タイポの自動修正
- PR作成の自動化
- CI/CDでの自動チェック

## 謝辞

このツールは、Anthropic Claude CodeとGitHub CLIを活用して構築されています。
