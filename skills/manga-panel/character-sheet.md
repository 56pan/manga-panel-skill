# キャラシートの作り方

manga-panel スキルで、キャラの参照画像（SnapRef用）と、顔が揃っているかを見るための見本を作る手順。
新しいキャラを作るとき、設定文を変えたとき、衣装を足すときに読む。

## 0. 先に知っておくこと

- **1枚の絵に何カットも並べて描かせない。** カットごとに顔が変わる。1カットずつ生成し、あとで並べる。
- **SnapRefに渡すのは元の1枚。** 並べたシートは人が見比べるためのもので、`-r` には渡さない。
- **直すより描き直す。** 参照画像は加工しない（切り抜き・リサイズ・レタッチ禁止）。だめならシードを変えて出し直す。
- **服の文は全カットで一字一句同じにする。** `characters.md` の設定文をそのまま使う。
- 全カットを本番と同じ固定ブロック（モノクロ）で描く。

## 1. カット一覧（1キャラ8枚）

| 番号 | 内容 | サイズ | 役目 | SnapRef |
|---|---|---|---|---|
| R1 | 正面・上半身・無表情 | 512×512 | **顔の参照画像** | なし |
| R2 | 正面・全身・立ち姿 | 512×768 | **全身の参照画像** | R1 |
| S1 | 斜め・上半身 | 512×512 | 角度の確認 | R1 |
| S2 | 真横・上半身 | 512×512 | 角度の確認 | R1 |
| S3 | 笑顔・上半身 | 512×512 | 表情の確認 | R1 |
| S4 | 驚き・上半身 | 512×512 | 表情の確認 | R1 |
| S5 | 後ろ姿・全身 | 512×768 | 髪と服の後ろの確認 | R2 |
| S6 | 横から・全身・歩く | 512×768 | 動きの確認 | R2 |

急ぐときは R1 と R2 だけでよい。作品でよく使う表情や角度があれば、S の行を足す。

## 2. プロンプトの型

`<人数>` は `1boy` か `1girl`、`<設定文>` は `characters.md` の設定文、`<レーティング>` は「作品設定」の値。
`The man` は、女性なら `The woman` にする（`his` は `her`）。ユーザーに見せるときは、埋めた全文を出す。

**R1 正面・上半身**
```
masterpiece, best quality, score_7, <レーティング>, monochrome, greyscale, screentone, lineart, <人数>, solo, upper body, straight-on, looking at viewer, simple background, white background, expressionless, closed mouth.
The camera is at eye level, directly in front of the man. The background is completely plain white with nothing in it.
At the center, <設定文>, facing the viewer.
The man has a calm, neutral face. His whole head and hair are inside the frame, and his hands are not in the frame.
```

**R2 正面・全身**
```
masterpiece, best quality, score_7, <レーティング>, monochrome, greyscale, screentone, lineart, <人数>, solo, full body, straight-on, looking at viewer, simple background, white background, standing, closed mouth.
The camera is at chest height, directly in front of the man. The background is completely plain white with nothing in it.
At the center, <設定文>, standing upright and facing the viewer.
The man is shown from the top of his head to his shoes, with his arms relaxed at his sides and both hands empty.
```

**S1 斜め**
```
masterpiece, best quality, score_7, <レーティング>, monochrome, greyscale, screentone, lineart, <人数>, solo, upper body, looking away, simple background, white background, closed mouth.
The camera is at eye level, at a three-quarter angle to the man. The background is completely plain white with nothing in it.
At the center, <設定文>, with his face turned halfway to the left.
The man has a calm, neutral face, and both of his eyes are visible.
```

**S2 真横**
```
masterpiece, best quality, score_7, <レーティング>, monochrome, greyscale, screentone, lineart, <人数>, solo, upper body, from side, profile, simple background, white background, closed mouth.
The camera is at eye level, directly beside the man. The background is completely plain white with nothing in it.
At the center, <設定文>, seen in profile and facing left.
The man has a calm, neutral face, and his nose points toward the left edge of the frame.
```

**S3 笑顔**
```
masterpiece, best quality, score_7, <レーティング>, monochrome, greyscale, screentone, lineart, <人数>, solo, upper body, straight-on, looking at viewer, simple background, white background, smile, open mouth.
The camera is at eye level, directly in front of the man. The background is completely plain white with nothing in it.
At the center, <設定文>, facing the viewer.
The man smiles warmly with his upper teeth slightly visible and his eyes softly narrowed.
```

**S4 驚き**
```
masterpiece, best quality, score_7, <レーティング>, monochrome, greyscale, screentone, lineart, <人数>, solo, upper body, straight-on, looking at viewer, simple background, white background, surprised, open mouth.
The camera is at eye level, directly in front of the man. The background is completely plain white with nothing in it.
At the center, <設定文>, facing the viewer.
The man is surprised, with his eyebrows raised, his eyes wide, and his mouth slightly open.
```

**S5 後ろ姿**
```
masterpiece, best quality, score_7, <レーティング>, monochrome, greyscale, screentone, lineart, <人数>, solo, full body, from behind, facing away, simple background, white background, standing.
The camera is at chest height, directly behind the man. The background is completely plain white with nothing in it.
At the center, <設定文>, seen from behind and standing upright.
The man is shown from the top of his head to his shoes. His face is not visible, and the back of his hair and clothes is clearly shown.
```

**S6 横から・歩く**
```
masterpiece, best quality, score_7, <レーティング>, monochrome, greyscale, screentone, lineart, <人数>, solo, full body, from side, profile, simple background, white background, walking.
The camera is at chest height, directly beside the man, in a flat side view. The background is completely plain white with nothing in it.
At the center, <設定文>, seen in profile and walking to the left.
The man is in mid-stride, with one foot in front of the other and his arms swinging naturally.
```

## 3. 作る順番

全カット8ステップ（`--steps 8`）。参照画像の質がそのまま全コマに効くため、下書き設定では作らない。

1. **R1 を決める。** SnapRefなしで、シード 101・102・103・104 の4枚を出す。並べてユーザーに見せ、1枚選んでもらう。
   - 4枚とも違うなら、シードをさらに変える。設定文が原因なら、直す案を1つ出してユーザーの了承を取り、`characters.md` を書き換えてから出し直す。
2. 選ばれた R1 を、加工せず `refs/<キャラ>_face.png` にコピーする。
3. **R2 を決める。** R1 を `-r` に渡し、シードを変えて3枚出す。選ばれたら `refs/<キャラ>_full.png` にコピーする。
   - 全身で顔がつぶれるときは `-W 832 -H 1216 --fast` を試す（小さい顔を自動で描き直す）。
4. **S1〜S6 を作る。** 1カットにつき2枚出し、よいほうを採る。
5. 並べたシートを作ってユーザーに見せる（5節）。
6. 記録する（6節）。

生成コマンドの全体は anima-cpu の SKILL.md に従う。SnapRefを使うカットで足すのは次の部分：

```
SD_SNAPREF_CACHE=refs/cache（コマンドの前に付ける）
-r refs/<キャラ>_face.png --snapref snapref_v3.safetensors
```

出力は上書きせず、`outputs/<キャラ>_R1_s101.png` のようにキャラ・カット・シードを入れる。

## 4. 判定

必ず R1 と並べた画像で見る。1枚だけ見て合格にしない。

| カット | 厳しく見る | 多少の違いを許す |
|---|---|---|
| R1 | 設定文どおりか、年代、左右の目の形、髪の分け目 | なし |
| R2 | 顔、体型、服、手の形、足先まで入っているか | 服のしわ |
| S1〜S4 | 同じ人物に見えるか、年代、髪型、眼鏡 | 襟や袖の細部 |
| S5・S6 | 髪の長さ、服、手足の崩れ、向き | 顔の細部、服のしわ |

- モノクロなので、目や髪の色は色名ではなく濃さで比べる。
- 年代が設定より下に見えるカットは不採用にする。
- キャラが2人以上いるときは、全員の R1 を並べ、髪型と濃淡だけで見分けがつくか確かめる。つかなければ設定文を見直す。

顔が揃わないときは、**同じプロンプト・同じシード**で強さだけを変えて比べる：

| 試す順 | 設定 | 見るところ |
|---|---|---|
| 1 | `--snapref-strength 1`（既定） | 基準 |
| 2 | `--snapref-strength 1.3` | 顔が近づくか、ポーズが固まらないか |
| 3 | `--snapref-strength 0.8` | 角度や表情の指示が通るか |

いちばんよかった強さを、そのキャラの既定として `characters.md` に書く。

## 5. シートにまとめる

Python PIL で、採用した8枚を1枚に並べる。

- 横4列×縦2段。上段に R1・S1・S2・S3、下段に S4・R2・S5・S6。
- 縦横比を保って枠に収める。引き伸ばさない。
- 各カットの下に番号とシードを書く。
- `sheets/<キャラ>_sheet.png` に保存する。元の画像には手を加えない。
- 縮小と拡大の両方で見て、欠けや文字の重なりがないか確かめる。

## 6. 記録と報告

`characters.md` に、参照画像のパス、R1 と R2 のシード、SnapRefの強さを書く。

ユーザーへの報告：
- 採用したカットの一覧（シードつき）と、使ったプロンプト全文
- 揃わなかった点と、許した理由
- 作り直したカットと回数

## 7. 衣装を足すとき

- R1 は作り直さない。顔の参照は衣装が変わっても同じものを使う。
- 新しい衣装の R2 だけを、R1 を `-r` に渡して作る。`refs/<キャラ>_full_2.png` のように番号を付ける。
- 前の服が残るときは、SKILL.md 6節の表に従って調整する。
- 読み取り済みの参照データは、最近使った5件を残して消えることがある。参照画像を6枚以上使い回すと、読み直しで遅くなることがある。コマは同じ参照のものをまとめて生成する。
