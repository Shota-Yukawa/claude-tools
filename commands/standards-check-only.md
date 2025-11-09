---
allowed-tools: Read, Bash(git:status), Bash(git:diff), Bash(git:rev-parse), Bash(git:log), Bash(git:fetch), Bash(gh:*), Bash(cat:*), Bash(ls:*), Bash(eval:*), Bash(echo:*), Bash(base64:*), Bash(jq:*), Task
argument-hint: [マージ先ブランチ名]
description: コード規約違反をチェックのみ（修正なし）。レポートを出力します。
model: Claude Sonnet 4.5
---

# 規約チェックのみ（修正なし）

このコマンドは、差分コードをコード規約に照らし合わせてチェックし、違反箇所をレポートします。
**自動修正は行いません。**

## 用途

1. **pre-commitフックでの警告表示**
   - コミット前に規約違反を警告
   - 開発者が自分で修正する機会を提供

2. **手動でのクイックチェック**
   - 開発中に規約を確認したい場合
   - 修正前に違反箇所を把握したい場合

3. **CI/CDでの自動チェック**
   - PR作成時の自動検証
   - 規約違反があればビルドを失敗させる

## 前提条件

- Git リポジトリ内で実行
- マージ先ブランチが存在する

## 実行手順

### ステップ1: マージ先ブランチの確認

**優先順位:**
1. コマンドライン引数（`/standards-check-only develop`）
2. `.claude/settings.json` の `defaultTargetBranch`
3. ユーザーに確認

```bash
# 1. コマンドライン引数をチェック
if [ -n "$1" ]; then
  TARGET_BRANCH="$1"
  echo "✓ マージ先ブランチ: $TARGET_BRANCH (引数から取得)"
else
  # 2. .claude/settings.jsonから defaultTargetBranch を読み込み
  TARGET_BRANCH=$(jq -r '.codeStandards.defaultTargetBranch // empty' .claude/settings.json)

  if [ -n "$TARGET_BRANCH" ]; then
    echo "✓ マージ先ブランチ: $TARGET_BRANCH (設定ファイルから取得)"
  fi
fi
```

設定がどちらにもない場合のみユーザーに確認:
```
📋 マージ先ブランチを教えてください

チェック対象の差分を取得するため、
比較先のブランチ名を入力してください。

例: plan, develop, main

次回から指定を省略するには:
1. コマンド実行時に指定: /standards-check-only develop
2. 設定ファイルに記載: .claude/settings.json

マージ先ブランチ名:
>
```

---

### ステップ2: コード規約の取得

`/enforce-standards` と同じロジックで規約ファイルを取得:

1. GitHubリポジトリから取得 (`gh api`コマンドを使用)
2. ローカルパスから取得 (ファイルシステムから直接読み込み)
3. ユーザーに確認

---

### ステップ3: 差分の取得

```bash
# マージ先ブランチとの差分を取得
git diff $TARGET_BRANCH...HEAD --name-only
git diff $TARGET_BRANCH...HEAD --stat
```

```
📊 差分の確認

マージ先ブランチ: $TARGET_BRANCH
変更ファイル数: X件
追加行数: +Y行
削除行数: -Z行
```

差分がない場合:
```
ℹ️ 差分がありません

マージ先ブランチ ($TARGET_BRANCH) との差分がありません。
チェック対象のコードがないため、処理を終了します。
```

**この場合、規約チェックは実行されず、終了コード0でコマンドが終了します。**

---

### ステップ4: 規約チェックの実行

**前提: ステップ3で差分が存在する場合のみ実行**

#### 4-1. standards-checker エージェントを呼び出し

```
🔍 コード規約をチェック中...

@standards-checker エージェントを起動しています...
モード: チェックのみ (修正なし)
```

エージェントには以下を指示:
- 規約違反を検出
- 修正案を生成
- **修正は実行しない**
- レポートのみ出力

---

### ステップ5: 結果のレポート

#### 違反が見つかった場合

```markdown
📋 規約チェック結果

## サマリー
- 自動修正可能: X件
- ユーザー確認が必要: Y件
- 合計: Z件

---

## 詳細レポート

### 🔧 自動修正可能な項目 (影響度: 低)

#### 1. src/utils/helper.js:23 - インデント
**現在のコード:**
```javascript
  function calculate() {
    return 42;
  }
```

**修正案:**
```javascript
    function calculate() {
        return 42;
    }
```

**理由:** コード規約でインデントはスペース4つと規定
**影響度:** 低（フォーマットのみの変更）

---

#### 2. src/api/user.ts:45 - トレーリングスペース
**現在のコード:**
```typescript
const userName = "John";
```

**修正案:**
```typescript
const userName = "John";
```

**理由:** 行末の不要なスペースを削除
**影響度:** 低（フォーマットのみの変更）

---

### ⚠️ ユーザー確認が必要な項目 (影響度: 中〜高)

#### 1. src/auth/login.py:67 - 比較演算子
**現在のコード:**
```python
if user_id == None:
    return False
```

**修正案:**
```python
if user_id is None:
    return False
```

**理由:** Noneの比較は`is`を使用する（PEP 8）
**影響度:** 中（ロジックに影響する可能性あり）
**確認事項:**
- Noneとの比較は`is`が推奨されます
- 動作は同じですが、Pythonの慣習に従います

---

#### 2. src/models/user.ts:123 - 変数名
**現在のコード:**
```typescript
const user_name = getUserName();
```

**修正案:**
```typescript
const userName = getUserName();
```

**理由:** 変数名はcamelCaseを使用する（TypeScript規約）
**影響度:** 中（変数名の変更）
**確認事項:**
- この変数は以下の箇所で使用されています:
  - 123行目: 宣言
  - 125行目: console.log
  - 130行目: return文
- スコープ: 関数内のみ

---

## 対処方法

### 自動修正を実行する場合
```bash
# メインのワークフローを実行
/enforce-standards
```

### 手動で修正する場合
上記のレポートを参考に、各ファイルを修正してください。

### CI/CDで使用する場合
このコマンドは、違反が見つかった場合にエラーコード1で終了します。
```

#### 違反が見つからなかった場合

```
✅ 規約違反は検出されませんでした

差分コードは規約に準拠しています。
素晴らしい仕事です! 🎉
```

---

### ステップ6: 終了コードの設定

```bash
# 違反が見つかった場合: exit 1
# 違反がない場合: exit 0
```

これにより、CI/CDパイプラインで使用できます。

---

## 出力形式のオプション

### デフォルト形式（詳細）
```bash
/standards-check-only
```

### サマリーのみ
```bash
/standards-check-only --summary
```

出力:
```
📋 規約チェック結果

自動修正可能: X件
ユーザー確認が必要: Y件
合計: Z件

詳細を表示するには、--verboseオプションを使用してください。
```

### JSON形式（CI/CD用）
```bash
/standards-check-only --json
```

出力:
```json
{
  "summary": {
    "total": 10,
    "autoFixable": 5,
    "needsConfirmation": 5
  },
  "violations": [
    {
      "file": "src/utils/helper.js",
      "line": 23,
      "type": "indentation",
      "severity": "low",
      "current": "  function calculate() {",
      "suggestion": "    function calculate() {",
      "reason": "コード規約でインデントはスペース4つと規定"
    },
    ...
  ]
}
```

---

## CI/CD での使用例

### GitHub Actions

```yaml
name: Code Standards Check

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  check-standards:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
        with:
          fetch-depth: 0

      - name: Install Claude Code
        run: npm install -g @anthropic-ai/claude-code

      - name: Run standards check
        run: |
          /standards-check-only --json > standards-report.json
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}

      - name: Upload report
        if: always()
        uses: actions/upload-artifact@v3
        with:
          name: standards-report
          path: standards-report.json

      - name: Comment on PR
        if: failure()
        uses: actions/github-script@v6
        with:
          script: |
            const fs = require('fs');
            const report = JSON.parse(fs.readFileSync('standards-report.json'));
            const body = `⚠️ コード規約違反が検出されました

**サマリー**
- 自動修正可能: ${report.summary.autoFixable}件
- ユーザー確認が必要: ${report.summary.needsConfirmation}件

詳細はArtifactsを確認してください。`;

            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: body
            });
```

---

## pre-commitフックでの使用

### hooks/hooks.json
```json
{
  "preCommit": {
    "description": "コミット前に規約チェックを実行",
    "enabled": true,
    "script": "/standards-check-only --summary"
  }
}
```

コミット時の動作:
```bash
$ git commit -m "feat: add new feature"

🔍 コード規約をチェック中...

⚠️ 規約違反が検出されました
自動修正可能: 3件
ユーザー確認が必要: 1件

修正するには以下を実行してください:
/enforce-standards

コミットを続行しますか？ (y/n)
>
```

---

## エラーハンドリング

### Gitリポジトリでない場合
```
❌ このディレクトリはGitリポジトリではありません

Gitリポジトリ内で実行してください。
```

### ベースブランチが見つからない場合
```
❌ ベースブランチが見つかりません

ブランチ: $TARGET_BRANCH

対処方法:
1. ブランチ名を確認
2. リモートから取得: git fetch origin $TARGET_BRANCH
3. 正しいブランチ名を指定
```

### 規約ファイルが見つからない場合
```
❌ コード規約ファイルが見つかりません

確認した場所:
1. https://github.com/company/coding-standards/standards/coding-standards.docx
2. ~/.company-standards/coding-standards.docx

規約ファイルの場所を教えてください:
>
```

---

## 設定オプション

### .claude/settings.json

```json
{
  "codeStandards": {
    "defaultTargetBranch": "plan",
    "checkOnly": {
      "defaultFormat": "detailed",
      "showAutoFixableOnly": false,
      "exitOnViolation": true
    }
  }
}
```

### オプションの説明

- `defaultFormat`: デフォルトの出力形式（detailed/summary/json）
- `showAutoFixableOnly`: 自動修正可能な項目のみ表示
- `exitOnViolation`: 違反があった場合にエラーで終了

---

## 使用例

### 基本的な使用方法
```bash
# 現在のブランチをデフォルトのベースブランチと比較
/standards-check-only
```

### ベースブランチを指定
```bash
/standards-check-only --base develop
```

### サマリーのみ表示
```bash
/standards-check-only --summary
```

### JSON形式で出力
```bash
/standards-check-only --json
```

### 自動修正可能な項目のみ表示
```bash
/standards-check-only --auto-fixable-only
```

---

## 他のコマンドとの違い

| コマンド | 目的 | 修正 | コミット | PR作成 |
|---------|------|------|---------|--------|
| `/standards-check-only` | チェックのみ | ✗ | ✗ | ✗ |
| `/enforce-standards` | 規約適用とPR作成 | ✓ | ✓ | ✓ |

---

## バージョン情報

- バージョン: 1.0.0
- 最終更新: 2025-11-01

## 関連コンポーネント

- **Skill**: company-coding-standards
- **Agent**: standards-checker
- **Command**: enforce-standards
- **Hooks**: preCommit
