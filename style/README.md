# yonago-j.sty の使い方

米子高専・情報システムコースの「レポートの書き方」（2023年4月10日版）に沿って，表紙・本文・図表・参考文献を整える非公式の LuaLaTeX 用スタイルです。`ltjsarticle` で使います。

> **提出前に確認**  
> 原資料では Microsoft Word での作成と PDF での提出を指定しています。LuaLaTeX を使えるかは担当教職員の指示に従ってください。科目ごとに追加の指定がある場合も，そちらを優先してください。

## 1. まず PDF を作る

1. TeX Live の日本語環境を用意します。LuaLaTeX，LuaTeX-ja，`luatexja-fontspec`，`xurl`，`latexmk` を使います。和文の代替書体には原ノ味フォントを使います。
2. `yonago-j.sty` と UTF-8 で保存した `main.tex` を同じフォルダに置きます。スタイルを TeX Live のインストール先にコピーする必要はありません。
3. 次の例を `main.tex` に貼り付け，そのフォルダで `latexmk -lualatex main.tex` を実行します。

### そのまま試せる原稿

画像ファイルは不要です。氏名・番号・日付・実験結果は記入例です。提出時には自分の記録と実際に利用した文献に差し替えてください。

```latex
\documentclass{ltjsarticle}
\usepackage{yonago-j}

\title{Linux における行数の計測}
\author{米子 太郎}
\date{2026年12月17日}
\Jsetup{number=07,id=12345,experiment={2026年12月10日}}

\begin{document}
\maketitle

\section{目的}
ファイル末尾の改行の有無が，行数の計測結果に与える影響を調べる．

\section{実験方法}
Linux の基本操作には文献\cite{linux}を参照した．
\Jfigref{fig:flow}の手順で，表示上はともに3行のファイルを比較した．

\begin{Jfigure}{計測手順}{fig:flow}
  \fbox{ファイル作成}\quad$\rightarrow$\quad
  \fbox{wc -l を実行}\quad$\rightarrow$\quad
  \fbox{出力を比較}
\end{Jfigure}

\section{実験結果}
\Jtabref{tab:count}に計測結果を示す．

\begin{Jtable}{末尾の改行と計測結果}{tab:count}
  \begin{tabular}{lr}
    \hline
    末尾の改行 & 計測値 \\ \hline
    あり & 3 \\
    なし & 2 \\ \hline
  \end{tabular}
\end{Jtable}

\section{考察}
末尾の改行を除くと計測値が1減少した．
この結果は，改行文字の数を数えるという説明と整合する．

\begin{thebibliography}{9}
  \bibitem{linux}
  \JBook{三宅英明, 大角祐介}{新しい Linux の教科書}{}{}{SB クリエイティブ}{2015}
\end{thebibliography}
\end{document}
```

`main.pdf` ができたら，表紙の次のページが「1」で始まり，本文に「図 1」「表 1」「[1]」が出ていることを確認します。`latexmk` は参照番号が確定するまで必要に応じて再実行します。`lualatex main.tex` を直接使う場合は，参照の再実行警告が消えるまで同じコマンドを実行します。

## 2. 表紙をレポートの種類に合わせる

`\title` は題目，`\author` は提出者の氏名，`\date` は提出年月日です。**`\date` を省略するとビルドした日が入ります。** 後日再ビルドしても提出日を変えたくない場合は明記します。

`\Jsetup` は次の3例から該当するものを1つ選び，原稿例の設定と置き換えます。`number` は J コースでの通し番号，`id` は学籍番号です。

```latex
% 通常の課題
\Jsetup{number=07,id=12345}
```

```latex
% 個人実験
\Jsetup{number=07,id=12345,experiment={2026年12月10日}}
```

```latex
% 班実験
\Jsetup{
  number=07,
  id=12345,
  experiment={2026年12月10日},
  group={第2班},
  members={米子 太郎，山田 花子，佐藤 一郎}
}
```

`\maketitle` は `\begin{document}` の直後に1回だけ書きます。表紙の改ページと本文のページ番号の初期化は自動です。`titlepage` で囲む必要はありません。実験かどうかは入力した項目から判断するため，実施年月日の書き忘れは自分でも確認してください。

## 3. フォントを確認する

| 用途 | 和文の探索順 | 欧文 |
| --- | --- | --- |
| 本文・参考文献の各項目 | 游明朝 → BIZ UD明朝 → MS 明朝 → BIZ UDP明朝 → MS P明朝 | Times New Roman |
| 表紙・見出し・図表・キャプション | 游ゴシック → BIZ UDゴシック → MS ゴシック → BIZ UDPゴシック → MS Pゴシック | Arial |

通常は，指定書体が見つからない区分だけ代替書体を使い，ログに `Non-standard font` と出力します。たとえば，研究室の Ubuntu と手元の Windows では，同じ原稿でも改行やページ数が変わることがあります。`main.log` で `yonago-j fonts` を検索すると，実際に選ばれた書体が分かります。

**提出用にビルドするとき**は，冒頭の `\usepackage{yonago-j}` を次の1行に置き換えると，指定書体の不足をエラーとして検出できます。

```latex
\usepackage[strictfonts]{yonago-j}
```

最初のエラーで処理を止めるには `latexmk -lualatex -halt-on-error main.tex` を使います。`strictfonts` が確認するのはスタイルが選ぶ和欧文の書体です。数式用フォント，外部画像の文字，後から別パッケージで変更した書式は対象外です。

## 4. 本文を書く

| 項目 | スタイルの設定・使い方 |
| --- | --- |
| 用紙と余白 | A4・1段組み。表紙は四辺32 mm，本文は四辺15 mm |
| 文字サイズ | 本文・見出し・図表・キャプションは Word の10.5 pt相当。TeX では `10.5bp` と指定 |
| ページ番号 | 表紙には表示せず，本文の下部中央に1から表示 |
| 章・節・項 | `\section{目的}`，`\subsection{測定条件}`，`\subsubsection{室温}` の順に使い，番号は自動で付ける |
| 段落 | 空行で区切ると全角1字分を自動で字下げ。行頭の全角空白は不要。`\\` は段落を作らない |
| 句読点 | 通常の文章に入力した「、」「。」を組版時に「，」「．」へ変換。半角の `,` と `.` は変換しない |

引用文などで原文の句読点を保つ場合は `\Jliteral{「はい、そうです。」}` と書きます。`\Jliteral` は句読点の変換だけを止めるので，通常の LaTeX と同様に `%` は `\%` と書きます。`verbatim`，`verbatim*`，`thebibliography` 内は自動変換の対象外です。

文書全体で変換を止める場合は `\usepackage[keepmarks]{yonago-j}` を使います。`[strictfonts,keepmarks]` のように併用できます。

## 5. 図表を挿入する

| 用途 | 書き方 | 自動で付くもの |
| --- | --- | --- |
| 図 | `\begin{Jfigure}{図題}{fig:key}` ～ `\end{Jfigure}` | 図の直下中央に番号と図題 |
| 表 | `\begin{Jtable}{表題}{tab:key}` ～ `\end{Jtable}` | 表の直上中央に番号と表題 |
| 本文からの参照 | `\Jfigref{fig:key}`，`\Jtabref{tab:key}` | 「図 1」「表 1」のような種別と番号 |

`Jfigure` と `Jtable` では，`\caption` や `\label` を中に追加すると番号や参照が重複します。図題・表題と一意のラベルを開始時の引数に指定してください。標準の `figure` や `table` を使う場合は，図の後・表の前に自分で `\caption{...}\label{...}` を書きます。

### 外部のグラフを読み込む場合

`graphicx` は読み込み済みです。次の例では原稿と同じフォルダに `graph.pdf` を置きます。

```latex
測定結果を\Jfigref{fig:graph}に示す．

\begin{Jfigure}[htbp]{電圧と電流の関係}{fig:graph}
  \includegraphics[width=.8\linewidth]{graph.pdf}
\end{Jfigure}
```

- `[htbp]` は配置候補です。省略時も同じ設定で，紙面に収まらないと次ページなどへ移動します。
- **図を縮小すると，図内の文字も縮小されます。** 本文幅は180 mm なので，上の例では図の幅が144 mm になります。元のグラフを幅144 mm・文字10.5 ptで作り，書き出し時の余白や切り抜きを確認すると，文字サイズを保ちやすくなります。
- 外部画像にはスタイルの書体設定が及びません。作図側で和文を指定のゴシック体，欧文を Arial に設定します。表が横にはみ出す場合も，表全体を縮小する前に列見出しの折り返しや表の分割を検討します。

## 6. 引用と参考文献を書く

本文に続けて `thebibliography` を置くと「参考文献」の見出しが付きます。`{9}` は番号の表示幅の見本です。文献が10～99件なら `{99}` にします。番号は `\bibitem` を並べた順に決まります。

```latex
本文中では，文末の句点の前に番号を置く\cite{fpga}．

\begin{thebibliography}{9}
  \bibitem{fpga}
  \JBook{尼崎太樹, 飯田全広, 和知論}{FPGA の原理と構成}{天野英晴}{pp.61--63}{オーム社}{2016}

  \bibitem{guide}
  \JWeb{}{和文論文誌 投稿のしおり}{電子情報通信学会}{https://www.ieice.org/jpn/shiori/iss_mokuji.html}{2022年9月21日参照}
\end{thebibliography}
```

上の書誌情報は配布資料の記載例です。実際に参照した資料と日付を記入してください。

| コマンド | 引数を左から順に指定 |
| --- | --- |
| `\JBook` | `{著者}{書名}{編者}{章番号またはページ範囲}{発行所}{発行年}` |
| `\JWeb` | `{著者}{タイトル}{サイト管理者}{URL}{公開年月または参照年月日}` |
| `\Jurl` | `{URL}`。書誌情報を手書きするときにリンクなしで表示 |

- 該当しない引数にも `{}` を残します。書名のかぎ括弧，項目間のカンマ，末尾のピリオドは自動で入ります。著者を複数書くときは掲載順に半角カンマと半角スペースで区切り，資料の人数・「他」の表記規則に従います。
- `\JWeb` の第4引数には短縮していない URL を1行で書きます。URL 内の `_`，`%`，`#` はそのまま入力します。`\href` や `\url` で囲む必要はありません。
- Web 資料の公開年月を使えるのは，公開年月が明確で，その後の更新がない場合です。それ以外は参照年月日を記載します。
- 本文中で引用した箇所には `\cite{キー}` で番号を付けます。参考にしただけの資料も末尾の一覧に含めます。図表を引用した場合も，出典と自分の結果を読み手が区別できるようにします。

## 7. 困ったとき

| 症状・ログ | 確認すること |
| --- | --- |
| `File 'yonago-j.sty' not found` | `main.tex` と同じフォルダでビルドしているか，Windows でファイル名が `.sty.txt` になっていないか確認 |
| `This package requires ltjsarticle` | 先頭を `\documentclass{ltjsarticle}` に変更。ビルドには `-lualatex` を指定 |
| `ltjsarticle.cls` や `xurl.sty` が見つからない | `kpsewhich ltjsarticle.cls` と `kpsewhich xurl.sty` を実行。出力が空なら，使用中の TeX Live に該当パッケージがあるか確認 |
| `Non-standard font` または `Required font missing` | `main.log` で不足した区分を特定し，指定書体がある環境で再ビルド |
| `Missing cover field` | 警告に表示された項目名と `\Jsetup` の入力を照合。班実験では `experiment`，`group`，`members` をそろえる |
| 図表が `??`，引用が `[?]` | 参照キーの大小文字と重複を確認し，`latexmk -lualatex main.tex` を実行 |
| `Overfull \hbox` | ログが示す行付近の長い式・表・URL を PDF で確認し，改行や分割で調整 |
| 余白やキャプションの書式が変わった | `geometry`，`caption`，`titlesec` や独自のフォント設定がスタイルの設定を上書きしていないか確認 |

## 8. 提出前のチェックリスト

- [ ] 科目の作成方法・指定項目・提出期限を確認した。
- [ ] 表紙が1ページに収まり，題目・提出日・通し番号・学籍番号・氏名が正しい。実験では実施日，班実験では班名・班員も入っている。
- [ ] 指定フォントを確認し，提出に使う環境で出力した PDF を開いた。
- [ ] 本文は「である」調で統一し，文頭の不要な「私は」や箇条書き以外の体言止めを避けた。句読点・誤字・脱字も見直した。
- [ ] すべての図表を本文から番号で参照した。図題は下，表題は上にあり，軸ラベル・単位・凡例まで鮮明に読める。
- [ ] 文献番号・出典・参照日を確認し，未解決の参照やページ外へのはみ出しが残っていない。
- [ ] 提出用 PDF を次の形式に改名し，区切りに半角ハイフン `-` を使った。

**提出ファイル名**　`Jコースでの通し番号-学籍番号-氏名-題目名.pdf`

スタイルは PDF を自動で改名しません。たとえば Nushell では，次のようにビルド結果を残したまま提出用のコピーを作れます。

```nu
cp main.pdf "07-12345-米子太郎-Linuxにおける行数の計測.pdf"
```
