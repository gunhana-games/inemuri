# うとうと学園

授業中、先生にバレずに居眠りしろ。
長押しで目を閉じると眠気が下がる。でも、先生に見られたらアウト。当てられたら、すぐに答えろ。時間割は、終わらない。
ブラウザで遊べる無料ゲームです。

▶ **遊ぶ：https://gunhana.com/inemuri/**

## ファイル

- `index.html` … ゲーム本体
- `scenes.js` … 場面のデータ（教科・問題・先生の話・時間帯・イベントなど）
- `img/people/` … 社会の人物写真の問題で使う画像（パブリックドメイン。出どころは `CREDITS.txt`）
- `ogp.png` / `icon.png` … SNSのカード画像とアイコン（`tools/make_ogp.py` で作成）

## ほかの言語（英語・中国語・韓国語）

- 最初の画面のボタン（`data-gh-lang`）で切りかわる。`lang/` と `howto/<言語>/` は道具で作った物なので、手で直さない。
- 訳の元は `アプリ/tools/lang/dict/inemuri-game/`。作り方は `アプリ/tools/lang/書き方.md`。文や遊び方を変えたら、訳も足して作り直す。
- `lang/` の書体は Google Fonts の物（SIL Open Font License 1.1 など。作者と出どころは `lang/LICENSE.txt`）。
