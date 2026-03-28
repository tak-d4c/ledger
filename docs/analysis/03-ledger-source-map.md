# Ledger ソースコードマップ

> `src/` 配下130ファイルの全体像。機能別に分類し、各ファイルの役割と
> 依存関係を図解する。

---

## 1. ファイル分類マップ

```
src/ (130ファイル: 59 .h + 71 .cc)
│
├── 【データモデル】核心となる4つの型
│   ├── journal.h/cc      元帳（全体コンテナ）
│   ├── xact.h/cc         取引（3種類）
│   ├── post.h/cc         仕訳行
│   ├── account.h/cc      勘定科目
│   └── item.h/cc         取引/仕訳行の基底クラス
│
├── 【数値型】無限精度演算
│   ├── amount.h/cc       商品付き精密数値（GMP/MPFR）
│   ├── balance.h/cc      複数商品残高
│   └── value.h/cc        ポリモーフィック動的型
│
├── 【商品・価格】通貨と為替
│   ├── commodity.h/cc    商品定義と書式
│   ├── annotate.h/cc     ロットアノテーション
│   ├── pool.h/cc         商品プールレジストリ
│   ├── history.h/cc      価格履歴グラフ
│   ├── quotes.h/cc       市場データ取得
│   └── convert.h/cc      通貨変換
│
├── 【パーサ】テキスト→データ変換
│   ├── textual.cc        メインパーサ（行読込み）
│   ├── textual_directives.cc  指令パース
│   ├── textual_xacts.cc  取引・仕訳行パース
│   ├── context.h         パースコンテキスト管理
│   └── csv.h/cc          CSV入力
│
├── 【式エンジン】クエリと計算
│   ├── expr.h/cc         式ラッパー（ユーザーIF）
│   ├── exprbase.h        式基底クラス
│   ├── op.h/cc           AST ノード（コア）
│   ├── parser.h/cc       Pratt パーサ
│   ├── token.h/cc        トークナイザ
│   ├── scope.h/cc        スコープチェーン
│   ├── query.h/cc        クエリ言語→式変換
│   └── select.h/cc       SELECT風クエリ
│
├── 【フィルタ・チェーン】パイプライン
│   ├── filters.h/cc      30+フィルタ型定義
│   ├── chain.h/cc        チェーン構築
│   └── iterators.h/cc    反復子
│
├── 【レポート・出力】
│   ├── report.h/cc       レポート設定（100+オプション）
│   ├── output.h/cc       基本出力
│   ├── print.h/cc        仕訳再出力
│   ├── format.h/cc       書式文字列
│   ├── ptree.h/cc        XML/JSONシリアライズ
│   ├── emacs.h/cc        Emacsモード出力
│   └── stats.h/cc        統計レポート
│
├── 【セッション・アプリ】
│   ├── main.cc           エントリポイント
│   ├── global.h/cc       アプリケーションスコープ
│   ├── session.h/cc      セッション管理
│   ├── option.h/cc       オプション処理
│   ├── precmd.h/cc       プリコマンド処理
│   ├── lookup.h/cc       コマンドルックアップ
│   └── compare.h/cc      比較関数
│
├── 【ユーティリティ】
│   ├── utils.h/cc        文字列操作、パス処理（36KB+24KB）
│   ├── times.h/cc        日付/時間処理（34KB+87KB!）
│   ├── error.h/cc        例外・エラー処理
│   ├── mask.h/cc         正規表現マッチング
│   ├── stream.h/cc       ストリーム管理
│   ├── unistring.h       Unicode文字列操作
│   ├── wcwidth.cc        表示幅計算
│   ├── sha512.h/cc       ハッシュ
│   ├── strptime.cc       時間パース
│   └── pager.h/cc        ページャ制御
│
├── 【特殊機能】
│   ├── timelog.h/cc      タイムクロック
│   ├── draft.h/cc        ドラフト生成
│   ├── generate.h/cc     テストデータ生成
│   ├── temps.h/cc        一時データ
│   └── gpgme.h/cc        GPG暗号化
│
└── 【Pythonバインディング】
    ├── pyinterp.h/cc     ブリッジ本体
    ├── pyledger.cc       モジュール定義
    ├── py_account.cc     Account
    ├── py_amount.cc      Amount
    ├── py_balance.cc     Balance
    ├── py_commodity.cc   Commodity
    ├── py_expr.cc        Expression
    ├── py_format.cc      Format
    ├── py_item.cc        Item
    ├── py_journal.cc     Journal
    ├── py_post.cc        Posting
    ├── py_session.cc     Session
    ├── py_times.cc       Times
    ├── py_utils.cc       Utils
    ├── py_value.cc       Value
    └── py_xact.cc        Transaction
```

---

## 2. 依存関係図

```
                    main.cc
                       │
                       ▼
                  global.h/cc
                       │
                       ▼
                  session.h/cc ──── pool.h/cc ──── commodity.h/cc
                       │                              │
                       ▼                              ▼
                  report.h/cc             history.h/cc  annotate.h/cc
                   │       │
          ┌────────┘       └────────┐
          ▼                         ▼
     chain.h/cc               query.h/cc
          │                         │
          ▼                         ▼
     filters.h/cc              expr.h/cc
          │                         │
          ▼                         ▼
     output.h/cc                op.h/cc ──── parser.h/cc
     print.h/cc                     │           │
     format.h/cc                    ▼           ▼
                              scope.h/cc   token.h/cc
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
              journal.h/cc    item.h/cc      context.h
                    │          /      \
           ┌───────┼─────────┘        └──────┐
           ▼       ▼                          ▼
      xact.h/cc  post.h/cc ──────────▶ account.h/cc
                    │
                    ▼
              amount.h/cc ──── value.h/cc
                    │               │
                    ▼               ▼
              (GMP/MPFR)     balance.h/cc
```

---

## 3. ファイルサイズ（複雑度の指標）

大きいファイルほど、その領域の複雑さを反映している。

```
ファイルサイズ TOP 10 (.cc):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
times.cc          87KB  ██████████████████████ 日付/時間の複雑さ
amount.cc         70KB  █████████████████     精密演算の複雑さ
report.cc         69KB  █████████████████     100+オプション
xact.cc           65KB  ████████████████      残高チェック・ロット
filters.cc        55KB  █████████████         30+フィルタ実装
textual_xacts.cc  44KB  ███████████           取引パーサ状態機械
utils.cc          36KB  █████████             ユーティリティ群
op.cc             35KB  ████████              AST評価・コンパイル
value.cc          31KB  ████████              動的型システム
session.cc        25KB  ██████                セッション管理

ファイルサイズ TOP 10 (.h):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
value.h           80KB  ████████████████████  型プロモーション全定義
report.h          57KB  ██████████████        全オプション宣言
filters.h         55KB  █████████████         全フィルタ型宣言
amount.h          40KB  ██████████            精密演算API
utils.h           36KB  █████████             ユーティリティ宣言
times.h           34KB  ████████              時間型宣言
post.h            22KB  █████                 拡張データ含む
account.h         20KB  █████                 拡張データ含む
op.h              18KB  ████                  ASTノード型
commodity.h       16KB  ████                  商品定義
```

---

## 4. LIM packages/engine との対応

```
Ledger src/              LIM packages/engine/src/
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

journal.h + xact.h       ledger/
+ post.h                   createJournalEntry
                            listJournalEntries
                            validateJournalLines
                            bulkReverse

account.h                (ledger_account テーブル @repo/db)

amount.h + balance.h     BIGINT amount (最小通貨単位)
                         account_balance キャッシュ

value.h                  TypeScript union type

expr.h + op.h +          query/
parser.h + query.h         getTrialBalance
                            getProfitAndLoss
                            getBalanceSheet
                            getCashFlowStatement

filters.h + chain.h     (各レポート関数内のSQL WHERE/GROUP BY)

report.h/cc              query/ + API routes

textual.cc               ingestion/
                            ManualAdapter
                            syncBankAccount

auto_xact_t              judgment/
                            matchRule
                            matchHistory
                            inferFromAI

period_xact_t            contract/ + accrual/

commodity.h +            fx/
history.h +                calculateRevaluation
pool.h                     upsertRate

session.h                (Hono middleware + company guard)

global.h + main.cc       apps/api/src/index.ts

format.h                 (React コンポーネント in apps/web/)

timelog.h                (なし — LIMは勤怠管理を別立て)

（Ledgerにないもの）
                         judgment/learner   学習エンジン
                         nl/                自然言語仕訳
                         scenario/          What-if分析
                         event/             イベントソーシング
                         reconciliation/    銀行消込
                         invoice/           請求書
                         expense/           経費精算
                         payroll/           給与計算
                         tax/               消費税・源泉
                         worker/            人事・派遣
                         ai/                AIランタイム
```

---

## 5. Ledger のビルドシステム

```
ビルド方法:
━━━━━━━━━

1. acprep（推奨）
   ./acprep dependencies     # 依存インストール
   ./acprep update --output=build  # 設定+ビルド
   ./acprep opt/debug/gcov   # 各種ビルド

2. CMake（手動）
   mkdir build && cd build
   cmake .. [-DUSE_PYTHON=ON] [-DUSE_SANITIZERS=ON]
   make -j$(nproc)

3. テスト
   cd build && ctest          # 全テスト
   ctest -R baseline          # カテゴリ指定
   ctest -R 2413              # Issue番号指定

必須依存:
  CMake 3.16.2+
  Boost 1.72+ (filesystem, regex, date_time, python)
  GMP / MPFR (無限精度演算)

オプション:
  Python 3.10+ (バインディング)
  GPGme (暗号化)
  Doxygen (API ドキュメント)
```

---

## 6. テスト構造の詳細

```
test/
├── baseline/          300+ ゴールデンテスト
│   ├── opt-*.test     オプション別テスト
│   └── cmd-*.test     コマンド別テスト
│
├── regress/           3000+ 回帰テスト
│   ├── 2413.test      Issue番号で命名
│   ├── 1036.test      ↓
│   ├── 012ADB60.test  ハッシュ命名もあり
│   └── *_py.test      Python依存テスト
│
├── manual/            特殊セットアップ
├── python/            Pythonバインディング
├── unit/              C++ ユニットテスト
│
├── RegressTests.py    テストランナー
├── CheckBaselineTests.py
├── LedgerHarness.py   テストフレームワーク基盤
│
└── input/             テスト用入力ファイル
    └── sample.dat     サンプル元帳
```

テストは `TZ=America/Chicago` 環境で実行。
`.test` ファイル形式はジャーナル + 期待出力の一体型。
