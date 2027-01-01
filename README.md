# manga-panel-skill

anima-cpu（Anima + SnapRef）で漫画を作るときの手順を、エージェント向けにまとめたもの。

## 構成

```
manga-panel-skill/
├── README.md
└── skills/
    └── manga-panel/
        ├── SKILL.md        … 手順書（エージェントが読む）
        ├── tags.md         … タグ欄に書いてよい語の一覧
        ├── character-sheet.md … キャラシート（参照画像）の作り方
        └── characters.md   … 作品設定とキャラ設定（自分で書き換える）
```

## 使い方

1. `characters.md` を自分の作品とキャラに合わせて書き換える。
2. エージェントにこのリポジトリのURLを渡して、「skills/manga-panel/SKILL.md に従って漫画を作って」と頼む。
3. 生成の実行そのものは anima-cpu の手順に従う。先に anima-cpu を導入しておくこと。

## 前提

- anima-cpu（v1.5以降。v1.5.1以降を推奨）が導入済みであること
- 登場人物は全員、見た目も設定も成人であること
