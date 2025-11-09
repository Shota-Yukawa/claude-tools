---
allowed-tools: Read, Bash(git:status), Bash(git:diff), Bash(git:rev-parse), Bash(git:log), Bash(git:fetch), Bash(git:add), Bash(git:commit), Bash(git:push), Bash(gh:*), Bash(cat:*), Bash(ls:*), Bash(eval:*), Bash(echo:*), Bash(base64:*), Bash(jq:*), Task, Edit
argument-hint: [マージ先ブランチ名。デフォルト値は.claude/settings.json`codeStandards.defaultTargetBranch`]
description: 修正内容のコード規約違反と誤字を修正し、コミット。またPRを作成します。
model: Claude Sonnet 4.5
---

# コード規約適用ワークフロー

このコマンドは、開発完了後にコード規約を適用し、PRを作成するまでの全工程を自動化します。

## 前提条件

- 作業内容がコミット済み
- カレントブランチで作業中
- Git リポジトリ内で実行

## 実行手順

### ステップ0: 前提条件の確認

```bash
# 現在のブランチを確認
git rev-parse --abbrev-ref HEAD

# 未コミットの変更がないか確認
git status --porcelain
```

未コミットの変更がある場合:

**設定: `allowUncommittedChanges: true` の場合（デフォルト）**
```
ℹ️ 未コミットの変更があります。

未コミットの変更:
<git statusの出力>

処理を続行します。
※ 規約修正は既にコミット済みのコードに対してのみ行われます。
※ 未コミットの変更は処理対象外です。
```

**設定: `allowUncommittedChanges: false` の場合**
```
⚠️ 未コミットの変更があります。

未コミットの変更:
<git statusの出力>

このまま続行しますか？
※ 規約修正は既にコミット済みのコードに対してのみ行われます。
※ 未コミットの変更は処理対象外です。

続行する (y) / キャンセル (n):
>
```

**処理内容:**
- 既にコミット済みの差分のみを対象に規約チェックを実行
- 未コミット・未ステージの変更は無視される
- 規約修正の結果も未コミットの変更とは分離してコミット

---

### ステップ1: マージ先ブランチの確認

**優先順位:**
1. コマンドライン引数（`/enforce-standards develop`）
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

このPRをマージする先のブランチ名を入力してください。
例: plan, develop, main, master

次回から指定を省略するには:
1. コマンド実行時に指定: /enforce-standards develop
2. 設定ファイルに記載: .claude/settings.json

{
  "codeStandards": {
    "defaultTargetBranch": "plan"
  }
}

マージ先ブランチ名:
>
```

ブランチの存在確認と最新化:
```bash
# ローカルブランチの確認
git rev-parse --verify $TARGET_BRANCH 2>/dev/null

# 存在しない場合はリモートから取得
if [ $? -ne 0 ]; then
  echo "ℹ️ ローカルに $TARGET_BRANCH が見つかりません。リモートから取得します..."
  git fetch origin $TARGET_BRANCH:$TARGET_BRANCH
else
  # 既に存在する場合は最新の状態に更新
  echo "ℹ️ $TARGET_BRANCH を最新の状態に更新しています..."
  git fetch origin $TARGET_BRANCH:$TARGET_BRANCH 2>/dev/null || \
  git fetch origin $TARGET_BRANCH
fi
```

**動作説明:**
1. ローカルにブランチが存在しない → リモートから取得してローカルブランチを作成
2. ローカルにブランチが存在する → リモートの最新状態で更新
   - `git fetch origin $TARGET_BRANCH:$TARGET_BRANCH` で直接更新を試行
   - 失敗した場合（例: リモート追跡ブランチとして扱う）は通常のfetchを実行

---

### ステップ2: コード規約の取得

#### 2-1. GitHubリポジトリから取得を試行

```bash
# .claude/settings.json から設定を読み込み
# codeStandards.standardsFile.github.repo
# codeStandards.standardsFile.github.path
# codeStandards.standardsFile.github.branch

# 設定例:
# repo: "company/coding-standards"
# path: "standards/coding-standards.docx"
# branch: "main"

# gh CLIを使用してファイルを取得（デコードして一時ファイルとして保存）
gh api repos/${repo}/contents/${path}?ref=${branch} \
  --jq '.content' | base64 -d > /tmp/coding-standards.docx
```

成功した場合:
```
✅ コード規約ファイルを取得しました
ソース: GitHub (${repo})
```

#### 2-2. ローカルパスから取得を試行

2-1が失敗した場合、ローカルファイルから取得を試行する

```bash
# .claude/settings.json から設定を読み込み
# codeStandards.standardsFile.local.path
# 例: "~/.company-standards/coding-standards.docx"

# ファイルの存在確認
LOCAL_PATH=$(eval echo ${codeStandards.standardsFile.local.path})
if [ -f "$LOCAL_PATH" ]; then
  # ファイルを読み込み
  cat "$LOCAL_PATH"
fi
```

成功した場合:
```
✅ コード規約ファイルを取得しました
ソース: ローカル (~/.company-standards/coding-standards.docx)
```

#### 2-3. ユーザーに確認

両方とも失敗した場合:
```
⚠️ コード規約ファイルが見つかりません

以下の場所を確認しましたが、規約ファイルが見つかりませんでした:
1. GitHub: https://github.com/company/coding-standards/standards/coding-standards.docx
2. ローカル: ~/.company-standards/coding-standards.docx

コード規約ファイルの場所を教えてください:
(URLまたはローカルパスを入力)
>
```

---

### ステップ3: 差分の有無をチェック

```bash
# マージ先ブランチとの差分を取得
git diff $TARGET_BRANCH...HEAD --name-only

# 差分ファイル数を表示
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
すでに最新の状態です。

処理を終了します。
```

**この場合、以降のステップ（規約チェック、PR作成など）はすべてスキップされ、コマンドが終了します。**

---

### ステップ4: 規約違反の修正

**前提: ステップ3で差分が存在する場合のみ実行**

#### 4-1. standards-checker エージェントを呼び出し

```
🔍 コード規約をチェック中...

@standards-checker エージェントを起動しています...
```

**エージェントの処理内容:**
- 規約ファイルの内容を理解
- 差分コードを解析し規約違反を検出
- 自動修正可能な項目とユーザー確認が必要な項目を分類
- ユーザー承認を得て修正を実行

詳細な実行フローは [agents/standards-checker.md](../agents/standards-checker.md) を参照してください。

**エージェントは修正内容を一時ファイルに記録します:**
- ファイルパス: `/tmp/standards-fixes-summary.md`
- 内容: 修正の概要と具体例（1-2件）
- 用途: コマンド終了時にユーザーへの教示として表示

---

### ステップ5: コミット(規約修正)

修正を適用した場合のみコミット:

```bash
# 規約修正で変更されたファイルのみをステージング
# (コマンド開始時の未コミット変更は対象外とする)
git add <修正されたファイルのパス>

# または、修正されたファイルのリストを使用
# 例: git add src/utils/helper.js src/api/user.ts

# コミット
git commit -m "fix: apply coding standards

- インデント修正: X件
- トレーリングスペース削除: Y件
- 比較演算子修正: Z件

🤖 Generated with Claude Code

Co-Authored-By: Claude <noreply@anthropic.com>"
```

**重要な注意事項:**
- **ステップ0で検出された未コミット変更は、このコミットに含めない**
- 規約修正で変更されたファイルのみをステージング
- `git add -A` や `git add .` は使用しない

```
✅ コミット完了

コミットメッセージ:
fix: apply coding standards
```

修正がない場合はスキップ:
```
ℹ️ 規約修正のコミットをスキップしました（修正なし）
```

---

### ステップ6: タイポ修正

#### 6-1. typo-fixer エージェントを呼び出し

```
🔍 タイポをチェック中...

@typo-fixer エージェントを起動しています...
```

エージェントのタスク:
1. 差分コードを解析
2. コメント、文字列リテラル、変数名のタイポを検出
3. 明白なタイポのみ自動修正
4. 不確実な場合はスキップ

#### 6-2. 結果の表示と修正

```
🔍 タイポチェック完了

検出:
- コメント内: X件
- 文字列リテラル: Y件
- 変数名: Z件

スキップ:
- 不確実: N件

自動修正を実行中...

[1/X] src/utils/helper.js:15 - "recieve" → "receive" ✅
[2/X] src/api/user.ts:78 - "succesfully" → "successfully" ✅
...

タイポ修正完了: <合計>件
```

タイポがない場合:
```
✅ タイポは検出されませんでした
```

---

### ステップ7: コミット(タイポ修正)

タイポ修正を適用した場合のみコミット:

```bash
# タイポ修正で変更されたファイルのみをステージング
# (コマンド開始時の未コミット変更は対象外とする)
git add <修正されたファイルのパス>

# または、修正されたファイルのリストを使用
# 例: git add src/utils/helper.js src/api/user.ts

# コミット
git commit -m "fix: correct typos

- コメント内のタイポ修正: X件
- 文字列リテラルのタイポ修正: Y件
- 変数名のタイポ修正: Z件

🤖 Generated with Claude Code

Co-Authored-By: Claude <noreply@anthropic.com>"
```

**重要な注意事項:**
- **ステップ0で検出された未コミット変更は、このコミットに含めない**
- タイポ修正で変更されたファイルのみをステージング
- `git add -A` や `git add .` は使用しない

```
✅ コミット完了

コミットメッセージ:
fix: correct typos
```

タイポ修正がない場合はスキップ:
```
ℹ️ タイポ修正のコミットをスキップしました（修正なし）
```

---

### ステップ8: コミットをプッシュ

```bash
# 現在のブランチをプッシュ
git push origin HEAD

# または、アップストリームを設定してプッシュ
git push -u origin HEAD
```

プッシュ前の確認:
```
📤 リモートにプッシュします

ブランチ: <current-branch>
コミット数: X件
リモート: origin

プッシュしますか？ (y/n)
>
```

プッシュ成功:
```
✅ プッシュ完了

ブランチ: <current-branch>
リモート: origin/<current-branch>
```

プッシュ失敗:
```
❌ プッシュに失敗しました

エラー: <詳細>

対処方法:
1. リモートの最新情報を取得: git fetch
2. コンフリクトを解決してから再度プッシュ
3. 手動でプッシュ: git push origin HEAD
```

---

### ステップ9: PR作成

#### 9-1. PR のタイトルと本文を生成

```bash
# コミット履歴を取得
git log $TARGET_BRANCH..HEAD --oneline

# 差分のサマリーを取得
git diff $TARGET_BRANCH...HEAD --stat
```

PR タイトルの生成:
```
# ブランチ名から推測
# 例: feature/user-auth → "Add user authentication feature"
# または、最新のコミットメッセージから取得
```

PR 本文の生成:
```markdown
## 概要
<変更内容の概要>

## 変更内容
- <主な変更点1>
- <主な変更点2>
- <主な変更点3>

## コード規約対応
- 規約違反の修正: X件
- タイポ修正: Y件

## テスト
- [ ] ローカルでのテスト実施
- [ ] 既存機能への影響確認
- [ ] レビュー準備完了

## 関連Issue
Closes #<issue-number>

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)
```

#### 9-2. PR の作成

```bash
# GitHub CLI を使用してPRを作成
gh pr create \
  --base $TARGET_BRANCH \
  --head <current-branch> \
  --title "<PR title>" \
  --body "<PR body>"
```

PR作成前の確認:
```
📝 PRを作成します

タイトル: <PR title>
ベースブランチ: $TARGET_BRANCH
ヘッドブランチ: <current-branch>

内容:
<PR bodyのプレビュー>

PRを作成しますか？ (y/n)
>
```

PR作成成功:
```
✅ PRを作成しました

URL: https://github.com/owner/repo/pull/123
タイトル: <PR title>
ベース: $TARGET_BRANCH
```

PR作成失敗:
```
❌ PRの作成に失敗しました

エラー: <詳細>

対処方法:
1. GitHub CLIが正しく設定されているか確認: gh auth status
2. リポジトリのアクセス権限を確認
3. 手動でPRを作成: https://github.com/owner/repo/compare/$TARGET_BRANCH...<current-branch>
```

---

### ステップ10: 修正内容のサマリー表示（再発防止のために確認）

**一時ファイルから修正要約を読み込んで表示:**

```bash
# 一時ファイルが存在する場合は内容を表示
if [ -f /tmp/standards-fixes-summary.md ]; then
  cat /tmp/standards-fixes-summary.md
fi
```

**表示される内容の例:**

```markdown
📚 コード規約修正サマリー（今後の再発防止のために確認してください）

## 概要
- 不要なpublic修飾子の削除: 5件
- インデント統一（スペース4つ）: 3件
- トレーリングスペースの削除: 2件

## 具体例
1. [src/models/User.ts:23](src/models/User.ts#L23) - TypeScriptのクラスメンバーはデフォルトでpublicのため、明示的なpublic修飾子は不要
   修正前: `public name: string;`
   修正後: `name: string;`

2. [src/utils/helper.js:45](src/utils/helper.js#L45) - インデントはスペース4つで統一（コード規約より）
   修正前: スペース2つ
   修正後: スペース4つ

---

これらの修正内容を理解し、今後のコーディング時に注意してください。
```

**注意:**
- このサマリーは簡潔に保たれます（概要 + 具体例1-2件のみ）
- 詳細な修正内容はPRの差分で確認できます

---

## 完了メッセージ

```
🎉 すべての処理が完了しました!

実行した内容:
✅ コード規約違反の修正 (X件)
✅ タイポの修正 (Y件)
✅ コミット作成 (2件)
✅ リモートにプッシュ
✅ PR作成

PR URL: https://github.com/owner/repo/pull/123

次のステップ:
1. PRのURLをタスク管理チケットに記載
2. レビュアーにレビューを依頼
3. CI/CDの結果を確認
```

---

## エラーハンドリング

### Gitリポジトリでない場合
```
❌ このディレクトリはGitリポジトリではありません

Gitリポジトリ内で実行してください。
```

### 未コミットの変更がある場合
```
⚠️ 未コミットの変更があります

このコマンドは、すべての変更がコミット済みであることを前提としています。
以下のファイルに未コミットの変更があります:

<git status --porcelainの出力>

先にコミットしてから、再度実行してください。
```

### ネットワークエラー
```
❌ ネットワークエラーが発生しました

エラー: <詳細>

対処方法:
1. インターネット接続を確認
2. GitHubへのアクセスを確認
3. プロキシ設定を確認
```

### 権限エラー
```
❌ 権限エラーが発生しました

エラー: <詳細>

対処方法:
1. GitHubの認証情報を確認: gh auth status
2. リポジトリへのアクセス権限を確認
3. Personal Access Tokenの権限を確認
```

---

## 設定オプション

### .claude/settings.json

```json
{
  "codeStandards": {
    "defaultTargetBranch": "plan",
    "standardsRepo": "company/coding-standards",
    "standardsPath": "standards/coding-standards.docx",
    "localStandardsPath": "~/.company-standards/coding-standards.docx",
    "autoFixSafeViolations": true,
    "skipUserConfirmationForTypos": true,
    "autoPush": false,
    "autoCreatePR": true,
    "prTemplate": "default"
  }
}
```

### オプションの説明

- `defaultTargetBranch`: デフォルトのマージ先ブランチ
- `standardsRepo`: 規約ファイルのリポジトリ
- `standardsPath`: リポジトリ内の規約ファイルパス
- `localStandardsPath`: ローカルの規約ファイルパス
- `autoFixSafeViolations`: 安全な修正を自動実行 (true/false)
- `skipUserConfirmationForTypos`: タイポ修正の確認をスキップ (true/false)
- `autoPush`: プッシュ前の確認をスキップ (true/false)
- `autoCreatePR`: PR作成前の確認をスキップ (true/false)
- `prTemplate`: PRテンプレート名

---

## 使用例

### 基本的な使用方法
```bash
# 開発完了後、すべての変更をコミット
git add .
git commit -m "feat: implement user authentication"

# コード規約を適用してPRを作成
/enforce-standards
```

### マージ先ブランチを指定して実行
```bash
/enforce-standards --base develop
```

### 規約チェックのみ実行（修正なし）
```bash
/standards-check-only
```

---

## バージョン情報

- バージョン: 1.0.0
- 最終更新: 2025-11-01

## 関連コンポーネント

- **Skill**: company-coding-standards
- **Agent**: standards-checker, typo-fixer
- **Command**: standards-check-only
- **GitHub CLI**: gh コマンド (PR作成、API利用)
