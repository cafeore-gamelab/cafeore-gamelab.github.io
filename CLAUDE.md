# CLAUDE.md — Cafeore Game Lab のサイト

GitHub Pages の組織サイト（組織 `cafeore-gamelab`、2026-11-09 に `cafeore56.github.io` から引っ越し）（公開先 https://cafeoregamelab.com/ 。2026-12-11 に独自ドメイン化、Cloudflare で取得。旧 github.io は自動で転送される）。ビルドなしの素の HTML/CSS。作業は **main に直接コミット・プッシュ**（push すると1〜2分で公開される）。

## 決まりごと
- ユーザーは初級者。回答・コミットメッセージは日本語、専門用語は短く説明する
- ページを変えたら、公開後に `curl` で反映を確かめ、スマホ幅（390px）で横はみ出し・エラーがないか Playwright で見る
- 作戦本部（`cafeore56/game`）のノート67が経緯。調査はあちら、このリポジトリはサイトの更新だけ

## 役目（App Store Connect と Google Play Console に入れる URL）
| ページ | 役目 |
|---|---|
| `/` | マーケティング URL。LAB の約束・ゲーム一覧・実況の方針 |
| `/privacy/` | 全アプリ共通のプライバシーポリシー（iPhone・Android 両方向け。App Store の「App のプライバシー」と Google Play の「データ セーフティ」の申告、両方と中身をそろえる） |
| `/support/` | サポート URL。問い合わせ先 info@cafeoregamelab.com（コピーボタンつき。Cloudflare のメール転送で gamelab.cafeore@gmail.com に届く。受信専用） |
| `/oshikatu/` | iPhone アプリ「推し活」のマーケティング URL（アプリの紹介） |
| `/oshikatu/privacy/` | 推し活のプライバシーポリシー URL（ゲームとは別。広告なし・端末内保存のアプリなので中身がちがう） |
| `/oshikatu/terms/` | 推し活の利用規約 |
| `/oshikatu/support/` | 推し活のサポート URL（よくある質問つき） |
| `/app-ads.txt` | AdMob の確認用。ドメインのルートに置く必要がある |

- App Store のサポート URL・マーケティング URL は変えるたびに新バージョンの申請が要るので、住所（ドメイン）は軽く変えない

## まだ埋めていないところ（`TODO` で検索）
- 運営者名（App Store の販売元名）
- 実況・配信の方針（今は「自由・収益化可・連絡不要」の下書き）
- `app-ads.txt` の1行（AdMob 登録後）
- プライバシーポリシーの制定日
- ゲームを出したら、トップにカードを1枚足す（動画は短い mp4 を直接置くか YouTube 埋め込み。YouTube ならポリシーに一言）

## 上限（GitHub Pages）
サイト1GB・1ファイル100MB・転送量 月100GB 目安

## 屋号（表記をそろえる）
- 屋号は **Cafeore Game Lab**（2026-11-24 に「カフェオレGAME LAB」から変更）
- 開業届・D-U-N-S・Google Play の名前は一字一句同じにする必要があるので、サイトの表記もこれに合わせる。大文字・小文字・スペースも変えない

## ゲームが完成したら（説明とゲームの動きをそろえる）
- サポートの「Android で広告の削除が戻る方法」（今は「開き直すと自動で戻る」）が、ゲームの作りと合っているか
- サポートの「Android の機種変更での引き継ぎ」（今は「Google アカウントのバックアップで引き継がれる」）が、ゲームの作りと合っているか
- プライバシーポリシーの外部サービスの表が、ゲームが実際に使うサービスと合っているか

## 推し活（アプリ）のページ
- `oshikatu/privacy/` と `oshikatu/terms/` は**自動で作っている**。手で直さない。推し活のリポジトリ（`cafeore56/oshikatu`）の `docs/` から、`python3 scripts/make_web_legal_pages.py ../cafeore-gamelab.github.io` で作り直す（アプリの中の文と同じ中身にそろえるため）
- App Store で公開したら、`oshikatu/index.html` の「近日公開」を「App Store で見る」のリンクに変える

## style.css を変えたら
- ブラウザが古い style.css を最大10分持ちつづけるので、全ページの `style.css?v=日付` の日付を新しくする（推し活の規約・ポリシーは、推し活のリポジトリの `scripts/make_web_legal_pages.py` の中の日付を変えて作り直す）
