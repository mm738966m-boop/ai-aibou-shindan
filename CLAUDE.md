# このリポジトリのルール（公開ページ共通）

本番: https://mm738966m-boop.github.io/ai-aibou-shindan/
正本フォルダ: ~/Desktop/金融AIカレッジ/集客/診断サイト/

## 1. 計測は必ず入れる（例外なし）

**新しく公開ページを作るときは、計測タグを入れてから公開する。**
`_analytics.html` の中身を `</head>` の直前に貼るだけ。

- Meta Pixel `1510200123755162`（fulfull共通）。PageView は自動で飛ぶ。
- 流入元は URL の `?ref=` で分ける。`?ref=ig` `?ref=note` `?ref=line` `?ref=voicy` `?ref=yuko` など。
  `utm_source=` でも拾う。sessionStorage に保存するので、ページを移っても引き継がれる。
- 節目には必ずカスタムイベントを入れる:
  `fxTrack('イベント名',{任意のパラメータ})`
  すべてのイベントに `ref`（流入元）と `page`（タイトル）が自動で付く。

いま入っているイベント:

| ページ | イベント | 意味 |
|---|---|---|
| LP | `ToShindan` | 診断ページへ進んだ |
| LP | `LineTap` / `MailTap` | LINE・メールを押した |
| 診断 | `ShindanStart` | 診断を始めた |
| 診断 | `ShindanResult` | 結果まで到達（タイプ・金額つき） |
| 診断 | `LineTap` / `MailTap` | 結果からLINE・メールへ |

確認は Meta Events Manager の「テストイベント」「イベント」画面。

### Google広告の計測（2026-09-26〜・fulfull AW-763380159）

- 法人LP `hojin/` と受付完了 `hojin/thanks/` にGoogleタグ（gtag.js）を設置済み。
- 成果は2つ。`法人LP_LINEボタン押下`（send_to `AW-763380159/JCbaCJaK6IUdEL-DgewC`・LPのLineTapで送信）と、`法人LP_メール登録完了`（send_to `AW-763380159/rJgGCJOK6IUdEL-DgewC`・受付完了ページの表示で送信）。
- UTAGE法人シナリオ（3AguqHadI5TO）のメール登録フォームの登録後URL＝`hojin/thanks/`。空欄に戻すと登録完了が0件になる（勉強会で9/15〜起きた事故と同じ）。
- 表示確認は `hojin/thanks/?test=1`（成果を送らない）。
- LINEボタン押下は登録そのものではない。実際の登録はUTAGEの登録経路 hojin_lp / hojin_lp_mail で数える。

## 2. 公開前のチェック

- 計測タグが入っているか
- スマホ幅（375px）で崩れないか
- 料金・助成金の表記は、断定しない／保証しない（`集客/Voicyコラボ0916_LP/引き継ぎ指示_企業向けAI研修LP.md` の禁止事項に従う）
- `?ref=` 付きのURLを媒体ごとに用意してから配る

## 3. ディレクトリ

- `index.html` お金のプロのAI相棒診断（5タイプ・5問）
- `seminar/` AI仕事術勉強会LP（常設・日程はJSのSEMINAR設定）。v21（2026-10-13）＝いつもの緑系ティール×金・丸ゴシック極太・そろばんロボが案内役（img/ro_*.webp＝Geminiで同タッチ生成・img/mascot_*.webp）。動き＝上の進みバーをロボが歩く・出てくる順のアニメ・数字カウント・2時間→2分の横バー・約束スタンプ。初心者向け＝点線の用語（class yg・data-yg）をタップでロボが言い換える下パネル（用語辞書はJSの Y）・「当てはまる」をタップで数える。孤立文字は fixOrphans()（文末4〜8文字をnowrap）で全幅自動対策。イベント ToRegister/YogoOpen/PainTap/AltDatesOpen＋Lead。OG=og_v4.png。日程表の下の「日程がどうしても合わない方へ」（2026-11-09・森川さん案）＝SEMINARで show が未来の回（まだ表に出していない後半）を折りたたみで先出しし、緑の「月末の回で申し込む」へ。後半が表に出る時刻（show）を過ぎると自動で消える。番号は表の続き。表示確認は ?sem_now=。🚨申込フォームJS（utage/register_form.js.txt）は HOLD で後半3日程を 11/15 12:00 まで隠すため、月末ボタンの申込URLには `fx_now=2026-11-15T12:00:01+09:00` を付けて解いている（2026-11-09・commit 42406f5）。HOLDの期限を動かすときは両方そろえる。旧v20（紺×金×明朝）は git 履歴 e41ccf9 以前
- `seminar/utage/register_form.js.txt` UTAGE申込フォーム（event dihhvu6t6jSO）の見た目をLP v22に揃えるJS。UTAGE イベント > 申込フォーム設定 > 登録フォーム > 「bodyタグの最後に挿入するJavaScript」に、元からある流入元自動入力のscriptの**後ろに追記**してある（2026-10-13）。直すときはこのファイルを直して同じ欄に貼り直す。🚨「登録フォーム下部に表示する内容」は保存のたびにタグが二重エスケープされる＝空にして、注記（携帯番号は任意）はこのJSで出している
- `seminar/thanks/` 受付完了（v22デザイン・LINEへ3秒で自動転送・CompleteRegistration計測）
- `seminar/kit/` 参加者向け設定文の配布ページ
- `voicy/` 企業向けAI研修LP（Voicyコラボ由来）
- `voicy/shindan/` 会社のAI度診断（業務別に時間・単価を調整→年間金額と費用対効果）
- `shigyo/` 士業事務所向けLP「おじいちゃん先生でもできる、士業事務所の集客＆書類作業のAI完全自動化」（noindex）。受け皿=UTAGE法人アカウント（fNAounFisaQD）のシナリオ「士業LP_事務所の集客と書類のAI自動化」（YfafSXqWYPnf）・登録経路 shigyo_lp（LINE）/ shigyo_lp_mail（メール）。Google広告の成果＝士業LP_LINEボタン押下（`AW-763380159/4wHqCKeSz4YdEL-DgewC`・LPで送信）／士業LP_メール登録完了（`AW-763380159/qeoPCKSSz4YdEL-DgewC`・shigyo/thanks/で送信）。期限の帯＝2027-01-20 23:59 JSTまでの残り日数を自動表示し、0日で帯を隠す。孤立文字対策に text-wrap:pretty と word-break:auto-phrase
- `shigyo/thanks/` 士業のメール登録 受付完了（UTAGEの登録後URL。表示確認は ?test=1）
- `shigyo/shiryo/` 士業事務所向け 導入資料（noindex）
- `hojin/thanks/` 法人のメール登録 受付完了（Google・Metaの登録完了計測）
- `hojin/` 保険代理店・営業組織向けLP「おじいちゃんでもできる、保険営業のAI完全自動化」（法人・紺×金の勉強会LPと同系。CTA=fulfull.jpの換算診断フォーム ?ref=hojin_lp。イベント ToShindan/MailTap/BossCopy/ToSeminar・ボタン押下でLead）
- `honkoza/` 本講座の案内ページ（2026-10-24に2期へ更新＝2027/1/14開講・498,000円（2026-12-19に598,000円から変更）・主ボタン＝参加審査 event/oBQLPTad8XgC。勉強会参加者で迷っている人向け・noindex。1期版は git 履歴）。OG画像の元＝honkoza/_og/og_2ki.html（headless Chromeで2倍撮影）。未来→原因→解決→日程→手に入るもの→3プラン（真ん中推し）→費用の理由→特典→向いていない人→声→FAQ→講師→次の一歩。CTA=UTAGE申込ページ p/4NqBcs0FdiAx と個別相談 event/wQvZacCdkROE（?ref=honkoza_◯◯ を自動付与）。イベント ToApply/ToConsult/PlansView。残席・決定人数はHTML直書き＝入金が増えたら手で更新。画像は honkoza/img/（日程表は 本科/E_1期運営/図解/日程表_1期.png が正本）
- `radio/` Voicy限定10本「保険屋じゃない保険営業の話」のまとめページ（noindex）。各回の概要欄から ?ref=voicy_mind で来る。放送を公開したら index.html の EPISODES のその回の url に限定公開リンクを入れる（空のあいだは「準備中」表示）。日付のある告知は置かない。CTA=診断ページ経由でLINE（ToShindan）・再生は RadioPlay。個別相談＝30分5,500円（税込・カード・3週間先まで）のUTAGEイベント d2dXyJMqCSP7 1本（ToConsult）＝表に出す唯一の相談窓口。勉強会参加者の無料相談 wQvZacCdkROE（10日）は表に出さない。スタンプカード式（localStorage hokenya_radio_v1・?pick=N・?ref=member_で相談欄を隠す）。ヘッダー写真は生成画像（img/hero.jpg）
- `kiyaku/` 受講規約　`tokusho/` 特商法
