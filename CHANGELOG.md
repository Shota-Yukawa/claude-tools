# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2025-11-01

### Added

#### コアフィーチャー
- コード規約違反の自動検出と修正機能
- タイポの自動検出と修正機能
- PR作成の自動化
- タスク管理チケット用のサマリー生成

#### コンポーネント
- **Skill**: `company-coding-standards` - コード規約の知識ベース
- **Agent**: `standards-checker` - 規約違反検出専門エージェント
- **Agent**: `typo-fixer` - タイポ修正専門エージェント
- **Command**: `/enforce-standards` - メインワークフロー
- **Command**: `/standards-check-only` - チェックのみ実行
- **MCP**: GitHub/ファイルシステムアクセス
- **Hooks**: pre-commit/post-commit フック（オプション）
- **GitHub Actions**: CI/CDでの自動チェック

#### 機能
- マージ先ブランチとの差分のみを対象とした規約チェック
- 段階的なコミット（規約修正とタイポ修正を分離）
- 安全性を最優先とした修正プロセス
- ユーザー確認が必要な修正の明示
- JSON形式でのレポート出力（CI/CD対応）
- PRへの自動コメント機能

#### ドキュメント
- 詳細なREADME
- コンポーネントごとの詳細ドキュメント
- セットアップガイド
- トラブルシューティングガイド
- FAQ

### Security
- 既存の動作に影響する可能性がある修正は必ずユーザー確認
- 不確実な修正は実行しない安全設計
- False positiveを最小化するタイポ検出アルゴリズム

## [Unreleased]

### Planned
- 複数の規約ファイル形式のサポート（.md, .pdf, .txt）
- カスタムルールの追加機能
- 規約違反の統計レポート
- IDE拡張機能との連携
- 多言語対応（日本語、英語）
