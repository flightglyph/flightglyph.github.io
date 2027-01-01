# Flightglyph — 航跡データの加工方法

Flightglyph の画像・動画は、[ADSB.lol](https://www.adsb.lol/) の公開アーカイブ（[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/)）を加工して作っています。
ODbL 1.0 第 4.6 条に基づき、元のデータからの加工方法をここに示します。

## 1. 取得

- ADSB.lol の公開アーカイブ [globe_history](https://github.com/adsblol/globe_history_2026)（1 日 = 1 リリース、UTC の日付）の `traces/`（機体ごとの 1 日の軌跡）を使う
- 空港から指定の半径（標準 30 海里）に入った点と、指定の時間帯の点だけを取り出す
- **位置は補間しない。** アーカイブに記録された点だけを、5 秒ごとのスナップショットにまとめる（同じ機体が 5 秒の中に複数あれば最後の点）
- 使ったリリース名（例: `v2026.12.30-planes-readsb-prod-0`）を、作品の投稿文に記載する

## 2. 選別（機体自身が放送した ADS-B だけを使う）

項目は readsb の形式（[README-json.md](https://github.com/wiedehopf/readsb/blob/dev/README-json.md)）。

1. 位置の出どころが `adsb_icao`・`adsb_icao_nt`・`adsb_other` の点だけを残す。`mlat`・`tisb_*`・`adsr_*`・`adsc`・`mode_s`・`other` は捨てる
2. 次の機体は使わない
   - `dbFlags` の 1（軍用）・4（PIA）・8（LADD）
   - 日本の ICAO アドレス帯（0x840000–0x87FFFF）で、登録記号が JA で始まらない機体。登録記号がなく型式が自衛隊・公用機の機体
   - 米軍の ICAO アドレス帯（0xADF7C8–0xAFFFFF）の機体
   - 地上車両など（`category` が C で始まる）、型式が GND・TWR・SERV・BALL

## 3. 使う項目

各点から次の項目を取り出す:
時刻、ICAO アドレス、便名、緯度、経度、気圧高度、地上フラグ、GNSS 高度、対地速度、針路、昇降率（気圧、なければ GNSS）、型式、登録記号、機体区分。

## 4. 加工

1. 機体ごとに時刻順に並べ、15 分以上途切れたら別の区間にする
2. 高度 14,000 ft 未満は、気圧規正値が記録されていればそれで補正する（高度 + (気圧規正値 − 1013.25) × 27.3 ft）
3. 空港の「地上」の範囲（滑走路端の最遠点 + 1.5 km）の中で、地上 → 空中に変わった時刻を離陸、空中 → 地上を着陸とする。地上の点が取れない場合は、空港の近くで低く上昇・下降している区間の始め・終わりから推定する
4. 滑走路は、離陸直後・着陸直前の点の並びの方位から推定する
5. 発着地は、便名から [VRS standing data](https://github.com/vradarserver/standing-data)（CC0 1.0）の路線を引いた推定値
6. 座標は、空港の基準点からの東・北の距離（m）と、平均海面からの高度（m）に変換する

## 5. 作品

- 画像・動画は ODbL の「Produced Work」。出典（ADSB.lol と ODbL、URL つき）を画面の下端と投稿文に入れる
- 航空会社の運航便でない機体（運航会社が分からないもの）は、登録記号を出さない
- 線の色（航空会社・距離・機体サイズ・機種など）は見分けるための目安で、各社の公式の色ではない
