# タグ一覧（タグ欄に書いてよい語）

manga-panel スキルのタグ欄には、この一覧にある語だけを書く。
一覧にない内容は、タグにせず文章（英語の文）で書く。勝手にタグを作らない。

書式：小文字、スペース区切り、カンマの後にスペース。アンダースコアは `score_7` などのスコアタグだけ。

---

## 1. 固定ブロック（毎回この順で、そのまま貼る）

```
masterpiece, best quality, score_7, <レーティング>, monochrome, greyscale, screentone, lineart,
```

### レーティング（次の4つのどれか1つ。これ以外は使わない）

| タグ | 内容 |
|---|---|
| `safe` | 全年齢 |
| `sensitive` | やや刺激あり |
| `nsfw` | 成人向け |
| `explicit` | 成人向け（露骨） |

`general` は使わない（Animaでは無効）。どれを使うかは characters.md の「作品設定」に従う。コマごとに変える場合はユーザーの指示に従う。

## 2. 人数（必ず1つ）

`1girl` / `1boy` / `2girls` / `2boys` / `1boy, 1girl` / `multiple girls` / `multiple boys`

- 1人だけのコマには `solo` を足す（余計な人物が出るのを防ぐ）。

## 3. 距離（必ず1つだけ。2つ並べない）

`close-up` / `portrait` / `upper body` / `cowboy shot` / `full body` / `wide shot`

## 4. 角度・向き（必要なものだけ。矛盾する組み合わせを並べない）

`from side` / `from behind` / `from above` / `from below` / `straight-on` / `profile` / `dutch angle` / `pov`

`looking at viewer` / `looking back` / `looking down` / `looking up` / `looking away` / `facing away`

- 横からの構図は `from side, profile` をセットで入れる。
- 目線の高さ（eye level）はタグにしない。指定不要。

## 5. 場所

屋外：`outdoors` / `street` / `city` / `cityscape` / `sidewalk` / `road` / `crosswalk` / `alley` / `park` / `rooftop` / `train station` / `building`

屋内：`indoors` / `office` / `bedroom` / `living room` / `kitchen` / `bathroom` / `cafe` / `restaurant` / `bar` / `train interior` / `elevator` / `hallway`

背景なし：`simple background` / `white background` / `gradient background`

- 「オフィス街」「駅前」など細かい場所は、タグにせず文章で書く。

## 6. 時間・天気・光

`day` / `night` / `sunset` / `twilight` / `blue sky` / `cloudy sky` / `rain` / `snow` / `sunlight` / `backlighting` / `dappled sunlight` / `shadow`

## 7. 動作・姿勢

`standing` / `walking` / `running` / `sitting` / `lying` / `kneeling` / `leaning forward` / `arms crossed` / `hand in pocket` / `waving` / `pointing` / `holding hands` / `hug`

`holding phone` / `holding bag` / `holding paper` / `holding cup` / `holding umbrella`

- 動きの細部（片足が前、腕を振る、など）は文章で書く。

## 8. 表情

`smile` / `open mouth` / `closed mouth` / `closed eyes` / `surprised` / `blush` / `sweat` / `tears` / `angry` / `frown` / `expressionless` / `laughing`

## 9. 漫画の演出

`speed lines` / `motion lines` / `emphasis lines` / `halftone` / `comic`

## 10. 小物・背景の物

`glasses` / `briefcase` / `bag` / `smartphone` / `paper` / `umbrella` / `wristwatch` / `necktie`

`tree` / `car` / `traffic light` / `guard rail` / `window` / `desk` / `chair` / `computer` / `sofa` / `bed`

---

## 組み合わせの早見表

| 撮り方 | タグ欄の例 |
|---|---|
| 1人・全身・街を歩く（横から） | `1boy, solo, full body, from side, profile, outdoors, street, sidewalk, day, walking` |
| 1人・顔のアップ | `1girl, solo, close-up, looking at viewer, simple background, white background` |
| 2人・会話（腰から上） | `1boy, 1girl, cowboy shot, indoors, cafe, day, sitting` |
| 2人・すれ違い（引き） | `1boy, 1girl, wide shot, from side, profile, outdoors, street, day, walking` |
| 後ろ姿と正面 | `1boy, 1girl, full body, from behind, outdoors, street, day` |

## タグと文章の分担

| 内容 | 書く場所 |
|---|---|
| 人数、距離、角度、場所の種類、時間、基本の動作 | タグ |
| カメラの立ち位置、背景に何が見えるか | 文章 |
| キャラごとの位置・外見・向き・動作の細部 | 文章 |
| そのコマで起きていること | 文章 |

文章のルール：
- 2文以上で書く。全体で300語を超えない。
- `it` や `another` などの曖昧な語を避け、`the man` `the woman` と書く。
- 男女2人は `the man is ... the woman is ...`、同性2人は `the woman on the left is ... the woman on the right is ...` の形にする。
- 書かなかったものは描かれない。背景は必ず書く。
