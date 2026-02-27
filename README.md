# Google Cloud System Design Guidelines

Google Cloud 上でシステムを設計・構築するためのガイドライン集です。

本ガイドラインは、Google Cloud 公式の [Architecture Framework](https://cloud.google.com/architecture/framework?hl=ja) および [ランディングゾーン設計](https://cloud.google.com/architecture/landing-zones?hl=ja) のベストプラクティスをベースに、実プロジェクトでの適用を想定した具体的な「推奨事項 (Do)」と「非推奨事項 (Don't/Caution)」をまとめています。

## 目的

- 安全で拡張性の高いクラウド環境の構築
- 組織内での設計品質の標準化
- 「後から変更が困難な設計ミス」の防止

## 内容

メインのドキュメントは [design_guideline.md](./design_guideline.md) です。
以下のトピックについて、設計時のチェックポイントを網羅しています。

1. **組織とガバナンス**: フォルダ構成、プロジェクト分割のベストプラクティス
2. **IDとアクセス管理 (IAM)**: 最小権限の原則、サービスアカウント管理
3. **ネットワーク**: Shared VPC、ハイブリッド接続、DNS設計
4. **セキュリティ**: VPC Service Controls、組織ポリシー、暗号化
5. **運用と監視**: 構造化ログ、監視戦略 (SLO/SLI)、IaC化
6. **コスト管理**: 請求管理、BigQuery Export
7. **データベース**: Cloud SQLの可用性設計、バックアップ方針 (PITR)、セキュアなアクセス経路

## 対象読者

- クラウドアーキテクト
- インフラエンジニア
- プロジェクトマネージャー

## 使い方

新規プロジェクトのキックオフ時や、アーキテクチャレビュー時のチェックリストとしてご活用ください。
各項目は `Do` (推奨)、`Don't` (非推奨)、`Consider` (検討事項)、`Warning` (注意) などの形式で記載されており、機械的にチェックしやすくなっています。

## 謝辞

このプロジェクトの開発は、Google Antigravityの支援を受けて行われました。
