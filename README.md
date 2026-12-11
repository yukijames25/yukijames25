<p align="center">
  <img src="assets/banner.png" alt="YukiDev — 使い続けられるサービス（worthit・SHIORI・toride・どうでもいい研究所）と、現場の「めんどう」を減らす小さな道具を。案件のご相談、受付中" width="100%">
</p>

<p align="center">
  大学生です。<b>AI駆動開発</b>で、学校・診療所・自治体・大学などの現場に残る「めんどう」を、小さな道具にしています。<br>
  作る前に調べ、AI に作らせ、<b>利用者役の AI に使わせて、数字で確かめる</b>ところまでを一人で回します。<br>
  <sub>A university student doing AI-driven development: I turn real-world chores into small tools — research, build with AI, test with AI stand-in users, and measure.</sub><br>
  <sub>役に立ちそうなものがあれば ⭐ Star をいただけると励みになります。</sub>
</p>

<p align="center">
  <a href="https://github.com/yukijames25/yukijames25/issues/new?template=work.yml"><img src="https://img.shields.io/badge/📮_案件のご相談-受付中-2f8f6b?style=for-the-badge" alt="案件のご相談 受付中"></a>
  <a href="https://crowdworks.jp/public/employees/7355840"><img src="https://img.shields.io/badge/クラウドワークス-yukidev25-0068B7?style=for-the-badge" alt="クラウドワークス yukidev25"></a>
</p>

<p align="center">
  <a href="https://zenn.dev/yukidev25"><img src="https://img.shields.io/badge/Zenn-yukidev25-3EA8FF?style=flat-square&logo=zenn&logoColor=white" alt="Zenn"></a>
  <img src="https://img.shields.io/badge/Claude%20Code-AI駆動開発-D97757?style=flat-square" alt="Claude Code">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Google%20Apps%20Script-4285F4?style=flat-square&logo=google&logoColor=white" alt="Google Apps Script">
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white" alt="PowerShell">
  <img src="https://img.shields.io/badge/JavaScript-Node.js-339933?style=flat-square&logo=node.js&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/TypeScript-React-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
</p>

## ⭐ メインのプロダクト

<table>
<tr>
<td width="50%" valign="top">
<a href="https://worthit-sigma.vercel.app"><img src="assets/worthit-statement.jpg" alt="worthit の明細画面" width="48%"></a> <a href="https://worthit-sigma.vercel.app"><img src="assets/worthit-advice.jpg" alt="worthit の月の振り返り" width="48%"></a><br><sub>画面はサンプルデータ</sub>

### [worthit](https://github.com/yukijames25/worthit)
**満足度から、これからの買い物を最適化する家計簿。**<br>
支出に 👍「買ってよかった」／👎「後悔」をワンタップで付けると、月の振り返りで「よかった買い物」「後悔した買い物」と満足度が出ます。給与明細のチェック、銀行・カードの CSV 取り込み（無料）、AI の家計相談も入っています。オフラインで付けた記録も、接続が戻れば自動で送られ、消えません。<br>
<sub>A budget app built around purchase satisfaction, not just totals.</sub><br>
<sub>React 19・Supabase（RLS）・PWA・テスト 217 件・Pro（月額 ¥480）は準備中</sub><br>
▶ **[デモを使う（ログインなしでも可）](https://worthit-sigma.vercel.app)**
</td>
<td width="50%" valign="top">
<a href="https://github.com/yukijames25/shiori"><img src="https://raw.githubusercontent.com/yukijames25/shiori/main/assets/hero.png" alt="SHIORI"></a>

### [SHIORI](https://github.com/yukijames25/shiori)
**確定した手配を、電波なしで開ける 1 枚の旅のしおりに。**<br>
旅行会社の担当者のための、しおり清書ツールです。AI に旅程を作らせず、時刻と料金のひとつひとつに出典を付け、出典のない値は「未確認」と出します。予約確認メールはこの PC の中で読み取り、前回のしおりの複製もできます。<br>
<sub>Turn confirmed bookings into an offline itinerary — without letting AI invent times or prices.</sub><br>
<sub>Node.js（依存なし）・ローカルの編集画面・同じしおりを作る操作 694 → 221</sub><br>
▶ **[見本のしおりを開く](https://yukijames25.github.io/shiori/)**
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/yukijames25/toride"><img src="https://raw.githubusercontent.com/yukijames25/toride/main/assets/hero.png" alt="toride"></a>

### [toride（砦）](https://github.com/yukijames25/toride)
**古い COBOL を Python / Java へ移し、元と同じ動作かを本物のコンパイラで確かめる。**<br>
移した後のプログラムと、cobc でコンパイルした元のプログラムを数万件の入力で動かし、出力をバイト単位で突き合わせます。移行前後のセキュリティの差分、自分のアプリだけを対象にした攻撃テストもつき、`toride migrate <dir>` の 1 コマンドで報告まで出ます。<br>
<sub>Migrate COBOL to Python / Java and check, against real cobc output, that nothing changed.</sub><br>
<sub>Python・Java・GnuCOBOL・MIT・自作 24 本で 12/12 が同じ動作（AI のそのままの翻訳は 9/12）・第三者のプログラムは約 3 割が対象（限界も公開）</sub><br>
▶ **[リポジトリを見る](https://github.com/yukijames25/toride)**
</td>
<td width="50%" valign="top">
<a href="https://yukijames25.github.io/dodemo-lab/"><img src="https://yukijames25.github.io/dodemo-lab/icons/og.png" alt="どうでもいい研究所"></a>

### [どうでもいい研究所](https://github.com/yukijames25/dodemo-lab) 🆕
**中身はどうでもいい。出典はガチ。**<br>
レバーをひくと、子ども向けの「へぇ〜、でもどうでもいい！」雑学が 1 つ出てくるサイトです。ぜんぶの雑学に出典 URL がつき、出典ページに本当に書いてあるかをスクリプトで全件確かめています。官公庁や 47 都道府県の公式サイトから集めた「にっぽん」「郷土料理」の雑学もあり、NASA・国土地理院・文部科学省のデータから「木星の直径は、地球 約11こ分！」のような比べっこも作ります。<br>
<sub>A kids' trivia lab: pull the lever, get one useless fact — every fact links to a primary source. No generative AI.</sub><br>
<sub>素の HTML/CSS/JS・生成 AI なし・PWA（オフライン可）・雑学 429 こ（9 ジャンル）＋比べっこ 7,600 通り以上・全部に出典 URL</sub><br>
▶ **[レバーをひいてみる](https://yukijames25.github.io/dodemo-lab/)**
</td>
</tr>
</table>

## 🔥 注目のプロジェクト

<sub>AI に作らせたものを、AI 任せにせず確かめる道具です。Tools that verify what AI builds, instead of trusting it.</sub>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/yukijames25/karakuri"><img src="https://raw.githubusercontent.com/yukijames25/karakuri/main/assets/hero.png" alt="karakuri"></a>

**[karakuri](https://github.com/yukijames25/karakuri)**<br>
AI が作った CAD（STEP）の<b>「どう動くのか」と「めり込み」</b>を、人が見て分かる形にする。姿勢違いの STEP から関節を自動で推定し、モーター → 歯車 → ラックのつながりと案内の長さを点検、めり込みを深刻な順に並べ、ブラウザで回して見せる。<br>
<sub>Make an AI-generated CAD assembly explain itself: infer joints from posed STEP files, check what drives each joint, rank collisions.</sub><br>
<sub>Python・OpenCASCADE・three.js・モックに仕込んだ不具合を 29/29 で検出・[ブラウザで試す](https://yukijames25.github.io/karakuri/)</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/yukijames25/kumitate"><img src="https://raw.githubusercontent.com/yukijames25/kumitate/main/assets/hero.png" alt="kumitate"></a>

**[kumitate](https://github.com/yukijames25/kumitate)**<br>
ソフトの構成をパネルと矢印で設計し、そのまま <b>Claude Code に部品ごとに作らせる・直させる</b>。担当外への書き込みは書く前に止め、既存コードから構成図を逆に起こして、図とコードのずれも見つける。<br>
<sub>Design as panels and arrows, then let Claude Code build or fix each part — with a write guard and drift check.</sub><br>
<sub>Node.js（依存なし）・Claude Code・ローカルの Web 画面</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/yukijames25/kensun"><img src="https://raw.githubusercontent.com/yukijames25/kensun/main/assets/hero.png" alt="kensun"></a>

**[kensun](https://github.com/yukijames25/kensun)**<br>
AI が編集した STEP を、元のファイルと編集仕様で突き合わせ、<b>依頼どおりか・頼んでいない部分が変わっていないか</b>を数値で判定する。<br>
<sub>Verify that an edited STEP file does what was asked — and nothing else.</sub><br>
<sub>Python・OpenCASCADE・正しい編集 12/12 合格・誤報 0・仕込んだ誤り 16/16 検出</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/yukijames25/masume"><img src="https://raw.githubusercontent.com/yukijames25/masume/main/assets/hero.png" alt="masume"></a>

**[masume](https://github.com/yukijames25/masume)**<br>
Excel 方眼紙（神エクセル）の申請書を、<b>AI が様式を壊さずに読み書きする</b>。MCP サーバー・Claude Code スキル・ブラウザ版。<br>
<sub>Fill Japanese grid-style Excel forms with AI without breaking them (MCP).</sub><br>
<sub>Python・MCP・正しい欄に入った事実 20/20・黙った誤記入 0</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/yukijames25/korobanu"><img src="https://raw.githubusercontent.com/yukijames25/korobanu/main/assets/hero.png" alt="korobanu"></a>

**[korobanu](https://github.com/yukijames25/korobanu)**<br>
MuJoCo で試したロボット設計（転倒角・届く範囲・保持トルク）を、<b>解析解と一つずつ突き合わせて検算</b>する。CAD から書き出したモデルの単位・密度・慣性の誤りも見つける。<br>
<sub>Verify MuJoCo robot designs against closed-form answers, and audit CAD exports.</sub><br>
<sub>Python・MuJoCo・転倒角の誤差 最大 0.11°・仕込んだ不具合 6/6</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/yukijames25/kyuyo-check"><img src="https://raw.githubusercontent.com/yukijames25/kyuyo-check/main/assets/hero.png" alt="kyuyo-check"></a>

**[kyuyo-check](https://github.com/yukijames25/kyuyo-check)**<br>
給与明細を<b>写真から読み取り（端末内の OCR）</b>、最低賃金・割増率・社会保険料率と突き合わせる。どの結果にも計算式と出典を付ける。<br>
<sub>Check your payslip — photo OCR on your device — against official 2026 rates, with a formula and source for every line.</sub><br>
<sub>1 枚の HTML・通信なし・tesseract.js（前処理つき）・[ブラウザで試す](https://yukijames25.github.io/kyuyo-check/)</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://yukijames25.github.io/bunshindan/"><img src="assets/bunshindan-hero.png" alt="ぶんしんだん"></a>

**[ぶんしんだん](https://github.com/yukijames25/bunshindan)** 🆕<br>
8 問に答えると、<b>実在する分子からあなたの「分身」</b>を 1 つ選ぶ化学式診断。友だちにリンクを送ると、2 人の分子を混ぜたときの反応が出る。架空の分子・反応は出さず、記録のない組み合わせは「記録された反応はありません」と出す。<br>
<sub>Which real molecule are you? An 8-question quiz — every formula checked against PubChem, every reaction balanced and sourced.</sub><br>
<sub>1 枚の HTML・サーバーなし・分子 25 種・反応 16 件・push のたびに PubChem と照合・[診断してみる](https://yukijames25.github.io/bunshindan/)</sub>
</td>
<td width="50%" valign="top">
</td>
</tr>
</table>

## 🧰 こんな困りごとを、小さな道具で解決します

| 困りごと | つくったもの | 確かめた数字 |
|---|---|---|
| 自動字幕（CapCut・Premiere・Vrew）の校正に時間がかかる。1 行何字・1 秒何字なら読めるか基準がない | [**yomeru**](https://github.com/yukijames25/yomeru)：SRT/VTT を Netflix 日本語字幕ガイドの基準で点検し、禁則つき改行・分割・句読点・数字・フィラー・表記ゆれを直す。動画に重ねて確認（[すぐ試せる](https://yukijames25.github.io/yomeru/)） | ガイドの規則から決めた正解 42/42、通信なし |
| 個人情報を守りながら生成 AI を業務に使いたい | [**nanashi**](https://github.com/yukijames25/nanashi)：名簿で名前を伏せて戻す（[すぐ試せる](https://yukijames25.github.io/nanashi/)） | 名前が残った文章 7/10 → 初見のデータで 3/8・0/4 → さらに修正 |
| 経費精算が、登録番号・税額の端数・宛名・二重申請で経理から差し戻され、何日も止まる | [**modoranu**](https://github.com/yukijames25/modoranu)：国税庁 Q&A（令和8年5月改訂）のルールで差し戻し点を提出前に洗い出す。2026年10月からの経過措置 70% にも対応（[すぐ試せる](https://yukijames25.github.io/modoranu/)） | 公式 Q&A の条件から決めた正解 44/44、通信なし |
| 総務・人事・情シスに FAQ と同じ質問が毎日来る。生成 AI だと規程にないことを答えかねない | [**kikeba**](https://github.com/yukijames25/kikeba)：社内 FAQ の原文だけで答え、言い換え（PW＝パスワード 等）をそろえて検索。答えられない質問は窓口に回し、FAQ に足す候補として記録（[すぐ試せる](https://yukijames25.github.io/kikeba/)） | 調整に使っていない質問で 7/8 |
| 稟議が「この金額は誰の決裁？」「合議は要る？」で止まり、分割発注や規程の穴にも気づけない | [**michisuji**](https://github.com/yukijames25/michisuji)：決裁権限規程の表から承認ルートと合議先を出し、継続契約は総額で判定。分割発注の疑いと規程の金額帯の抜けも見つける（[すぐ試せる](https://yukijames25.github.io/michisuji/)） | 手で決めた正解 31/31、通信なし |
| 請求書のインボイス登録番号を、取引先ごとに確かめるのが手間 | [**toroku**](https://github.com/yukijames25/toroku)：国税庁の検査用数字の式で、打ち間違い・桁不足・全角・T 抜け・マスタとの不一致を一括チェック（[すぐ試せる](https://yukijames25.github.io/toroku/)） | テスト 37/37、1 万行を約 60 ms |
| 「〇日以内」「〇営業日後」の期限を、祝日や年末年始で数え間違える | [**kijitsu**](https://github.com/yukijames25/kijitsu)：内閣府の祝日データで期限と営業日を数え、飛ばした日と根拠条文を出す（[すぐ試せる](https://yukijames25.github.io/kijitsu/)） | 手で決めた正解 29/29（GW・年末年始・閏年・応当日なし） |
| 古いシステムのデータ（文字コード・固定長・COBOL）を扱いたい | [**kanjiframe**](https://github.com/yukijames25/kanjiframe)：EBCDIC の日本語を変換・照合 | 移行担当役のつまずき 10 → 3 → 1 件 |
| スプレッドシートの在庫表が、入力ミスでいつの間にか狂う | [**zaikoban**](https://github.com/yukijames25/zaikoban)：入庫・出庫を検査してから台帳に足す Apps Script | 期末在庫 30/30、仕込んだ入力ミス 13/13 検出・誤停止 0、店主役の AI 43/45 → 45/45 |
| Google フォーム・ドライブの共有ミスを先に見つけたい | [**miemie**](https://github.com/yukijames25/miemie)：読み取り専用の点検スクリプト | 正解表33件で誤報0、先生役の判断 15/17 → 12/12 |
| PC の設定を点検して、報告書や依頼文まで作りたい | [**kenshin**](https://github.com/yukijames25/kenshin)：厚労省チェックリストの番号で点検 | 正解表 114/114、実機の PC でも確認 |
| 規則の文書と実データの照合を自動にしたい | [**tannimap**](https://github.com/yukijames25/tannimap)：便覧から規則を作り、単位を照合 | AI が作った規則と正解の一致 100%（3大学） |
| 美容室で、なりたい髪型をうまく伝えられない | [**kamigata**](https://github.com/yukijames25/kamigata)：写真の上の線を「鎖骨下 2cm」などの言葉にしたオーダー票（[すぐ試せる](https://yukijames25.github.io/kamigata/)） | 代役テスト 5/5、目印の押し直しのずれ 最大 0.24cm、外への通信 0 件 |

## 🤖 AI駆動開発の進め方

1. **作る前に調べる** — 困りごとの証拠と既存の道具を調べ、「作らない理由」を先に探します（今日も候補を10個以上捨てています）
2. **AI と小さく作る** — 読み取り専用・通信なしなど、安全側に倒して作ります
3. **利用者役の AI に使わせる** — 実際の依頼と資料だけを渡し、つまずいた所を直して、測り直します
4. **数字で残す** — 上の表と各 README のように、確かめた結果を README と [Zenn](https://zenn.dev/yukidev25) に書きます

<sub>Research first, build small with AI, let a stand-in user (an AI given only a real request) use it, fix where it stumbled, and measure again.</sub>

## 📮 お仕事のご相談

Excel・Google Workspace の自動化、データの変換・照合、生成 AI の業務への組み込み、PC や設定の点検、小さな社内ツールなどのご相談を受け付けています。

- **[ご相談フォーム（GitHub Issue）](https://github.com/yukijames25/yukijames25/issues/new?template=work.yml)** — 公開される場なので、困りごとの概要だけを書いてください。詳しいお話は非公開の場でうかがいます。
- **[クラウドワークス（yukidev25）](https://crowdworks.jp/public/employees/7355840)** — 契約・お支払いまでサイトの中で完結します。非公開のメッセージでご相談いただけます。

## 🌱 Other things I made

- **[kokuchi](https://github.com/yukijames25/kokuchi)** — 自分の開発物の告知を README から下書きし、予約して公式 X API で投稿する CLI。自動フォロー・いいね・リポストはしない。Node.js（依存なし）
- **[groovebot](https://github.com/yukijames25/groovebot)** — アカペラや鼻歌に合わせてノるロボット。まずシミュレーターで、あとで実機へ。Python
