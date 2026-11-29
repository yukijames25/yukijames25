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

## 📐 How I build

作る前に調べます。作ったら「利用者役の AI」に実際の依頼だけを渡して使わせ、つまずいた所を直して測り直しています。

| | 確かめたこと | 結果 |
|---|---|---|
| **masume** | 実在の役所の様式に、上司の口頭の依頼どおり記入できるか | 正しい欄に入った事実 19/19 → 20/20、黙って誤記入 1 → 0 |
| **kanjiframe** | 移行エンジニア役が、仕込んだデータの問題を見つけられるか | つまずき 10 → 3 → 1 件、問題の検出 3/4 → 4/4 |
| **tannimap** | AI が初めて見る3大学の公開資料から、正しい規則を作れるか | 落とし穴 6/6・9/9・8/8、正解との一致 100% |

<sub>Research first, then let a stand-in user (an AI given only a real request) use the tool, fix where it stumbled, and measure again.</sub>

## 🌱 Other things I made

- **[worthit](https://github.com/yukijames25/worthit)** — 満足度（👍/👎）から、これからの買い物を最適化する家計簿。React 19 + Supabase。[Live demo](https://worthit-sigma.vercel.app)
- **[groovebot](https://github.com/yukijames25/groovebot)** — アカペラや鼻歌に合わせてノるロボット。まずシミュレーターで、あとで実機へ。Python
