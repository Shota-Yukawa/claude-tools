# 設定ガイド - Configuration Guide

## 設定ファイルの一元管理

すべての設定は `.claude/settings.json` に集約されています。

## コード規約Wordファイルの場所を変更する

### パターン1: GitHubリポジトリを変更

`.claude/settings.json` の該当部分を編集:

```json
{
  "codeStandards": {
    "standardsFile": {
      "github": {
        "repo": "your-org/your-standards-repo",
        "path": "path/to/your-standards.docx",
        "branch": "main"
      }
    }
  }
}
```

**確認方法:**
```bash
# アクセス可能か確認
gh api repos/your-org/your-standards-repo/contents/path/to/your-standards.docx
```

### パターン2: ローカルパスを変更

```json
{
  "codeStandards": {
    "standardsFile": {
      "local": {
        "path": "/custom/path/to/coding-standards.docx"
      }
    }
  }
}
```

**確認方法:**
```bash
# ファイルが存在するか確認
ls -la /custom/path/to/coding-standards.docx
```

### パターン3: プロジェクト内に配置

```json
{
  "codeStandards": {
    "standardsFile": {
      "local": {
        "path": "./docs/coding-standards.docx"
      }
    }
  }
}
```

## 設定値の優先順位

### コード規約ファイル取得の優先順位

1. **GitHub** (`codeStandards.standardsFile.github`)
2. **ローカル** (`codeStandards.standardsFile.local`)
3. **ユーザー入力** (上記が失敗した場合)

## 設定オプション詳細

### `allowUncommittedChanges`

未コミット変更がある状態での実行を許可するかどうか。

| 設定値 | 動作 | 用途 |
|-------|------|------|
| `true` (デフォルト) | 警告表示後、自動的に続行 | ローカル開発環境 |
| `false` | ユーザーに確認を求める | CI/CD環境、慎重な運用 |

**使用例:**
```json
{
  "codeStandards": {
    "allowUncommittedChanges": true
  }
}
```

**注意事項:**
- どちらの設定でも、規約チェックの対象は「既にコミット済みのコード」のみ
- 未コミット変更は常に処理対象外
- 規約修正のコミットは未コミット変更とは分離される

---

## よくある設定例

### 例1: 社内標準設定（ローカル開発）

```json
{
  "codeStandards": {
    "defaultTargetBranch": "develop",
    "standardsFile": {
      "github": {
        "repo": "company/coding-standards",
        "path": "standards/v2.0/coding-standards.docx",
        "branch": "latest"
      },
      "local": {
        "path": "~/.company-standards/coding-standards.docx"
      }
    },
    "allowUncommittedChanges": true,
    "autoFixSafeViolations": true,
    "skipUserConfirmationForTypos": true,
    "autoPush": true,
    "autoCreatePR": true
  },
  "github": {
    "defaultReviewer": ["tech-lead", "senior-dev"],
    "defaultLabels": ["code-standards", "auto-generated"]
  },
  "hooks": {
    "preCommit": {
      "enabled": true,
      "command": "/standards-check-only --summary"
    }
  }
}
```

### 例2: 個人開発者向け設定

```json
{
  "codeStandards": {
    "defaultTargetBranch": "main",
    "standardsFile": {
      "local": {
        "path": "./coding-standards.docx"
      }
    },
    "autoFixSafeViolations": true,
    "skipUserConfirmationForTypos": false,
    "autoPush": false,
    "autoCreatePR": false
  },
  "hooks": {
    "preCommit": {
      "enabled": false
    }
  }
}
```

### 例3: CI/CD専用設定

```json
{
  "codeStandards": {
    "defaultTargetBranch": "main",
    "standardsFile": {
      "github": {
        "repo": "company/coding-standards",
        "path": "standards/coding-standards.docx",
        "branch": "main"
      }
    },
    "allowUncommittedChanges": false,
    "checkOnly": {
      "defaultFormat": "json",
      "exitOnViolation": true
    }
  }
}
```

**特徴:**
- `allowUncommittedChanges: false` でクリーンな状態を強制
- CI/CD環境では未コミット変更があること自体が異常なので、厳格にチェック

## 環境別設定の管理

### 開発環境と本番環境で設定を分ける

#### オプション1: 環境変数を使用

```json
{
  "codeStandards": {
    "standardsFile": {
      "github": {
        "repo": "company/coding-standards",
        "path": "standards/coding-standards.docx",
        "branch": "${STANDARDS_BRANCH:-main}"
      }
    }
  }
}
```

```bash
# 開発環境
export STANDARDS_BRANCH=develop

# 本番環境
export STANDARDS_BRANCH=main
```

#### オプション2: 複数の設定ファイル

```bash
# 開発環境
cp .claude/settings.dev.json .claude/settings.json

# 本番環境
cp .claude/settings.prod.json .claude/settings.json
```

## トラブルシューティング

### 設定が反映されない

1. JSONの構文が正しいか確認
   ```bash
   # JSONの検証
   cat .claude/settings.json | jq .
   ```

2. パスが正しいか確認
   ```bash
   # GitHubのパス確認
   gh api repos/company/coding-standards/contents/standards/coding-standards.docx

   # ローカルのパス確認
   ls -la ~/.company-standards/coding-standards.docx
   ```

### 設定ファイルのバリデーション

```bash
# 必須フィールドの確認
cat .claude/settings.json | jq '.codeStandards.standardsFile'
```

## 移行ガイド

### 旧設定からの移行

**旧設定:**
```json
{
  "codeStandards": {
    "standardsRepo": "company/coding-standards",
    "standardsPath": "standards/coding-standards.docx",
    "localStandardsPath": "~/.company-standards/coding-standards.docx"
  }
}
```

**新設定:**
```json
{
  "codeStandards": {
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

## 設定ファイルの場所

| ファイル | 役割 | 優先度 |
|---------|------|--------|
| `.claude/settings.json` | **メイン設定（推奨）** | ⭐ 最優先 |
| `hooks/hooks.json` | フック設定（後方互換性） | 低 |
| `.mcp.json` | MCP設定（未使用） | 使用しない |

## ベストプラクティス

1. **すべての設定は `.claude/settings.json` に記述**
2. **環境変数を活用して柔軟性を確保**
3. **設定変更後は必ずバリデーション**
4. **チーム全体で設定を共有する場合はドキュメント化**
5. **機密情報（トークンなど）は設定ファイルに含めない**
