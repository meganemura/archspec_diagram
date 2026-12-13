# archspec_diagram

[Archspec](https://archspecrb.dev) の `Archspec.rb` を Mermaid のフローチャートに変換します。
コンポーネントは枠、許可・禁止された依存関係は矢印、それ以外のルールは枠内のテキストで表します。
`archspec check` と同じ方法で設定を読み込みますが、コードの解析を行わないので高速で、Rails を起動する必要もありません。

```sh
gem install archspec_diagram
```

Ruby 3.4 以降と archspec 1.1.x が必要です。

## 使い方

```sh
archspec_diagram                          # ./Archspec.rb -> Mermaid on stdout
archspec_diagram path/to/app              # a directory works; uses its Archspec.rb
archspec_diagram -f markdown -o ARCHITECTURE.md
archspec_diagram -f html -o arch.html && open arch.html
archspec_diagram --focus billing -d LR    # one component and its neighbours
archspec_diagram --detail reasons         # names | rules (default) | reasons
```

エラーはバックトレースを付けず、標準エラー出力に 1 行で表示します。
終了ステータスは成功時が 0、設定や入出力の問題（`archspec_diagram: could not load Archspec.rb: undefined local variable or method 'modles'`）が 1、使い方の誤り（`archspec_diagram: unknown format: svg (expected mermaid, markdown or html)`）が 2 です。

### オプション

| オプション | 値 | 既定値 | 説明 |
| --- | --- | --- | --- |
| `-f`, `--format` | `mermaid`, `markdown`, `html` | `mermaid` | `mermaid` は GitHub、Notion、`mmdc` に貼り付ける図のみ、`markdown` は見出し、コードブロック、凡例の表、`html` は jsDelivr から Mermaid 11.4.1 を読み込む単独のページを出力します。 |
| `-d`, `--direction` | `TB`, `BT`, `LR`, `RL` | `TB` | 図の向き。 |
| `--detail` | `names`, `rules`, `reasons` | `rules` | `names` はコンポーネントと矢印のみ、`rules` はセレクターとルールも表示し、`reasons` はすべての `because:` の文も表示します。 |
| `--focus` | コンポーネント名 | なし | 指定したコンポーネントと、その入出力の矢印で直接つながるコンポーネント、プロジェクト全体のルールだけを残します。 |
| `-o`, `--output` | ファイル | 標準出力 | 一時ファイルに書き込んでから名前を変更するので、失敗しても以前の図が残ります。 |
| `-v`, `--version`, `-h`, `--help` | | |  |

### Ruby から使う

```ruby
ArchspecDiagram.render("Archspec.rb", format: :markdown, direction: :LR, detail: :rules, focus: :billing)
```

`render` は String を返します。
オプションの誤り、設定ファイルの欠落、読み取り不能、内容の誤り、空の設定、未定義の `focus` など、入力に起因するエラーでは 1 行のメッセージを伴う `ArchspecDiagram::Error`（`ArchSpec::Error` のサブクラス）が発生します。
次はコミット済みの図が古くなると失敗するテストです。

```ruby
assert_equal File.read("docs/architecture.mmd"), ArchspecDiagram.render("Archspec.rb")
```

描画は宣言順に従い、設定が同じなら常に同じ図が得られます。

## 図の読み方

| Archspec.rb の記述 | 図での表現 |
| --- | --- |
| `component :x, in:, except:, namespace:, constants:, descendants_of:` | `x` という枠にセレクターを小さく表示。セレクターが重なることがあるため枠は入れ子にしません。 |
| `architecture :name` / `preset :name` | 呼び出しで宣言したコンポーネントをラベル付きのグループで囲み、全体のルールは「project-wide」の注記に表示。同じ呼び出しが 2 回あれば別々のグループにします。 |
| `can_only_use` | 許可された各コンポーネントへの緑の矢印と「uses only: ...」または「uses no other component」。 |
| `cannot_use` | 先端が × の赤い破線矢印に「cannot use」と表示。 |
| `can_only_be_used_by` | 利用側からの太い青の矢印に「only consumer」と表示し、「used only by: ...」の行を追加。同じ組に `can_only_use` もあれば「only consumer」と記した緑の矢印 1 本に統合。 |
| `cannot_reference_constants` | 各定数を赤い六角形で示し、「cannot reference」と記した赤い破線矢印で接続。 |
| `must_be_empty` | 薄い破線の枠に「must be empty」と表示。 |
| `no_cycles`, `method_names.matching(...)` （コンポーネント指定なし） | 最上位では「project rules」、プリセット内では「project-wide」という破線の注記。 |
| `cannot_call`, `cannot_define`, `cannot_instantiate_and_invoke`, `cannot_reference_includers`, `must_implement`, `must_implement_one_of`, `public_api`, `method_names.matching(...)` （コンポーネントに指定） | コンポーネントの枠内に 1 行で表示。 |
| `because:` | `--detail reasons` でルールの下に斜体で表示。矢印だけのルールでは矢印に表示。 |
| ルールが参照する未宣言のコンポーネント | 破線の枠。 |
| archspec_diagram が認識しないルールオブジェクト (`rule obj`) | 共通の形式「rule <id>」で表示。 |
| `root`, `source`, `ignore`, `todo` | 表示しません。 |

各ルールの文言は `lib/archspec_diagram/clauses.rb` にあり、archspec のルールクラスごとにデコーダーを定義しています。
新しいルールクラスに対応するデコーダーがなければ `test/rule_coverage_test.rb` が失敗します。
Mermaid の構文（ID、エスケープ、矢印、スタイル）はすべて `flowchart.rb` にまとめています。

## 出力例

すべての命令を使った `test/fixtures/kitchen_sink/Archspec.rb` から、`archspec_diagram test/fixtures/kitchen_sink` で生成した図です。

```mermaid
flowchart TB
  subgraph g0["architecture :modular_monolith, components: {…}, allow: {…}, public: {…}"]
    c0["<b>billing</b><br/><small>in: packs/billing/**/*.rb</small><br/>uses only: shared<br/>public API: packs/billing/app/public/**/*.rb; constants Billing::Api; namespace Billing::Public"]
    c1["<b>catalog</b><br/><small>in: packs/catalog/**/*.rb</small><br/>uses only: shared"]
    c2["<b>shared</b><br/><small>in: packs/shared/**/*.rb</small><br/>uses no other component<br/>used only by: billing, catalog, services"]
    n_g0["<b>project-wide</b><br/>no cycles among: billing, catalog, shared"]:::note
  end
  c3["<b>my-engine</b><br/><small>in: engines/my-engine/**/*.rb</small>"]
  c4["<b>controllers</b><br/><small>in: app/controllers/**/*.rb</small><br/>uses only: models, services"]
  c5["<b>models</b><br/><small>in: app/models/**/*.rb</small><br/><small>except: app/models/legacy/**/*.rb</small><br/>cannot call find_by_sql on ActiveRecord::Base or its subclasses<br/>instance methods matching /\Awith_(?#lt;base#gt;.+)/: require without_%{base}<br/>class methods matching /\Aget_/: forbidden, except get_started"]
  c6["<b>services</b><br/><small>in: app/services/**/*.rb</small><br/>cannot call render, redirect_to, params, session<br/>cannot call puts (bare calls only)<br/>cannot do Thing.new(...).call"]
  c7["<b>records</b><br/><small>descendants of: ApplicationRecord</small><br/>cannot define call"]
  c8["<b>commands</b><br/><small>namespace: Commands</small><br/>must implement #35;call (arity 1, keywords: actor)<br/>must implement one of .perform, .call"]
  c9["<b>model_concerns</b><br/><small>in: app/models/concerns/**/*.rb</small><br/>cannot reference its includers"]
  c10["<b>end</b><br/><small>in: app/end/**/*.rb</small><br/>must be empty"]:::empty
  c11["<b>legacy</b><br/><small>constants: OldReport, OldExport</small><br/>instance methods matching /\Aold_(?#lt;x#gt;.+)/: require new_%{x} on models (class side)"]
  c12["<b>ghost</b>"]:::undeclared
  n_top["<b>project rules</b><br/>no cycles among: controllers, models, services"]:::note
  subgraph g1["preset :ruby_conventions"]
    n_g1["<b>project-wide</b><br/>instance methods matching /\A(get|set)_/: forbidden<br/>instance methods matching /\Ais_/: forbidden<br/>class methods matching /\A(get|set)_/: forbidden<br/>class methods matching /\Ais_/: forbidden"]:::note
  end
  k0{{"ActionController"}}:::constant
  k1{{"ActionView"}}:::constant
  c0 -->|"only consumer"| c2
  c1 -->|"only consumer"| c2
  c4 --> c5
  c4 --> c6
  c5 -.-x|"cannot use"| c4
  c5 -.-x|"cannot reference"| k0
  c5 -.-x|"cannot reference"| k1
  c6 ==>|"only consumer"| c2
  c11 -.-x|"cannot use"| c12
  linkStyle 0,1,2,3 stroke:#2f9e44,stroke-width:2px
  linkStyle 4,5,6,8 stroke:#e03131,stroke-width:1.5px,stroke-dasharray:5 4
  linkStyle 7 stroke:#1971c2,stroke-width:2px
  classDef note fill:none,stroke-dasharray:2 2
  classDef empty stroke-dasharray:4 3,opacity:0.6
  classDef undeclared stroke-dasharray:2 2,fill:none
  classDef constant fill:none,stroke:#e03131,color:#e03131
```

## 開発

```sh
ruby -Itest -e 'Dir["test/*_test.rb"].each { load _1 }'
MMDC=path/to/mmdc ruby -Itest test/render_test.rb   # also checks the golden diagrams parse
UPDATE_GOLDEN=1 ruby -Itest test/render_test.rb     # rewrite test/golden after an intended change
```

`test/property_test.rb` では [hegeltest](https://github.com/meganemura/hegel-ruby) で 2 つの性質を検証します。
1 つ目はラベルに Mermaid 構文が残らず、エスケープを解除すると元の文字列に戻ることです。
2 つ目は各コンポーネントが 1 ノードに対応し、各辺が 2 ノードを結ぶことです。
hegeltest には Ruby 3.4 以降が必要なため、それより古い Ruby ではこのテストをスキップします。
Ruby 4.0 では [bulldogger](https://github.com/meganemura/bulldogger) も読み込み、失敗ごとにフレーム内の値とともに `tmp/bulldogger/` に記録し、記録先と再実行コマンドを表示します。
各性質の反例はテスト名ごとに `.hegel/` に保存されるので、再実行時には同じ反例から試します。

`test/golden` の比較用の図は、`test/fixtures/upstream` に同梱した archspec 本体、fizzy、mastodon、discourse、rails_app フィクスチャの Archspec.rb と、上記の kitchen_sink から生成しています。

## ライセンス

MIT.

[English](README.md)
