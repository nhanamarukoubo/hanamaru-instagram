# はなまる工房 Instagram・Threads 定期投稿リポジトリ

このリポジトリは、BOOTHショップ「はなまる工房」（https://hanamarukoubo.booth.pm/）の
SNS投稿用の画像置き場と、毎週の投稿作業の手順書です。
オーナーは日本語話者で英語が分からないため、やり取りはすべて日本語で行うこと。

## 投稿先（Windsor.ai の social_media コネクタ）
| SNS | connector | account id | アカウント名 |
|---|---|---|---|
| Instagram | `instagram` | `17841480295618641` | hanamarukoubo |
| Threads | `threads` | `28879987948368011` | hanamarukoubo |

**重要：Instagram の `17841451578436339`（nichiwamate1216）は本業の会社アカウント。絶対に投稿しないこと。**
投稿前に必ず account id が上の表と一致しているか確認する。

**Instagram の投稿には必ず「AI情報」ラベルをつける**（オーナーの指示・2026-12-14〜）。
`create_carousel_post` / `create_image_post` / `create_video_post` の params に `"is_ai_generated": true` を入れる。
このラベルは投稿を作るときにしかつけられない（あとから足せない）ので、`send_later` の予約メッセージにも必ず書いておく。
Threads には同じ機能がないので、Threads はそのままでよい。

## 毎週の流れ
1. **金曜 朝9時**：Claude が下書き（画像＋Instagram文＋Threads文）を作り、オーナーに送る。
2. オーナーが「OK」または修正を返す。**OKをもらうまで投稿しない。**
3. OKをもらったら、**土曜 夜8時（Asia/Tokyo）**に投稿する。
   - その時刻より前にOKが来たら、`send_later` で土曜20:00に「承認済みの下書きを投稿する」予約を入れる（文面・画像URLを予約メッセージに全部書いておく）。
   - 土曜20:00を過ぎてOKが来たら、その場で投稿してよいか一言確認してから投稿する。
4. 投稿後、`posts/log.md` に日付・テーマ・投稿ID を1行追記して push する。

## 画像の作り方
- 置き場所：`posts/YYYY-MM-DD/` に JPEG で保存し、main ブランチに push する。
- 公開URL：`https://raw.githubusercontent.com/nhanamarukoubo/hanamaru-instagram/main/posts/YYYY-MM-DD/ファイル名.jpg`
  - push 後、URLが開けることを確認してから投稿に使う。ファイル名は英数字のみ。
- Instagram の条件：JPEG、8MB以下、縦横比は 4:5〜1.91:1。**1080×1350（4:5）を基本**にする。
  複数枚にするときはカルーセル（2〜10枚）。
- 作り方：HTML を Playwright（Chrome）でスクリーンショットして PNG → Pillow で JPEG 変換。
  - フォント：`npm install @fontsource/zen-maru-gothic @fontsource/klee-one` を入れて CSS で読み込む
    （見出し＝Zen Maru Gothic 700/900、手書き風＝Klee One 600）。
  - マスコット・はなまる・星・ハート：`tools/brand.py`（`mascot("rabbit"|"bear"|"chick"|"cat")`, `hanamaru()`, `star()`, `heart()`）。
  - 商品の見本：ひらがな版 `assets/product/`・`assets/pages/`、カタカナ版 `assets/product_katakana/`・`assets/pages_katakana/`（BOOTH商品画像とページの縮小画像）。
- デザインの約束
  - 色：ミント `#DFF3EC`、白、こげ茶の文字 `#5B4636`、はなまるの赤 `#EF5B5B`、えんぴつの線の緑 `#3AA889`、
    パステル（ピンク `#F28FA8`・オレンジ `#F6A65A`・黄 `#FFD45C`・水色 `#6FA8DC`）。
  - 画像の隅に小さく「はなまる工房」とはなまるマークを入れる。
  - かわいく、やさしく、文字は大きめ（スマホで読める大きさ）。
- 有料商品の全ページを高画質で載せない（見本は一部・縮小のみ）。

## 文章のルール
- 読者：年中〜小学1年生の子どもがいる保護者。やさしい・あたたかい口調。
- Instagram：〜1,000字程度。本文中のURLは押せないので「プロフィールのリンク(BOOTH)から」と書く。
  ハッシュタグは10〜15個（#はなまる工房 #ひらがな練習 #知育プリント #おうち学習 #家庭学習 #年長さん #就学準備 など）。
- Threads：500字以内。最後にショップURL `https://hanamarukoubo.booth.pm/` を入れてよい。
- 毎回売り込みにしない。目安は「役立つ情報 3：商品紹介 1」。
- 禁止：購入者や第三者のふりをした宣伝（ステマ）、根拠のない効果の断定（「必ず書けるようになる」等）、
  他社教材やキャラクターの名前・絵、子どもの実名や顔写真。
- 制作にAIを使っていることを隠さない（聞かれたら正直に答える）。

## テーマの候補（`posts/log.md` を見て、最近と重ならないものを選ぶ）
- ひらがなの書き順のコツ（まちがえやすい字：「む」「ふ」「を」「や」など）
- 鉛筆の持ち方・正しい姿勢
- 「とめ・はね・はらい」の教え方
- 毎日つづけるコツ（1日1枚、シール、ほめ方）
- 季節の話題（入学準備、夏休み、年末年始）とプリント学習
- 似ている字（「わ・ね・れ」「さ・ち」「る・ろ」など）の見分け方
- 商品紹介（無料おためし版、ひらがな表、ごほうび賞状 など）
- 新商品のお知らせ（出たとき）
