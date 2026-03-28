# Ledger vs LIM 深層比較分析

> Ledger（C++、CLI、テキストベース）と LIM（TypeScript、Web/API、DB中心）の
> アーキテクチャ・設計思想を比較し、LIMの開発に活かすべきポイントを整理する。

---

## 1. 根本的な設計哲学の違い

```
Ledger の世界観:
  テキストファイル → メモリ上のAST → フィルタパイプライン → テキスト出力
  "ファイルが真実。コードは変換器。"

LIM の世界観:
  イベント → DB → クエリエンジン → API → Web UI
  "DBが真実。イベントが変化の記録。AIが判断を補助。"
```

| 軸 | Ledger | LIM |
|----|--------|-----|
| **データの場所** | テキストファイル（git管理可能） | PostgreSQL（23テーブル） |
| **処理モデル** | バッチ（全件読み込み→変換→出力） | オンライン（API経由でCRUD） |
| **ユーザー数** | シングルユーザー | マルチテナント |
| **UI** | CLI のみ | Web + API + CLI |
| **拡張性** | 式言語 + Pythonバインディング | REST API + MCP（AIエージェント用） |
| **AI** | なし | 判断エンジン + NL仕訳 |
| **永続化** | ファイルシステム | RDB + イベントログ |
| **監査証跡** | git history（暗黙的） | event + event_graph（明示的） |

---

## 2. データモデル比較

### 2.1 勘定科目（Chart of Accounts）

```
Ledger:                           LIM:
─────────────────                 ─────────────────
暗黙的な階層                        明示的な木構造

"Assets:Bank:Checking"            ledger_account {
  ↓ コロン区切りで                    id: UUID
  ↓ パース時に自動生成                 company_id: UUID
                                     code: "1110"
account_t {                          name: "普通預金"
  name: "Checking"                   type: "asset"
  parent: → "Bank"                   sub_type: "current_asset"
  children: []                       role: "normal"
  posts: [...]                       parent_id: → 銀行
}                                    tax_code_id: → 消費税
                                     is_system: false
                                   }
```

**違いのポイント**:
- Ledger: 名前がそのまま階層。`Expenses:Food:Restaurant` と書くだけで3階層生成
- LIM: `ledger_account` テーブルに明示的にレコード作成。`parent_id` で木構造
- LIM: `type`/`sub_type`/`role` で勘定科目の分類を構造化（Ledgerは暗黙的）
- LIM: `tax_code_id` で消費税コードを直接紐付け（Ledgerは商品として処理）

**LIMが学べること**: Ledgerの「書くだけで勘定科目が生まれる」UXは
NL仕訳の理想形。LIMのNLエンジンでこの体験を再現すべき。

### 2.2 仕訳（Journal Entry）

```
Ledger (テキスト):                 LIM (DB):
────────────────                   ────────────────

2024/01/15 * スーパー               journal_entry {
    Expenses:Food    ¥1,080          id: UUID
    Expenses:Tax       ¥80          company_id: UUID
    Assets:Cash                     date: "2024-01-15"
                                    effective_date: null
    ; 3行目は自動計算: -¥1,160       description: "スーパー"
                                    status: "posted"
                                    sequence: 42
                                    scenario_id: null
                                   }

                                   journal_line[] {
                                     { account: "食費", side: "debit",
                                       amount: 1080 },
                                     { account: "仮払消費税", side: "debit",
                                       amount: 80 },
                                     { account: "現金", side: "credit",
                                       amount: 1160 }
                                   }
```

**核心的な違い**:

| 特徴 | Ledger | LIM |
|------|--------|-----|
| 空白行の推論 | ✅ 残りの金額を自動計算 | ❌ 全行を明示的に指定 |
| 2通貨取引の自動変換 | ✅ 暗黙の為替レート算出 | ❌ exchange_rateテーブルから明示取得 |
| ステータス | `*`(cleared), `!`(pending) | draft→pending_review→approved→posted→reversed |
| メタデータ | `;` コメント + タグ | label_ids[] (UUID配列) |
| 仮想仕訳 | ✅ `(account)` `[account]` | ❌ なし（全行が実体） |
| 自動仕訳 | ✅ `= expr` で条件マッチ | ✅ matching_rule + judgment engine |
| シナリオ | ❌ 別ファイルで手動 | ✅ scenario_id で分岐（gitブランチ的） |

**LIMが学べること**:
1. **金額推論**: Ledgerの「最後の行は残額」は強力。LIMのNL仕訳でこれを実装すべき
2. **仮想ポスティング**: 予算管理に有用。LIMのシナリオ機能で同様のことは可能だが、
   より軽量な「追跡用」仕訳行があると便利
3. **メタデータの柔軟性**: Ledgerのタグ（`;tag:value`）は自由形式。
   LIMのラベルシステムは構造化されている分、発見的な使い方がしにくい

### 2.3 ラベル・分類システム

```
Ledger:                            LIM:
────────                           ────
; タグ（自由形式メタデータ）          label テーブル（統一分類）
2024/01/15 Restaurant              ┌────────────────────────┐
    ; :dining:business:             │ type    │ name        │
    Expenses:Food   $50.00         ├─────────┼─────────────┤
    Assets:Cash                    │ partner │ スーパー     │
                                   │ section │ 営業部       │
商品（通貨/資産の概念）              │ item    │ 食品        │
P 2024/01/15 USD ¥150.00          │ tag     │ 接待        │
                                   │ segment │ 東京        │
                                   │ project │ Q1計画      │
                                   │ custom  │ 任意        │
                                   └─────────┴─────────────┘
```

**LIMの統一ラベルの優位性**:
- freeeの7テーブル分離 → LIMは1テーブルで全て管理
- Ledgerのタグは自由すぎて一貫性がない → LIMはtype制約で構造化
- ただし、Ledgerの商品（commodity）はLIMにはない概念で、
  マルチカレンシーとロット管理に必要

---

## 3. 処理パイプライン比較

### Ledger: フィルタチェーン（同期・メモリ内）

```
テキスト解析
    │
    ▼
[journal_t]──▶[predicate]──▶[amount_fix]──▶[rounding]
                                                │
                                                ▼
              [output]◀──[limit]◀──[sort]◀──[subtotal]◀──[calc]
```

- **全件メモリロード**: ファイル全体をまずパース
- **同期処理**: シングルスレッドで順次実行
- **パイプ構成**: コマンドラインオプションからチェーンを動的構築
- **ゼロ永続化**: 処理結果はメモリから消える

### LIM: イベント駆動 + DB + 学習ループ

```
入力イベント（銀行/請求書/手動/NL）
    │
    ▼
┌────────────────┐
│ Ingestion      │  正規化
│ Adapter        │  (ManualAdapter, syncBankAccount等)
└───────┬────────┘
        ▼
┌────────────────────────────────────────┐
│        Judgment Engine（3段階）          │
│                                         │
│  ① matchRule（ルール）──▶ 確定          │
│       ↓ マッチなし                       │
│  ② matchHistory（履歴）──▶ 提案        │
│       ↓ マッチなし                       │
│  ③ inferFromAI（Claude）──▶ 提案       │
│       ↓ 全失敗                          │
│  ④ 人間にエスカレート                    │
└───────┬────────────────────────────────┘
        ▼
  人間が確認/修正
        │
        ├──▶ learnFromConfirmedEntry（学習）
        │     → matching_rule に保存
        │     → 3回確認で自動化
        │
        ▼
┌────────────────┐
│ Post to Journal│  journal_entry + journal_line 作成
└───────┬────────┘
        ▼
┌────────────────┐
│ Update Balance │  account_balance キャッシュ更新
└───────┬────────┘
        ▼
┌────────────────┐
│ Emit Event     │  event + event_graph に記録
└───────┬────────┘
        ▼
  レポート（Trial Balance, P&L, B/S等）
```

**根本的な違い**:
- Ledger: **変換**（入力→出力、状態変更なし）
- LIM: **状態遷移**（入力→判断→永続化→学習→レポート）

---

## 4. 式エンジン vs クエリエンジン

### Ledger: AST ベースの式言語

```
ledger bal "food and not @restaurant" --monthly --basis

内部では:
  query.cc が → (account =~ /food/) AND NOT (payee =~ /restaurant/)
  に変換 → op_t AST → compile → calc
```

- 自前のプログラミング言語に近い強力な式
- `%(format)` でフォーマット制御
- `amount`, `total`, `cost`, `date` 等の組み込み変数
- `if/else`, `and/or/not`, 比較演算子、正規表現

### LIM: SQL + Drizzle ORM

```typescript
// packages/engine/src/query/
export function getTrialBalance(companyId, periodId, options) {
  return db.select({
    accountId: journalLine.accountId,
    debit: sql`SUM(CASE WHEN side='debit' THEN amount ELSE 0 END)`,
    credit: sql`SUM(CASE WHEN side='credit' THEN amount ELSE 0 END)`,
  })
  .from(journalLine)
  .innerJoin(journalEntry, ...)
  .where(...)
  .groupBy(journalLine.accountId)
}
```

- SQLがクエリ言語（RDBの力をフル活用）
- TypeScript + Drizzle で型安全
- 集計はDBエンジンに委譲（大量データに強い）

**LIMが学べること**:
- Ledgerの式言語は**柔軟性**が極めて高い。ユーザーが自由にレポートを組める
- LIMでは `getTrialBalance()` 等のプリセット関数だが、
  将来「カスタムレポート」を提供するなら式言語的なものが必要
- Ledgerの `%(format)` 相当は、LIMではフロントエンドで実現

---

## 5. 自動化の比較

### Ledger: 自動取引（Automated Transaction）

```ledger
; ルール定義（= で始まる）
= /food/i
    Expenses:Tax              (amount * 0.10)
    Liabilities:Tax:Payable

; この仕訳に自動適用:
2024/01/15 Grocery Store
    Expenses:Food    ¥1,000
    Assets:Cash
    ; → 自動で Tax ¥100 と Liabilities -¥100 が追加
```

- **式ベース**: 正規表現 + 数式で条件と金額を定義
- **同期処理**: ファイル読込時に即座に適用
- **テンプレートクローニング**: `$variable` や `%(expr)` で動的展開

### LIM: 判断エンジン（Judgment Engine）

```
matching_rule テーブル:
┌─────────────────────────────────────────────────┐
│ pattern: "AWS"                                   │
│ field: "description"                             │
│ match_type: "contains"                           │
│ → account: "通信費", tax_code: "課税仕入10%"      │
│ confidence: 1.0 (3回確認済み)                     │
│ auto_post: true                                  │
└─────────────────────────────────────────────────┘

3段階パイプライン:
  Rule → History → AI → Human
```

- **学習型**: 人間の確認から自動的にルール生成
- **段階的**: 安い方法（ルール）から順に試行
- **確率的**: AIは確信度スコアを返す

**核心的な差異**:

| | Ledger | LIM |
|--|--------|-----|
| ルール定義 | ユーザーが手書き | 学習で自動生成 |
| マッチ方式 | 正規表現 + 式 | パターン → 履歴 → AI |
| コスト | CPU のみ | 段階的（0円→0円→API費用） |
| 適応性 | ルール変更は手動 | 使うほど賢くなる |

**LIMが学べること**:
- Ledgerの自動仕訳は**決定的で予測可能**。テストも容易
- LIMの判断エンジンは強力だが、ルール部分（matchRule）を
  Ledgerの式言語のように強化すれば、AI不要のケースが増える
- Ledgerの `= expr` は「テンプレート」的。LIMの `contract` テーブル（定期仕訳）が近い

---

## 6. マルチカレンシーの比較

### Ledger: 商品（Commodity）として統一

```ledger
; 為替レートの記録
P 2024/01/15 USD ¥150.00
P 2024/01/15 EUR ¥165.00

; 取引
2024/01/15 Wire Transfer
    Assets:Bank:USD     $1,000.00
    Assets:Bank:JPY    ¥-150,000

; レポート時のオプション
ledger bal --market    # 時価評価
ledger bal --basis     # 原価評価
ledger bal --exchange JPY  # JPY換算
```

- 通貨・株・暗号資産を同じ `commodity_t` で扱う
- 価格グラフで最短経路変換（USD→JPY, EUR→JPYが定義されていれば BTC→EUR→JPY も可能）
- `--market` / `--basis` でレポート時に動的変換
- **ロット管理**: `{lot info}` で購入ロット別に原価追跡

### LIM: exchange_rate テーブル + revaluation

```sql
-- exchange_rate
{ base: "USD", quote: "JPY", rate: 150.00, date: "2024-01-15" }

-- journal_line
{ amount: 1000, currency: "USD" }  -- USDで記録
```

```typescript
// fx モジュール
calculateRevaluation(companyId, date)  // 決算時の外貨評価替え
upsertRate(base, quote, rate, date)    // レート更新
revalueAtDate(companyId, date)         // 特定日評価
```

**違い**:
- Ledger: レポート時に動的変換（データは原通貨のまま）
- LIM: 評価替え仕訳を明示的に生成（DBに記録）
- Ledger: 任意の通貨ペアを価格グラフで自動推移
- LIM: base/quote ペアで直接定義

**LIMが学べること**:
- Ledgerの商品グラフ（最短経路変換）は非常にエレガント
- 直接レートが未定義でも中間通貨経由で変換できる
- LIMの `exchange_rate` でも同様のグラフ探索を実装可能

---

## 7. レポート比較

### Ledger のレポートコマンド

```bash
ledger balance                    # 残高試算表
ledger register                   # 仕訳帳/元帳
ledger print                      # 仕訳再出力
ledger stats                      # 統計
ledger commodities                # 商品一覧
ledger payees                     # 受取人一覧
ledger accounts                   # 勘定科目一覧
ledger budget                     # 予算対実績
ledger forecast                   # 予測
```

- 100以上のオプションで出力を制御
- `--monthly`, `--yearly`, `--weekly` でグルーピング
- `--basis`, `--market` で評価方法切替
- `%(format)` でカスタム書式
- パイプ可能（`ledger reg | grep food`）

### LIM のレポート関数

```typescript
// packages/engine/src/query/
getTrialBalance()          // 残高試算表
getProfitAndLoss()         // 損益計算書
getBalanceSheet()          // 貸借対照表
getCashFlowStatement()     // キャッシュフロー計算書
getGeneralLedger()         // 総勘定元帳
getShareholdersEquity()    // 株主資本等変動計算書
getARAgingReport()         // 売掛金年齢表
getReconciliationReport()  // 消込レポート
```

- プリセットのレポート関数（SQL集計）
- API経由でJSON取得 → フロントエンドで表示
- `scenario_id` を指定してWhat-if分析

**LIMが学べること**:
- Ledgerのレポートは「構成可能」(composable)。オプションの組み合わせで無限のバリエーション
- LIMはプリセット型。日本の法定帳簿に対応するには十分だが、
  パワーユーザー向けにカスタムレポートビルダーが将来必要かも
- Ledgerの `--budget` / `--forecast` は `period_xact_t` と連動。
  LIMでは `scenario` 機能がその代替

---

## 8. アーキテクチャの強み・弱み

### Ledger の強み（LIMに取り込むべき）

| 強み | 詳細 | LIMへの応用 |
|------|------|------------|
| **金額推論** | 最後のポスティングの金額を自動計算 | NL仕訳で「残りは自動」 |
| **式言語の柔軟性** | ユーザーが自由にフィルタ・計算 | カスタムレポートビルダー |
| **商品グラフ** | 任意通貨ペアの推移変換 | exchange_rateにグラフ探索追加 |
| **フィルタパイプライン** | 宣言的なデータ変換チェーン | レポートエンジンの拡張 |
| **テキストの透明性** | データが人間可読テキスト | エクスポート/インポート強化 |
| **テスト形式** | `.test`ファイルの簡潔さ | 同様のスナップショットテスト |
| **ゼロ依存** | DB不要、ファイルだけで動く | CLIモードの強化 |
| **仮想ポスティング** | 追跡用の非バランス仕訳行 | 予算追跡ラベル？ |

### Ledger の弱み（LIMで解決済み）

| 弱み | LIMの解決策 |
|------|------------|
| シングルユーザー | マルチテナント（company_id スコープ） |
| GUI なし | Next.js Web UI |
| AI なし | 判断エンジン + NL仕訳 |
| 監査証跡が暗黙的 | event + event_graph テーブル |
| ワークフローなし | approval_policy + approval_record |
| API なし | Hono REST + MCP サーバー |
| 承認フローなし | status状態マシン（draft→posted→reversed） |
| 銀行接続なし | bank_account + bank_transaction + sync |
| 固定資産管理が弱い | fixed_asset + depreciation engine |
| 給与計算なし | payroll_run + payslip + withholding |

### LIM の弱み（Ledgerから学ぶべき）

| 弱み | Ledgerのアプローチ |
|------|-------------------|
| カスタムレポートが限定的 | 式言語で無限の組み合わせ |
| オフラインで動かない | テキストファイル + CLI |
| ロット管理が弱い | commodity annotations で完全追跡 |
| 仕訳の表現力 | 仮想ポスティング、期間取引 |
| 開発者ツールとしてのUX | パイプ可能、スクリプト統合容易 |

---

## 9. 技術的な深い対応関係

```
Ledger (C++)              ←→  LIM (TypeScript)
─────────────────              ─────────────────

journal_t                 ←→  journal_entry + journal_line テーブル
xact_t                    ←→  journal_entry レコード
post_t                    ←→  journal_line レコード
account_t                 ←→  ledger_account テーブル
amount_t                  ←→  BIGINT amount + currency string
commodity_t               ←→  exchange_rate テーブル（部分的）
balance_t                 ←→  account_balance テーブル（キャッシュ）
value_t                   ←→  TypeScript の union type
expr_t / op_t             ←→  Drizzle ORM クエリ / SQL
filters.h パイプライン     ←→  engine の各関数（query/, ledger/ 等）
session_t                 ←→  Hono ミドルウェア + company guard
report_t                  ←→  query/ モジュール（プリセットレポート）
auto_xact_t               ←→  matching_rule + judgment engine
period_xact_t             ←→  contract + accrual_schedule
textual.cc (パーサ)       ←→  ingestion アダプタ + NL パーサ
global_scope_t            ←→  Hono app (index.ts)
Python bindings           ←→  REST API + MCP サーバー
commodity_history_t       ←→  exchange_rate テーブル
format_t                  ←→  React コンポーネント（フロントエンド）
.test ファイル            ←→  Vitest + Playwright テスト
```

---

## 10. LIM開発への具体的な提案

### 10.1 packages/engine に取り込むべきLedgerの概念

1. **金額推論ロジック**
   - `createJournalEntry` で最後の行の金額を省略可能に
   - NL仕訳で「残りは○○勘定」を推論

2. **式ベースのカスタムフィルタ**
   - Ledgerの `query.cc` 相当をTypeScriptで実装
   - `food and not @restaurant` 的なDSLをAPIに追加

3. **商品グラフの最短経路変換**
   - `exchange_rate` テーブルをグラフ構造で探索
   - 直接レートがなくても中間通貨経由で変換

4. **フィルタパイプライン的なレポート構成**
   - 現在のプリセットレポートに加え、
     フィルタ/グルーピング/集計をAPIパラメータで構成可能に

### 10.2 テストから学ぶべきこと

- Ledgerの `.test` 形式は非常に効率的
- LIMの engine テストでも「入力データ → 期待JSON」のスナップショットテストを検討
- 3000以上の回帰テスト = 長年のバグ修正の蓄積 → エッジケースの宝庫

### 10.3 ドキュメントから学ぶべきこと

- Ledgerの `doc/ledger3.texi` は包括的なユーザーマニュアル
- LIMにもユーザー向けのガイドが必要（現在は開発者向けdocs/のみ）
- 特に `grammar.y`（Bison文法定義）= 仕訳フォーマットの正式仕様
  → LIMのNL仕訳でも同様の形式仕様が必要

---

## 11. まとめ: 2つのプロジェクトの本質

```
┌─────────────────────────────────────────────────────────┐
│                     共通の核心                            │
│                                                          │
│    「すべての経済的事象を、借方と貸方の対で記録する」        │
│                                                          │
│    これは30年前も今も、C++でもTypeScriptでも変わらない       │
└─────────────────────────────────────────────────────────┘

Ledger が教えてくれること:
  "複式簿記の計算エンジンは、驚くほどシンプルにできる。
   本当に必要なのは amount, account, transaction の3つだけ。
   残りは全てフィルタと変換。"

LIM が解決していること:
  "現代の会計は、記帳だけではない。
   判断・承認・監査・連携・学習を含む
   エンドツーエンドのワークフローが必要。"
```

**結論**: Ledgerの**計算エンジンの純粋さ**とLIMの**ワークフローの豊富さ**は
補完関係にある。LIMの `packages/engine` をLedgerのように
**入力→変換→出力の純粋なパイプライン**として保ちつつ、
その周囲に判断・承認・学習のレイヤーを構築するのが理想的なアーキテクチャ。
