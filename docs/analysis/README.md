# Ledger アーキテクチャ分析ドキュメント

Ledger C++ プロジェクトの構造解析と LIM との比較分析。

## ドキュメント一覧

| ファイル | 内容 |
|---------|------|
| [01-ledger-architecture.md](./01-ledger-architecture.md) | Ledger のアーキテクチャ完全解析。コアデータモデル、数値型、データフロー、フィルタパイプライン、式エンジン、商品システム、レポートを図解付きで解説 |
| [02-ledger-vs-lim-comparison.md](./02-ledger-vs-lim-comparison.md) | Ledger と LIM の深層比較。データモデル、パイプライン、自動化、マルチカレンシー、レポートの対応関係と、LIMが学ぶべきポイント |
| [03-ledger-source-map.md](./03-ledger-source-map.md) | 全130ソースファイルの分類マップ、依存関係図、ファイルサイズ分析、LIM engine との対応表 |

## 想定読者

- LIM の開発者（Ledger のどの概念を参考にすべきか理解するため）
- Ledger に初めて触れるエンジニア（全体像を掴むため）
