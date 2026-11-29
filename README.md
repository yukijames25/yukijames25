<p align="center">
  <img src="assets/banner.png" alt="YukiDev — 日本の「めんどう」を、AIと小さな道具で。" width="100%">
</p>

<p align="center">
  大学生です。日本の現場に残る「めんどう」な形式を、AI エージェントが扱えるようにする小さな道具を作っています。<br>
  <sub>A university student building small, dependency-free tools that let AI agents handle Japan's messy real-world formats.</sub>
</p>

<p align="center">
  <a href="https://zenn.dev/yukidev25"><img src="https://img.shields.io/badge/Zenn-yukidev25-3EA8FF?style=flat-square&logo=zenn&logoColor=white" alt="Zenn"></a>
  <img src="https://img.shields.io/badge/Python-stdlib%20only-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Claude%20Code-skills%20%2B%20MCP-D97757?style=flat-square" alt="Claude Code">
  <img src="https://img.shields.io/badge/TypeScript-React-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
</p>

## 🛠 Projects

<table>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/yukijames25/masume"><img src="https://raw.githubusercontent.com/yukijames25/masume/main/assets/hero.png" alt="masume"></a>

**[masume](https://github.com/yukijames25/masume)**<br>
Excel方眼紙（神エクセル）の申請書を、AI が壊さずに読み書きする。<br>
<sub>Fill Japanese grid-style Excel forms without breaking them.</sub><br>
<sub>Python・MCP・Claude Code スキル・ブラウザ版</sub><br>
📝 [Zenn](https://zenn.dev/yukidev25/articles/fe349484127386)
</td>
<td width="33%" valign="top">
<a href="https://github.com/yukijames25/kanjiframe"><img src="https://raw.githubusercontent.com/yukijames25/kanjiframe/main/assets/hero.png" alt="kanjiframe"></a>

**[kanjiframe](https://github.com/yukijames25/kanjiframe)**<br>
メインフレームの日本語データ（EBCDIC の漢字・カナ、COBOL）を、手元と AI で読み書きする。<br>
<sub>Read and write Japanese mainframe data (IBM930/939, COMP-3).</sub><br>
<sub>Python・MCP・JDK と全コード照合</sub><br>
📝 [Zenn](https://zenn.dev/yukidev25/articles/4950a2821d533c)
</td>
<td width="33%" valign="top">
<a href="https://github.com/yukijames25/tannimap"><img src="https://raw.githubusercontent.com/yukijames25/tannimap/main/assets/hero.png" alt="tannimap"></a>

**[tannimap](https://github.com/yukijames25/tannimap)**<br>
自分の大学の便覧で、自分の単位と履修予定を照らし合わせる。AI が便覧を読む。<br>
<sub>Check your credits against your own university handbook.</sub><br>
<sub>Python・AI スキル・オフラインのブラウザ版</sub><br>
📝 [Zenn](https://zenn.dev/yukidev25/articles/ee3d255560f0d8)
</td>
</tr>
</table>

### 🔒 現場の個人情報を守る道具

<table>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/yukijames25/miemie"><img src="https://raw.githubusercontent.com/yukijames25/miemie/main/assets/hero.png" alt="miemie"></a>

**[miemie](https://github.com/yukijames25/miemie)**<br>
先生が、自分の Google フォームとドライブの共有ミス（結果の概要を表示など）を、配る前に自分で見つける。<br>
<sub>Self-check your own Google Forms/Drive sharing. Read-only.</sub><br>
<sub>Apps Script・読み取り専用・管理者権限なし</sub><br>
📝 [Zenn](https://zenn.dev/yukidev25/articles/b4cfc808821815)
</td>
<td width="33%" valign="top">
<a href="https://github.com/yukijames25/kenshin"><img src="https://raw.githubusercontent.com/yukijames25/kenshin/main/assets/hero.png" alt="kenshin"></a>

**[kenshin](https://github.com/yukijames25/kenshin)**<br>
診療所・薬局の PC を、厚労省のサイバーセキュリティ対策チェックリストの番号で点検する。<br>
<sub>Read-only clinic PC check against Japan's MHLW checklist.</sub><br>
<sub>PowerShell・ダブルクリック・事業者への依頼文つき</sub>
</td>
<td width="33%" valign="top">
<a href="https://github.com/yukijames25/nanashi"><img src="https://raw.githubusercontent.com/yukijames25/nanashi/main/assets/hero.png" alt="nanashi"></a>

**[nanashi](https://github.com/yukijames25/nanashi)**<br>
名簿で児童・利用者の名前を伏せて AI に聞き、回答を元の名前に戻す。<br>
<sub>Mask names from your roster before pasting into AI, then restore.</sub><br>
<sub>1枚の HTML・通信なし</sub>
</td>
</tr>
</table>

### 🧩 AI と作るための道具

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/yukijames25/kumitate"><img src="https://raw.githubusercontent.com/yukijames25/kumitate/main/assets/hero.png" alt="kumitate"></a>
</td>
<td width="50%" valign="top">

**[kumitate](https://github.com/yukijames25/kumitate)**<br>
ソフトの構成をパネルと矢印で設計し、そのまま Claude Code に部品ごとに作らせる・直させる。担当外のファイルを触ったら知らせる。<br>
<sub>Design as panels and arrows, then let Claude Code build or fix each part.</sub><br>
<sub>Node.js（依存なし）・Claude Code・ローカルの Web 画面</sub>
</td>
</tr>
</table>

## 📐 How I build

作る前に調べます。作ったら「利用者役の AI」に実際の依頼だけを渡して使わせ、つまずいた所を直して測り直しています。

| | 確かめたこと | 結果 |
|---|---|---|
| **masume** | 実在の役所の様式に、上司の口頭の依頼どおり記入できるか | 正しい欄に入った事実 19/19 → 20/20、黙って誤記入 1 → 0 |
| **kanjiframe** | 移行エンジニア役が、仕込んだデータの問題を見つけられるか | つまずき 10 → 3 → 1 件、問題の検出 3/4 → 4/4 |
| **tannimap** | AI が初めて見る3大学の公開資料から、正しい規則を作れるか | 落とし穴 6/6・9/9・8/8、正解との一致 100% |
| **miemie** | 先生役が、点検結果だけを見て、直すもの・残すものを正しく判断できるか | 正しく判断できた行 15/17 → 9/11 → 12/12、正解表 33件で誤報 0 |
| **kenshin** | 事務長・薬剤師・院長役が、報告書だけでチェックリストを埋め、事業者に頼めるか | 設定の「いいえ」を全部見抜けた 3回とも、迷った点 9 → 6 → 6、正解表 114/114 |
| **nanashi** | 先生役が自分で書いた名簿と文章で、名前が漏れないか | 名前が残った文章 7/10 → 初見のデータで 3/8・0/4 → 直して残る形は確認表示に出す |

<sub>Research first, then let a stand-in user (an AI given only a real request) use the tool, fix where it stumbled, and measure again.</sub>

## 🌱 Other things I made

- **[worthit](https://github.com/yukijames25/worthit)** — 満足度（👍/👎）から、これからの買い物を最適化する家計簿。React 19 + Supabase。[Live demo](https://worthit-sigma.vercel.app)
- **[groovebot](https://github.com/yukijames25/groovebot)** — アカペラや鼻歌に合わせてノるロボット。まずシミュレーターで、あとで実機へ。Python
