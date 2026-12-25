---
title: "OSI から名前を変えた気になるあのこ、Apache Ossie について調べる"
emoji: "📐"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["ossie", "dbt", "semanticlayer", "datamodeling", "llm"]
published: true
---

# これは何？

- 指標の定義を YAML で書くための仕様、Apache Ossie（以下 Ossie）を私 tenajima が詳しく知りたくて、仕様書を読んでまとめたものです
- 読んだのは GitHub の [apache/ossie](https://github.com/apache/ossie) の 2026 年 12 月 19 日時点のコミットです。仕様のバージョンは `0.3.0.dev0`（ドラフト）です
- 仕様はまだ頻繁に変わっています。この記事の内容も、読む時期によっては古くなっているはずです

流れは次のとおりです。

1. 困っていること
2. Ossie が解こうとしている課題
3. ossie.yaml の中身
4. 使う前に知っておきたいこと
5. 他の選択肢との違い
6. 今後やろうとしていること

# 困っていること

データ基盤を運用していると、同じ言葉が人やテーブルによって違う意味で使われている場面によく出会います。

例えば EC サイトの「注文点数」ひとつ取っても、

- 注文時に注文された点数なのか、欠品を除いて実際に配達時に届けた点数なのか
- 日付は注文日で切るのか、届けた日で切るのか

といった違いがあり、どれを使うかで数字が変わります。

dbt のモデルの yml には列ごとの description が書けます。ただ、dbt の Semantic Layer を使っていなければ、「指標」という単位で定義を書く場所はありません。「点数と聞かれたら、注文点数と届けた点数のどちらを使うか」を書いておく場所がないわけです。

最近はこれに、LLM に SQL を書かせる場面が加わりました。Claude などに分析を頼むと、列の description を読んでそれらしい SQL を書いてくれます。ただ、定義の違いには気づかないまま数字を出してきます。人に聞いても LLM に聞いても答えがぶれる、という状態です。

指標の定義を「名前・式・言い換え・注意書き」つきで 1 か所に置き、人も LLM も同じものを読めるようにしたい。その書き方を探していて見つけたのが Ossie です。

# Ossie が解こうとしている課題

https://ossie.apache.org/

## ひとことで言うと

Ossie は、データセット（テーブル）・指標・テーブル同士の関係（どの列で JOIN するか）を YAML / JSON で書くための仕様です。BI ツールやセマンティックレイヤー、AI エージェントの間で、指標の定義を受け渡せるようにすることを目指しています。

README では、解きたい課題を次のように書いています。

- 同じ KPI が、ツールごとに違う定義になっている
- チームが、定義の食い違いを手で突き合わせるのに大きな手間をかけている
- AI エージェントが、ばらばらな業務ロジックをもとに、当てにならない答えを出す

3 つ目は、まさに上で書いた困りごとです。

## 経緯

| 時期 | できごと |
| --- | --- |
| 2025 年 9 月 | Snowflake が Open Semantic Interchange（OSI）として発表 |
| 2025 年 12 月 | OSI として `0.1.1` をリリース（spec.md の Version History では「Initial release」） |
| 2026 年 6 月 | Apache Incubator 入り |
| 2026 年 7 月 | Incubator 入りと、Apache Ossie への改名を告知 |
| 2026 年 12 月時点 | `0.3.0.dev0` を開発中。Apache としてのリリースはまだない |

ライセンスは Apache 2.0 です。仕様の議論には、Snowflake・Databricks・dbt Labs・Salesforce・Cube・ThoughtSpot・Starburst・Lightdash などの企業が参加しています。

## 定義の受け渡しだけでなく、クエリの結果も揃えようとしている

旧名の Open Semantic Interchange の Interchange は「受け渡し」の意味です。あるツール（例えば dbt）で書いた指標の定義を、共通の形式を経由して別のツール（例えば Snowflake や BI ツール）に持っていけるようにする、というのが最初の狙いでした。

今はそれに加えて、「その定義をどうクエリすれば、どのエンジンでも同じ答えになるか」まで決めようとしています。仕様は 4 つのレイヤーに分かれています。

| レイヤー | 名前 | 中身 | 状態 |
| --- | --- | --- | --- |
| 1 | Model Definition | ossie.yaml の形式と、expression に書ける SQL の文法 | ドラフト（0.3.0.dev0） |
| 2 | Relational Query Interface | モデルを SQL のテーブルとして見せ、指標を `AGG()` で集計する | ドラフト |
| 3 | Wide Table Query Interface | ディメンション・指標・絞り込みを指定すると、結合はエンジンが決める | ドラフト |
| 4 | Ontology | SQL では表しにくいエンティティや知識グラフの概念 | ドラフトの仕様がある（レイヤー 1〜3 とは別のチームが担当） |

レイヤー 2 の目的は、結合したときの集計の重複を防ぐことです。例えば「注文」と「注文明細」を結合してから注文金額を `SUM` すると、明細の数だけ金額が重複して数えられます（fan-out）。レイヤー 2 では指標を `AGG(orders.total_revenue)` のように呼び出し、エンジンが指標ごとに元の行で集計するので、重複が起きないことを保証します。考え方は論文 [Measures in SQL](https://arxiv.org/abs/2406.00251) に基づいています。

ただし、レイヤー 2・3 はまだドラフトです。クエリを実行する実装は、ecosystem のページに DuckDB 向けの参照実装 `duckdb-ossie` などがいくつか載っています。ただ、BigQuery で動くと明記されたものは、私が確かめた範囲では見つかりませんでした。BigQuery を使っている私にとって、今の時点で使えるのはレイヤー 1 の「定義を書く形式」の部分です。

# ossie.yaml の中身

ここからはレイヤー 1、つまり ossie.yaml の書き方です。

## 全体の形

1 ファイルに 1 つの semantic model を書きます。

```yaml
version: 0.3.0.dev0
name: ecommerce          # モデルの名前
description: EC の注文と顧客の分析用モデル
ai_context:              # LLM 向けの注意書き
  instructions: 金額は税抜き・円。期間の指定がなければ注文日で絞る
datasets:                # テーブル（必須・1 つ以上）。中身は次の節で書く
  - name: orders
    source: sales.public.orders
relationships: []        # テーブル同士の関係（JOIN の条件）
metrics: []              # 複数のテーブルにまたがる指標
nonportable_extensions: []  # ツール固有の情報
```

必須なのは `version`・`name`・`datasets` の 3 つだけです。

## datasets

ファクトやディメンションのテーブル 1 つに、dataset を 1 つ書きます（BigQuery ならテーブルにあたるものです）。

```yaml
datasets:
  - name: orders
    source:
      kind: table
      identifier: [my-project, mart, fct_orders]
    primary_key: [order_id]
    unique_keys:
      - [order_number]
    description: 1 行 1 注文
    ai_context:
      synonyms: [注文, 受注, オーダー]
    fields: [...]
    metrics: [...]
```

- `source` は文字列（`sales.public.orders` やクエリ）か、`kind: table` のオブジェクトで書きます。オブジェクトの場合、`identifier` は名前を部分ごとに分けたリストで、BigQuery なら `[プロジェクト, データセット, テーブル]` になります
- `primary_key` と `unique_keys` には、テーブルの列名ではなく、下で宣言する **field の名前** を書きます

## fields

dataset の列を宣言します（BigQuery ならカラムにあたるものです）。テーブルのカラムをそのまま指すことも、式で作ることもできます。

```yaml
fields:
  - name: order_id
    expression:
      sql: order_id
    datatype: String
    description: 注文の ID
  - name: ordered_on
    expression:
      sql: CAST(ordered_at AS DATE)
    datatype: Date            # Date 系の型なら、時間のディメンション扱いになる
    display_name: 注文日
  - name: amount_excl_tax
    expression:
      sql: amount - tax
    datatype: Decimal
    ai_context:
      synonyms: [税抜き金額]
```

- `expression:` の下の `sql:` には、カラムをそのまま書くか、`amount - tax` のように 1 行ごとに計算する式を書きます。`SUM` や `COUNT` のような集計関数は使えません（集計は後で書く metric の側に書きます）
- `datatype` は `String`・`Integer`・`Decimal`・`Float`・`Boolean`・`Date`・`Time`・`DateTime`・`DateTimeTz`・`Opaque` のどれかです
- `dimension.is_time` は「時間の軸として使うか」の印です。省略すると、`datatype` が日付・時刻の型なら `true` になります。監査用の `created_at` のように、型は日時でも時間の軸にしたくない列は `is_time: false` を書きます

## 式に書く名前は、カラム名か field 名か

field の名前は、テーブルのカラム名と同じでなくてもかまいません。例えば下の例では、カラム `o_orderkey` を `order_id` という名前の field にしています。

そのため、式やキーに書いた名前が「テーブルのカラム名」なのか「ossie.yaml で付けた field 名」なのかを区別する必要があり、どこに書いた名前がどちらを指すかが仕様で決まっています。

| 段階 | 何か | 誰が参照できるか |
| --- | --- | --- |
| source の列 | テーブルの実際のカラム。ossie.yaml には宣言しない | field の式、dataset の metric（`source.列名` と書く） |
| field | dataset で宣言した列。dataset の公開された窓口 | key、relationships、metric |
| metric | 集計の式 | モデル直下の metric から、dataset の中の metric を `AGG()` で呼ぶときだけ |

view の `SELECT` 句が `FROM` の列しか参照できないのと同じで、field の式はテーブルの列を、metric の式は field を参照します。field を宣言していない dataset は、外から何も参照できません。

```yaml
datasets:
  - name: orders
    source: sales.public.orders   # 列: o_orderkey, o_custkey, o_totalprice
    primary_key: [order_id]       # field の名前。o_orderkey ではない
    fields:
      - name: order_id
        expression:
          sql: o_orderkey         # ここは source の列
      - name: total_amount
        expression:
          sql: o_totalprice
metrics:
  - name: total_revenue
    expression:
      sql: SUM(orders.total_amount)   # field を参照する。SUM(orders.o_totalprice) は誤り
```

今のバージョンでは、次のことはできません。

- field の式から別の field を参照する
- metric の式から別の metric を参照する（後で書く `AGG()` を除く）
- dataset の source に別の dataset を指定する

## metrics は 2 か所に書ける

指標は、dataset の中にも、モデルの直下にも書けます。

| | dataset の中（dataset-scoped） | モデルの直下（model-scoped） |
| --- | --- | --- |
| 何のため | 1 つの dataset で完結する集計 | 複数の dataset にまたがる集計 |
| 式で参照するもの | その dataset の field を名前だけで（`SUM(amount)`）。source の列は `source.列名` | `dataset.field` の形で、どの dataset の field でも |
| 外からの呼び方 | `orders.total_amount` | `revenue_per_customer` |

```yaml
datasets:
  - name: orders
    # ...
    metrics:
      - name: total_amount
        display_name: 売上
        expression:
          sql: SUM(amount_excl_tax)       # 名前だけで field を参照
        datatype: Decimal
        ai_context:
          synonyms: [売上, 売上高]
      - name: order_count
        expression:
          sql: COUNT(DISTINCT order_id)

metrics:
  - name: revenue_per_customer
    display_name: 顧客あたり売上
    expression:
      sql: AGG(orders.total_amount) / COUNT(DISTINCT customers.customer_id)
    ai_context:
      instructions: 注文のある顧客だけで割る。全会員数ではない
```

model-scoped の metric から dataset-scoped の metric を使うときは、`AGG(dataset.metric)` と書きます。`orders.total_amount` をそのまま書くのは誤りです。`AGG` は「定義済みの指標を、このクエリの文脈で集計する」関数で、レイヤー 2 の考え方がここに入っています。

dataset の中の metric 名と field 名は同じ名前空間なので、重ねることはできません。

## relationships

dataset 同士を等号で結合する条件です。

```yaml
relationships:
  - name: orders_to_customers
    from: orders
    to: customers
    from_columns: [customer_id]   # orders の field
    to_columns: [customer_id]     # customers の field
    cardinality: ManyToOne        # 省略すると ManyToOne
```

- `from_columns`・`to_columns` という名前ですが、中身はテーブルの列名ではなく field の名前です
- 複合キーは `[product_id, variant_id]` のように並べます
- `cardinality` は `ManyToOne`・`OneToMany`・`OneToOne` の 3 つです。多対多は書けません
- `cardinality` は情報として書くだけです。結合の種類（INNER / LEFT）や参照整合性までは決めません

## ai_context

LLM に向けた情報を書く欄で、モデル・dataset・field・metric・relationship のどこにでも置けます。私が Ossie に一番期待しているのはここです。

```yaml
ai_context:
  instructions: 「点数」と聞かれたら、注文点数か届けた点数かを確かめる
  synonyms: [注文点数, 受注点数]
  examples:
    - 先月の店舗別の注文点数は？
```

文字列 1 つでも書けます（`ai_context: "注文, 受注"`）。仕様が推奨しているキーは `instructions`・`synonyms`・`examples` の 3 つです。

## extended_metadata

クエリの結果を変えない補足の情報です。field と metric に書けます。

| プロパティ | 書ける場所 | 中身 |
| --- | --- | --- |
| `group_labels` | field、metric | フィールド一覧でのフォルダ分け |
| `hidden` | field、metric | 一覧に出さない（アクセス制御ではない） |
| `desired_direction` | metric | `higher_is_better`・`lower_is_better`・`neutral` |
| `default_aggregation` | field | 既定の集計（`sum`・`count_distinct`・`none` など） |
| `default_time_granularity` | field | 既定の時間の粒度（`day`〜`year`、`auto`） |

`customer_id` のような数値の ID に `default_aggregation: none` を書いておくと、「ID を勝手に SUM しない」と伝えられます。

## expression に書ける SQL の文法（OSSIE_SQL_2026）

`expression:` の下の `sql:` に書く SQL は、`OSSIE_SQL_2026` という Ossie 独自の SQL のサブセットです。ANSI SQL:2003 Core をもとに、BI で使う関数（集計、日付、文字列、数学）を決めています。

エンジンごとに挙動が違う関数は、どう動くかを仕様で決めています。例えば次のとおりです。

| 式 | Ossie での決まり |
| --- | --- |
| `5 / 2` | 2.5（整数同士でも真の割り算） |
| `ROUND(x, d)` | ちょうど中間の値は 0 から遠い方へ丸める（`ROUND(2.5, 0)` は 3、`ROUND(-2.5, 0)` は -3） |
| `EXTRACT(DAYOFWEEK FROM ...)` | ISO 8601 の番号（月曜が 1、日曜が 7） |
| `DATEDIFF(month, DATE '2015-12-31', DATE '2016-01-01')` | 1（境界をまたいだ回数を数える） |
| `GREATEST`・`LEAST` | 引数に NULL があれば NULL |

BigQuery の `SAFE_DIVIDE` のような方言の式も書けますが、それは `nonportable_dialects` に入れます。

```yaml
expression:
  sql: SUM(orders.sales) / COUNT(DISTINCT orders.customer_id)
  nonportable_dialects:
    - dialect: BIGQUERY
      expression: SAFE_DIVIDE(SUM(orders.sales), COUNT(DISTINCT orders.customer_id))
```

仕様上、移植できるのは `sql` だけです。`nonportable_dialects` の中身を Ossie は解釈せず、使う側は無視してもよいことになっています。

## nonportable_extensions

ツール固有の情報（dbt の materialization、Snowflake の warehouse など）を持ち回るための欄です。

```yaml
nonportable_extensions:
  - vendor_name: DBT
    data:
      materialized: table
```

Ossie の本来の意味は、この欄に頼ってはいけないと決められています。読む側は、理解できない `data` も消さずに残す必要があります。

## 検証

リポジトリの `validation/validate.py` で、JSON Schema と意味のチェック（名前の重複、参照先があるか、SQL の構文）ができます。依存は jsonschema・pyyaml・sqlglot です。dataset の中の metric が宣言していない field を指したときや、キー・relationships が宣言していない field を指したときは、ここでエラーになります。ただし、モデル直下の metric が存在しない field を指した場合は、今のところ警告が出るだけで検証は通ります。Pydantic v2 のモデルで読み書きできる Python SDK も同じリポジトリにあります。

# 使う前に知っておきたいこと

## 仕様はドラフトで、破壊的変更が入っている

`0.3.0.dev0` は「本番で依存しないこと」と spec.md に書かれています。実際に、`0.1.1` からの間に次のような破壊的変更が入りました。

- ルートの `semantic_model` のリストがなくなり、1 ファイル 1 モデルをルートに直接書く形になった。旧形式は受け付けない
- `custom_extensions` → `nonportable_extensions`、`dialects` → `nonportable_dialects` に改名。旧名は受け付けない
- metric の式・キー・relationships が参照するのは、source の列ではなく field になった
- 割り算・丸め・曜日の番号などの意味が決まった

ロードマップには、`Field` を `Dimension` に改名する案や、`Dataset.source` の改名の案も載っています。ファイルを持ち続けるなら、使う仕様のバージョンを固定して、上げるときに書き直す前提で使うことになります。

## 「Ossie にしておけばどこでも読める」は、まだ成り立たない

ツールによって、対応しているバージョンがばらばらです。

| ツール | 対応しているもの |
| --- | --- |
| Ossie 本体（仕様・バリデータ） | `0.3.0.dev0` |
| [ossie-converters](https://github.com/apache/ossie-converters)（dbt・Databricks・Snowflake・GoodData・Salesforce などとの相互変換） | パッケージのバージョンは converter ごとに `0.1.0.dev0`〜`0.3.0.dev0`。出力は `0.3.0.dev0` の形（dbt の converter で確認）。PyPI には未公開 |
| dbt（v1.12。v2 は未対応） | `osi/` 配下の Ossie のファイルを semantic model として読み込める。ただし `0.1.0` と `0.1.1` だけ。dataset の `source` は dbt のモデルを指す必要がある |

dbt は parse のときに、semantic manifest を Ossie の形に変換した `target/osi_document.json` も書き出します。

## BigQuery の上でそのまま実行はできない

Ossie の metric を BigQuery でそのまま実行する仕組みは、見つかりませんでした。ecosystem のページには Google・BigQuery・Looker が出てきません。converter には `bigquery/` がありますが、中身は Ossie から LookML を作る変換と、BigQuery の Property Graph から Ossie を作る変換で、どちらも開発中です。Ossie の metric を BigQuery で実行するものではありません。BigQuery で使うなら、今は LLM か人が式を読んで SQL を書くことになります。

# 他の選択肢との違い

指標の定義を書く方法は、Ossie の他にもあります。

| 方法 | できること | Ossie との違い |
| --- | --- | --- |
| dbt の description・`meta` | 列ごとの説明 | 「指標」という単位がない。LLM 向けの欄もないので、書くなら `meta` に自由に書く |
| dbt Semantic Layer / MetricFlow | 指標の種類（simple・ratio・derived・cumulative・conversion）、時間の粒度、結合キーを定義し、MetricFlow が SQL を組み立てて実行する | **実行して数字を出せる**。言い換えや注意書きの専用の欄はない。dbt 経由で Ossie にも書き出せるが、conversion の指標などは書き出すときに落ちる |
| LookML（Looker） | ディメンション・メジャー・結合を定義し、Looker が実行する | Looker でしか使えない（Looker にロックインされる）。他のツールに受け渡す前提ではない。ossie-converters に Ossie から LookML を作る converter（開発中）はある |
| Cube | セマンティックレイヤーのサーバーとして、API や SQL で指標を返す | 実行エンジンがある。Cube 社も Ossie の仕様の議論に参加している |
| Snowflake Semantic Views、Databricks の Metric Views | ウェアハウスの中に指標の定義を持つ | それぞれのウェアハウスで実行できる。Ossie とは converter で相互に変換する位置づけ |
| 社内の用語集（Markdown など） | 何でも書ける | 機械が読めない。式が実在の列を指しているかを検証できない |

整理すると、Ossie の特徴は次の 3 つです。

- 指標を、名前・式・言い換え・注意書きつきで書ける（`ai_context` がある）
- 特定のツールに依存しない形式で、キーや式が field を正しく参照しているかを検証できる（モデル直下の metric はまだ警告どまり）
- ただし、自分では実行しない。実行して数字を検算したいなら、MetricFlow などのほうが向いている

# 今後やろうとしていること

最後に、自分のチームで試そうとしていることを簡単に書きます。

いきなり全部のテーブルや指標を Ossie で書くのではなく、人の間でも定義がばらけそうな指標から、小さく始めるつもりです。冒頭の「注文点数」と「届けた点数」のように、聞く人によって答えが変わりそうなものを数個だけ選びます。

「小さく」の中身は、例えば次のようなことです。

- ファイルは 1 つだけにして、手で書く。dbt から生成する仕組みはまだ作らない
- 書くのは、指標の式と、`ai_context` の言い換え・注意書きくらいにする。列の説明は dbt の yml に任せる
- 他のツールに変換せず、Claude に定義書としてそのまま読ませる
- 用意する仕組みは、ファイルを変えたときに CI で `validate.py` を回すことだけにする

これで、答えが分かっている質問に対する Claude の正答数が増えるかを見ます。増えなければ、dbt の yml の description に注意書きを足すだけで十分ということなので、Ossie はやめます。

運用の設計や、試した結果は、別の記事に書くつもりです。

# 参考

- [Apache Ossie](https://ossie.apache.org/)
- [apache/ossie（GitHub）](https://github.com/apache/ossie)
  - [core-spec/spec.md](https://github.com/apache/ossie/blob/main/core-spec/spec.md)
  - [core-spec/spec_layers.md](https://github.com/apache/ossie/blob/main/core-spec/spec_layers.md)
  - [core-spec/expression_language.md](https://github.com/apache/ossie/blob/main/core-spec/expression_language.md)
  - [ROADMAP.md](https://github.com/apache/ossie/blob/main/ROADMAP.md)
- [apache/ossie-converters（GitHub）](https://github.com/apache/ossie-converters)
- [Apache Ossie enters the Apache Incubator](https://ossie.apache.org/updates/ossie-enters-apache-incubator/)
- [dbt docs: Ossie semantic models](https://docs.getdbt.com/docs/build/ossie-semantic-models)
- [Hyde and Fremlin, Measures in SQL (arXiv:2406.00251)](https://arxiv.org/abs/2406.00251)
