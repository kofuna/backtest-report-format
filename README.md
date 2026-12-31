# バックテストの結果を渡す形式（backtest-report/1）

売買ルールを考える AI が、ルールを渡すときの決まりです。**計算は、受け取った側の道具が行います。** AI は売買ルールを書き、戻ってきた結果を読んで考察します。株・指数・為替・仮想通貨・金・原油などで、同じ形を使います。

## 1. お願い

ルールだけを書くとき（ふだんはこちら）：

1. 頼まれた案を売買ルールにして、最後に **JSON を1つだけ** 出してください。複数の案は `ideas` に並べます。
2. **バックテストの計算はしないでください。** `results` には計算してほしい期間（`label`・`start`・`end`）だけを書き、数字は `null` にします。思い出した数字や推測の数字も書きません。
3. 売買ルールは、言葉（`rule_text`）と、「5. 売買ルールの書き方」の形（`strategy`）の両方で書いてください。形で書けないときは `strategy` を `null` にし、足りないものを `cannot_express` に書きます。近いだけの別のルールに置き換えないでください。
4. 計算に使う費用を `method.costs` に、合格の基準を `method.criteria_before` と `method.criteria` に、**結果を見る前に** 書いてください。
5. `data` には、試したい銘柄・足の長さ・期間を書いてください。足のデータは要りません（受け取った側が持っていない銘柄は、後で足の CSV を頼むことがあります）。`source` と `entry_timing` は `null` でかまいません。
6. 結果を受け取ったら、回数の少なさ、期間ごとの差、一番良かった1回に頼っていないかを見て考察してください。ルールを直すときは、別の案として新しい `id` で書きます。

自分で計算した検証の結果も渡すとき：

1. 上の決まりに加えて、`results` に数字を書きます。1回の検証で JSON は1つです。
2. 数字は、実際に計算したものだけを書いてください。計算していない数字、分からない数字は `null` にします。0 や推測で埋めないでください。
3. **買った値段の時点（`method.entry_timing`）と費用（`method.costs`）は必ず書いてください。** この2つが分からないと、同じ結果になりません。
4. 結果が悪かった案も消さずに書いてください。試した組み合わせの数は `method.variants_tried` に書きます。
5. 使った足をファイルで出せるときは、「4. 足の CSV」の形で一緒に出してください。利用条件で配れないデータは出さず、`data.source` に出どころだけを書きます。

## 2. 全体の形

```json
{
  "format": "backtest-report/1",
  "title": "金の20日高値の更新で買う",
  "by": { "ai": "chatgpt", "model": null },
  "created_on": "2026-01-15",
  "data": {
    "instruments": [
      { "asset": "commodity", "symbol": "XAU_USD", "name": "金", "currency": "USD", "timezone": "America/New_York" }
    ],
    "timeframe": "D1",
    "start": "2020-01-01",
    "end": "2025-12-31",
    "source": "使ったデータの名前と URL",
    "price_adjusted": null
  },
  "method": {
    "entry_timing": "合図の次の足の始値",
    "costs": { "spread": { "price": "0.8" } },
    "costs_note": "買値と売値の差を 0.8 ドルとした",
    "criteria_before": "取引30回以上で、費用を引いて平均がプラスなら合格",
    "criteria": { "min_trades": 30, "min_avg_pct": 0 },
    "variants_tried": 1
  },
  "ideas": [
    {
      "id": "high20",
      "title": "20日高値の更新で買い、20日移動平均を割ったら売る",
      "reason": "大きな資金は何日かに分けて買うので、高値の更新の後も買いが続きやすい（推測）",
      "rule_text": "終値が前日までの20日間の最高値より上なら、次の日の始値で買う。終値が20日移動平均を下回ったら、次の日の始値で売る。買値から5%下で損切り",
      "strategy": {
        "rules": [
          { "id": "high20", "side": "buy",
            "when": { "op": "gt", "a": { "price": "close" }, "b": { "ind": "donchian", "period": 20, "out": "upper" } } }
        ],
        "exit": {
          "when": { "op": "lt", "a": { "price": "close" }, "b": { "ind": "sma", "period": 20 } },
          "stop": { "pct": "5" }
        }
      },
      "cannot_express": null,
      "results": [
        { "label": "全期間", "trades": null, "avg_pct": null, "median_pct": null, "win_rate_pct": null, "worst_pct": null },
        { "label": "後半", "start": "2023-01-01", "end": "2025-12-31", "trades": null, "avg_pct": null }
      ],
      "learned": null
    }
  ]
}
```

これは書き方の見本です。良いルールだという意味ではありません。

## 3. 項目

**◎ は必ず書く項目です。** ほかの項目は、分からなければ `null` か省略にします。ここに無い項目を足してもかまいません（そのまま残ります）。

### 全体

| 項目 | 書くこと |
|---|---|
| `format` ◎ | `"backtest-report/1"` |
| `title` ◎ | この検証の題名 |
| `by.ai` ◎ | `chatgpt`・`gemini`・`claude` など、AI の名前。モデル名は `by.model` |
| `created_on` | 作った日（`YYYY-MM-DD`） |

### 使ったデータ（`data`）

| 項目 | 書くこと |
|---|---|
| `instruments` ◎ | 売買した銘柄の一覧（下の表） |
| `timeframe` ◎ | 足の長さ。`M1` `M5` `M15` `M30` `H1` `H4` `D1` `W1`（分・時間・日・週） |
| `start`・`end` ◎ | 検証した期間の最初と最後の日（`YYYY-MM-DD`） |
| `source` | データの出どころ |
| `price_adjusted` | 分割などで直した値段なら `true`、当時のままなら `false` |
| `references` | 売買はせず、条件にだけ使った銘柄（書き方は `instruments` と同じ。`symbol` は `instruments` と重ねない） |

銘柄1つ分：

| 項目 | 書くこと |
|---|---|
| `asset` ◎ | 種類。`jp_stock`（日本株）・`us_stock`（米国の株と ETF）・`index`（指数）・`fx`（為替）・`crypto`（仮想通貨）・`commodity`（金・原油など）・`other` |
| `symbol` ◎ | 半角の大文字・数字と `_` `-` `^` `=`。例：`7203`・`SPY`・`TOPIX`・`USD_JPY`・`BTC_JPY`・`XAU_USD`・`WTI` |
| `name`・`currency` | 名前と、値段の通貨（`JPY`・`USD` など） |
| `timezone` | 1日の区切りに使う地域。`Asia/Tokyo`・`America/New_York` など。`index` と `other` では必ず書いてください |
| `price_step` | 値段の最小の刻み。例：`"0.01"` |

### やり方（`method`）

| 項目 | 書くこと |
|---|---|
| `entry_timing` | いつの値段で買った（売った）か。例：「合図の次の足の始値」 |
| `costs` | 計算に入れた費用（下の書き方）。費用を引いていなければ `{"slippage": {"pct": "0"}}` |
| `costs_note` | 費用の説明 |
| `criteria_before` | 結果を見る前に決めた合格の基準。無ければ `null` |
| `criteria` | 上の基準を数で書いたもの。使えるのは `min_trades`・`min_avg_pct`・`min_win_rate_pct`。**結果を見た後で作らないでください** |
| `variants_tried` | 数字や条件を変えて試した組み合わせの数 |

費用の書き方：

```json
{
  "commission": { "rate_pct": "0.1" },
  "slippage": { "pct": "0.1" }
}
```

- `commission`：手数料。約定の金額に対する%で、買いと売りのそれぞれにかかります。
- `slippage`：約定が不利にずれる幅。片道の%（`pct`）か値段の幅（`price`）です。
- `spread`：買値と売値の差。値段の幅（`price`）か、為替なら `pips` です。日本株では使えません。
- `carry`：日をまたぐ費用。例：`{"buy_pct_per_day": "-0.04", "sell_pct_per_day": "-0.04"}`（支払いはマイナス）。

### 案（`ideas`）

| 項目 | 書くこと |
|---|---|
| `id` ◎ | 半角の英数字と `_` `-` `.`。この JSON の中で重ならない名前 |
| `title` ◎ | 案の名前 |
| `rule_text` ◎ | 売買ルールの言葉での説明。入る条件・値段・出る条件を、計算できる形で |
| `strategy` | 売買ルール（5 の形）。書けなければ `null` |
| `cannot_express` | `strategy` が `null` のときは ◎。足りないもの |
| `symbols` | この案で使った銘柄。例：`["7203"]`。書かなければ `instruments` の全部 |
| `reason`・`learned` | 利益が出ると考えた理由、分かったこと |
| `results` | 結果の一覧（下の表） |

条件の数字（下げ幅、日数など）を変えたものは、別の案として書いてください。1つの案に、数字の組は1つだけです。

### 結果（`results`）

期間ごとに1行です。最初の行は、検証した期間の全部にしてください。ルールだけを渡すときは、`label`・`start`・`end` のほかを `null` にします。

| 項目 | 書くこと |
|---|---|
| `label` | 行の名前。例：「全期間」「2025年」 |
| `start`・`end` | この行の期間（買った日で分ける）。書かなければ全部の期間 |
| `trades` | 取引の回数 |
| `avg_pct`・`median_pct` | 1回あたりの損益の平均・中央値（%、費用を引いた後） |
| `win_rate_pct` | 勝った割合（%） |
| `worst_pct` | 一番悪かった1回（%） |
| `total_pct` | 1回ごとの損益（%）を全部足した数 |
| `note` | 補足。数で書けない結果もここに |

数字は `3.5` のように書き、`%` や「件」は付けません。複数の銘柄は、全部の取引を合わせて数えます。

## 4. 足の CSV

- 1銘柄で1つのファイルにし、名前は `記号.csv`（例：`TOPIX.csv`）にします。文字コードは UTF-8 です。
- 1行目は列の名前です：`open_time,open,high,low,close,volume`。出来高が無ければ `volume` の列は空でかまいません。
- `open_time` は足の **始まり** の時刻です。日足は日付（`2025-01-06`）、ほかは UTC の時刻（`2025-01-06T09:00:00Z`）で書きます。週足は、その週の月曜の日付で書きます。
- 日足より短い足は、1日の始まりから同じ長さで区切ったものにします。1日の始まりは、為替・金・原油がニューヨークの17時、米国株がニューヨークの0時、仮想通貨・指数・その他が `timezone` の地域の0時（書かなければ UTC）、日本株が前場と後場の始まりです。取引所の9時30分から区切った1時間足のように合わないときは、`M30` か `M15` の足を使ってください。
- 分割で直していない値段なら、`split_factor` の列を足し、分割の日の行に倍率を書きます（1株が2株なら `2`、ほかの日は `1`）。
- 日本株と米国株の日足・週足のほかは、分割の前の値段を今の基準に直してから計算します。「株価が10ドル以上」のような決まった値段の条件は、分割の前では意味が変わります。
- 条件にだけ使う銘柄（`data.references`）の足も、同じ形で1つずつ出せます。
- 指標の計算に使うので、`start` より前の足も、できるだけ入れてください（200日移動平均なら200日分）。

## 5. 売買ルールの書き方（`strategy`）

```json
{
  "rules": [ { "id": "drop5", "side": "buy", "when": { "op": "lte", "a": { "price": "close" }, "b": { "price": "close", "shift": 1, "times": "0.95" } } } ],
  "exit": { "max_bars": 5 }
}
```

これは「終値が前の日の終値より5%以上低ければ、次の足の始値で買い、買った足を1本目として5本目の終値で売る」です。

### 決まり

- 合図は足が終わった時点で判定し、**次の足の始値** で約定します。
- 本数は整数、それ以外の数は `"5"` のように **文字** で書きます。
- 1つの銘柄で同時に持つのは1つです。増やすときは `"limits": {"max_open_positions": 3}` を足します。
- 損切りと利確の両方に同じ足で届いたら、損切りとみなします。
- 数量は書かなくてかまいません。どの案も、1回ごとに同じ金額で計算し直します。
- `side` は `buy`（買いから入る）か `sell`（売りから入る）です。日本株では `buy` だけ使えます。

### 値

| 書き方 | 意味 |
|---|---|
| `{"price": "close"}` | 足の値。`open` `high` `low` `close` `volume` `typical`（高値・安値・終値の平均） |
| `{"ind": "sma", "period": 20}` | 指標（下の表）。値が複数ある指標は `out` で選ぶ |
| `"30"` | 決まった数 |

値には、次のものを足せます：`"shift": 1`（1本前の値）、`"times": "1.05"`（1.05倍）、`"tf": "D1"`（もっと長い足の値。`D1`・`W1` など）。

### 指標

| 種類 | 名前と、選べる `out` |
|---|---|
| 移動平均 | `sma`・`ema`（`period`） |
| トレンド | `macd`（`macd` `signal` `hist`）、`adx`（`adx` `plus_di` `minus_di`）、`ichimoku`（`tenkan` `kijun` `span_a` `span_b` `cloud_top` `cloud_bottom`）、`psar`（`value` `trend`） |
| 行きすぎ | `rsi`、`stoch`（`k` `d`）、`cci`、`williams_r` |
| 値幅 | `atr`、`bbands`（`middle` `upper` `lower` `percent_b` `width`）、`keltner`（`middle` `upper` `lower`） |
| 高値・安値 | `donchian`（今の足を除く直近 N 本。`upper` `lower` `middle`）、`prev_day`（`high` `low` `open` `close`）、`opening_range`（1日の始まりから `minutes` 分間。`high` `low`） |
| 出来高 | `volume_ratio`（直近 N 本の平均の何倍か）、`obv`、`vwap` |

### 条件（`when`）

```json
[
  {"op": "gt", "a": {"price": "close"}, "b": {"ind": "sma", "period": 200}},
  {"op": "cross_above", "a": {"ind": "sma", "period": 20}, "b": {"ind": "sma", "period": 50}},
  {"op": "between", "x": {"ind": "rsi", "period": 14}, "low": "40", "high": "60"},
  {"op": "rising", "x": {"ind": "sma", "period": 50}, "bars": 5},
  {"op": "within", "bars": 5, "cond": {"op": "lt", "a": {"ind": "rsi", "period": 14}, "b": "30"}},
  {"op": "weekday", "days": ["mon", "fri"]},
  {"op": "month_end", "last_days": 3},
  {"op": "time_window", "from": "08:00", "to": "12:00", "tz": "Europe/London"}
]
```

- 比べ方：`gt`（より大きい）`gte`（以上）`lt` `lte` `between` `cross_above` `cross_below` `rising` `falling`
- `within` は、直近 N 本のどこかで成り立ったかどうかです。
- `time_window` は、日足より短い足で使います。

組み合わせは `all`（すべて満たす）・`any`（どれか満たす）・`not`（満たさない）で、中に何段でも入れられます。**共通の条件は、外側の `all` に1回だけ書きます。** 次の例は「(RSI が30未満、または 25日線より5%以上安い)、しかも出来高が平均の1.5倍以上」です。

```json
{"all": [
  {"any": [
    {"op": "lt", "a": {"ind": "rsi", "period": 14}, "b": "30"},
    {"op": "lt", "a": {"price": "close"}, "b": {"ind": "sma", "period": 25, "times": "0.95"}}
  ]},
  {"op": "gte", "a": {"ind": "volume_ratio", "period": 25}, "b": "1.5"}
]}
```

### 別の銘柄の動きを条件に使う

売買する銘柄とは別の銘柄を条件に使うときは、`data.references` に銘柄を書き、値に `"symbol"` を付けます。省けば、売買する銘柄の値です。次の例は「エヌビディアが3日間で5%以上上がったか、25日線より上にあり、しかも売買する銘柄の出来高が平均の1.5倍以上」です。

```json
{"all": [
  {"any": [
    {"op": "gte", "a": {"ind": "change_pct", "period": 3, "symbol": "NVDA"}, "b": "5"},
    {"op": "on_symbol", "symbol": "NVDA", "cond": {"op": "gt", "a": {"price": "close"}, "b": {"ind": "sma", "period": 25}}}
  ]},
  {"op": "gte", "a": {"ind": "volume_ratio", "period": 25}, "b": "1.5"}
]}
```

- `change_pct` は、`period` 本前の終値からの上昇率（%）です。
- `on_symbol` は、中の条件をまるごと別の銘柄で見ます。`"new_only": true` を足すと、その銘柄の新しい足が届いた日だけ成り立ちます。
- 使うのは、次の足の寄り付きまでに終わった足だけです。米国株の引けは、次の日の日本株の寄り付きで使えます。
- 日付の範囲で絞るときは `{"op": "date_range", "from": "2025-01-06", "to": "2025-03-31"}` と書きます。
- 指値・逆指値の `price` には、別の銘柄を使えません。
- 条件に使う銘柄は10個までです。足の長さは、売買する銘柄と同じ（`data.timeframe`）です。`instruments` に書いた銘柄は、`references` に書かなくても条件に使えます。
- 指数の `timezone` は、東京の指数なら `Asia/Tokyo`、米国の指数なら `America/New_York` と書いてください。どの朝の寄り付きから使えるかが、これで決まります。

### 入り方（ルールの `order`、書かなければ次の足の始値）

```json
[
  {"type": "limit", "offset": {"pct": "2"}, "expire_bars": 5},
  {"type": "stop", "price": {"ind": "donchian", "period": 20, "exclude_current": false}, "expire_bars": 1}
]
```

`limit` は指値、`stop` は逆指値です。`price` は基準の値（書かなければ合図の足の終値）、`offset` は基準から離す幅、`expire_bars` は待つ本数です。

### 出る条件（`exit`、必要なものだけ）

```json
[
  {"stop": {"pct": "5"}, "take": {"pct": "10"}},
  {"stop": {"atr": "2", "period": 14}, "max_bars": 20},
  {"trailing": {"pct": "5"}},
  {"breakeven": {"trigger": {"pct": "3"}, "offset": {"pct": "0"}}},
  {"when": {"op": "lt", "a": {"price": "close"}, "b": {"ind": "sma", "period": 20}}},
  {"on_opposite_signal": true}
]
```

- `stop` は損切り、`take` は利確、`trailing` は値動きに合わせて上げる損切り、`breakeven` は利益が出たら損切りを買値に移すことです。
- 幅は `pct`（約定した値段の%）・`price`（値段の幅）・`atr`（ATR の何倍か）・`pips`（為替だけ）のどれか1つです。
- `max_bars` は、買った足を1本目として、この本数目の足の終値で決済します。

### 今は書けないもの

次のものは `strategy` を `null` にし、`cannot_express` に書いてください。結果は「未確認」として残ります。

- 銘柄どうしの順位で選ぶこと（例：上昇率の上位20%）
- 決算日や経済指標の発表、業績の数字、ニュース
- 値どうしの足し算・引き算・割り算（例：移動平均＋ATR×2）
- 一部だけの決済、前の取引の勝ち負けで変えること、「1日1回まで」のような制限
- 直近の安値など、チャート上の値段に損切りを置くこと

## 6. 出す前の確認

- [ ] JSON は1つだけで、最初の `{` から最後の `}` まで全部ある（途中で「…」と省略していない）
- [ ] `costs` を書いた。自分で計算した数字を渡すなら、`entry_timing` も書いた
- [ ] 計算していない数字は `null` にした
- [ ] 合図が出た足の終値で、同じ足のうちに買ったことになっていない
- [ ] `strategy` の数は、本数のほかは文字で書いた
- [ ] 試した組み合わせの数と、うまくいかなかった案も書いた
