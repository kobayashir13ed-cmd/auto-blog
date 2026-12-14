# 記事の成績の分析（2026-12-14）

確からしさ：**中**　直近28日の表示 445回 / クリック 11回

表示回数合計445・クリック合計11と全体的にまだデータは薄いが、position5〜15位で表示が伸びている記事と、表示がほぼゼロのままの記事に二極化している。見出し構成や文字数の差は小さく、伸びている記事の共通点は『タイトル・見出しに具体的な数値やシチュエーションが入っていること』と『複数の言い回しでクエリに拾われていること』にある。

## 伸びている記事の特徴

- 数値・単位を前面に出した記事はクエリにヒットしやすい（vacuum-quiet-apartment『掃除機 db』『掃除機 デシベル』でimpressions_per_week16.5、panel-heater-wattage-tatami『パネルヒーター 何畳』でimpressions_per_week4.0）
- 台数・場所・人数などシチュエーションを具体化した記事は、1本のキーワードでも複数の言い方で発見されている（wifi-extender-2nd-floorは『2階』『2台』『複数台』など6クエリでimpressions_per_week12.75、kettle-small-quietは『一人暮らし』系4クエリでimpressions_per_week6.0）
- 悩みに直結した言い切り型タイトルはCTRが高い傾向（webcam-backlightはposition6.3でCTR16.7%＝6クリック/36表示、全体平均2.5%を大きく上回る）
- 旧形式（選び方ガイド）の2本もposition5〜7台と悪くなく、本文が短くてもキーワードが刺さっていれば評価されている仮説がある（heating-dry-throat、foot-heater-efficient）

## 伸びていない記事の特徴

- 全51本中17本程度が表示ほぼゼロ（under-bed-storage-dust、blackout-curtain-gap、pollen-bedroom-small等）で、公開から2週間以上経っても需要に当たっていない可能性がある
- position5〜15位の『あと一歩』記事が多いのにクリックがほぼ出ていない（wifi-extender-2nd-floor、mousepad-large-desk、humidifier-tank-capacity-l-runtime、kettle-small-quiet等）。表示はあるのでタイトル・見出しの訴求力不足が疑われる
- 伸びている記事群とそれ以外で本文量・見出し数・FAQ数・商品数にはっきりした差はなく（body_chars 4499 vs 4781、h2_count 10.1 vs 11.0など）、構成量の差が成績を分けているわけではなさそう

## 企画担当への指示

- 企画段階で、タイトルとキーワードに単位・具体的な数値（何畳・何W・何db・何分）を必ず1つ入れる
- キーワード選定時に、場所・人数・台数などシチュエーションを明示した語（2階、一人暮らし、2人暮らし等）を軸に据え、類似表現のサジェストも事前に確認する
- 0表示が続いている記事群（furniture・gadgetの一部）は、公開前にサジェストキーワード調査を強化し、需要の薄いテーマを避ける
- position5〜15位で停滞している記事は、クリックが伸びない理由（タイトルの悩み訴求不足）を仮説として次の企画に反映する

## ライターへの指示

- FAQの1問目は、実際に検索されたフレーズ（例：『掃除機 db』『2階 wifi 中継機』『一人暮らし 電気ケトル』）をできるだけそのままの言い回しで反映する
- 各商品紹介の節には、仕様データの具体的な数値（W数・畳数・dB・ml/h等）を使った用途の説明を必ず1文入れる
- タイトルの前半（キーワード直後まで）に数値・単位を配置し、読者の疑問に即答する形にする（例：『〜は何dBか』『〜は何畳まで』）
- 比較表の数値は本文の見出し直下で一度言葉でも言い換えて説明し、表だけに情報を閉じ込めない
- positionが5〜15位で停滞中の既存記事は、タイトルとディスクリプションの見直し（悩みの言い切り化）を優先的に検討する

## キーワード選びへの指示

- 『〜 何畳』『〜 何db』『〜 何W』など単位＋疑問形のキーワードを優先する
- 『2階』『一人暮らし』『2人暮らし』など居住状況を明示した語を掛け合わせる
- 『〜 どっち』『〜 2台』など選択に迷う場面を表す語を候補に加える
- 季節性（peak_month）はあくまで時期の目安とし、書き方の評価とは切り分けて判断する

## 実際に検索された言い方

- パネルヒーター 何畳
- 掃除機 db
- 掃除機 デシベル
- wi-fi 中継機 2台
- wifiルーター 2階建て おすすめ
- 電気ケトル 一人暮らし
- 電気ケトル おすすめ 一人暮らし
- 二重窓 結露防止シート どっち
- webカメラ 逆光対策
- 換気扇 油汚れ洗剤 最強

## 記事ごとの成績

| 記事 | 公開 | 表示 | 7日あたり | 順位 | 本文字数 | FAQ |
|---|---|---|---|---|---|---|
| vacuum-quiet-apartment | 2026-10-20 | 66 | 16.5 | 8.9 | 5126 | 7 |
| wifi-extender-2nd-floor | 2026-11-05 | 51 | 12.75 | 10.7 | 5047 | 6 |
| webcam-backlight | 2026-10-12 | 36 | 9.0 | 6.3 | 5109 | 4 |
| mousepad-large-desk | 2026-10-28 | 29 | 7.25 | 7.8 | 5457 | 6 |
| window-condensation-sheet-size-cm | 2026-11-20 | 23 | 6.71 | 9.2 | 4916 | 6 |
| humidifier-tank-capacity-l-runtime | 2026-11-18 | 24 | 6.46 | 7.9 | 5175 | 6 |
| kettle-small-quiet | 2026-10-19 | 24 | 6.0 | 15.9 | 4424 | 5 |
| electric-heater-wattage-cost | 2026-11-19 | 21 | 5.88 | 19.2 | 4683 | 6 |
| phone-stand-angle | 2026-11-04 | 22 | 5.5 | 8.0 | 4451 | 6 |
| shoe-rack-narrow | 2026-11-11 | 19 | 4.75 | 8.6 | 4579 | 6 |
| panel-heater-wattage-tatami | 2026-11-23 | 12 | 4.0 | 7.3 | 5325 | 6 |
| heating-dry-throat | 2026-09-25 | 16 | 4.0 | 5.4 | 2974 | 5 |
| static-electricity-winter | 2026-10-05 | 15 | 3.75 | 8.1 | 3479 | 4 |
| printer-newyear-cards | 2026-09-23 | 10 | 2.5 | 6.6 | 5233 | 6 |
| foot-heater-efficient | 2026-09-22 | 9 | 2.25 | 6.9 | 2744 | 5 |
| range-hood-grease | 2026-10-02 | 8 | 2.0 | 26.1 | 3541 | 4 |
| sdcard-burst-write | 2026-11-03 | 7 | 1.75 | 3.7 | 4224 | 6 |
| monitor-arm-thick-desk | 2026-09-21 | 7 | 1.75 | 8.6 | 5812 | 7 |
| desk-light-shadow | 2026-10-30 | 5 | 1.25 | 9.0 | 5138 | 6 |
| charger-multi-port | 2026-10-27 | 5 | 1.25 | 12.2 | 4994 | 6 |
| bookshelf-earthquake | 2026-10-15 | 5 | 1.25 | 9.2 | 3923 | 5 |
| air-purifier-filter-cost | 2026-10-06 | 4 | 1.0 | 9.0 | 3636 | 4 |
| kotatsu-small-room | 2026-09-28 | 4 | 1.0 | 9.0 | 5013 | 7 |
| humidifier-output-mlh-tatami | 2026-11-16 | 3 | 0.75 | 5.0 | 5945 | 6 |
| chair-mat-flooring | 2026-11-06 | 3 | 0.75 | 6.3 | 5008 | 7 |
| usb-hub-power-issue | 2026-10-09 | 3 | 0.75 | 6.3 | 3847 | 4 |
| microwave-defrost-uneven | 2026-11-25 | 2 | 0.74 | 3.5 | 5403 | 6 |
| rice-cooker-small-portion | 2026-11-24 | 2 | 0.7 | 7.0 | 5143 | 6 |
| desk-shallow-depth | 2026-10-14 | 2 | 0.5 | 2.0 | 4571 | 5 |
| futon-dryer-apartment | 2026-09-30 | 2 | 0.5 | 7.5 | 4054 | 5 |
| desk-height-posture | 2026-11-10 | 1 | 0.25 | 9.0 | 5126 | 6 |
| storage-box-high-shelf | 2026-11-09 | 1 | 0.25 | 15.0 | 4961 | 7 |
| typec-cable-durable | 2026-10-29 | 1 | 0.25 | 3.0 | 4370 | 6 |
| earphone-ear-pain | 2026-10-22 | 1 | 0.25 | 77.0 | 5156 | 6 |
| electric-blanket-washable | 2026-09-29 | 1 | 0.25 | 1.0 | 5078 | 5 |
| rug-washable-floorheating | 2026-09-24 | 1 | 0.25 | 4.0 | 5134 | 5 |
| futon-dryer-time-minutes-mite | 2026-11-17 | 0 | 0.0 | - | 5196 | 6 |
| under-bed-storage-dust | 2026-11-13 | 0 | 0.0 | - | 4706 | 6 |
| blackout-curtain-gap | 2026-11-12 | 0 | 0.0 | - | 4748 | 6 |
| pollen-bedroom-small | 2026-11-02 | 0 | 0.0 | - | 5563 | 7 |
| laptop-stand-neck | 2026-10-26 | 0 | 0.0 | - | 5276 | 5 |
| external-ssd-video-editing | 2026-10-23 | 0 | 0.0 | - | 6502 | 6 |
| powerbank-flight-capacity | 2026-10-21 | 0 | 0.0 | - | 4721 | 6 |
| desk-cable-management | 2026-10-16 | 0 | 0.0 | - | 4137 | 4 |
| office-chair-lumbar-budget | 2026-10-13 | 0 | 0.0 | - | 4572 | 4 |
| quiet-keyboard-office | 2026-10-08 | 0 | 0.0 | - | 4004 | 4 |
| gaming-mouse-small-hands | 2026-10-07 | 0 | 0.0 | - | 4007 | 4 |
| window-condensation | 2026-10-01 | 0 | 0.0 | - | 3156 | 4 |
| thermal-innerwear-slim | 2026-09-30 | 0 | 0.0 | - | 3775 | 4 |
| humidifier-easy-clean | 2026-09-22 | 0 | 0.0 | - | 4785 | 5 |
| lightweight-gaming-mouse | 2026-09-18 | 0 | 0.0 | - | 5088 | 5 |
