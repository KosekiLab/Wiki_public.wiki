このページは報告会や発表会の資料作成，論文投稿などで用いる文書処理ソフトウェアLaTeXについてまとめているページです。

# TeXとは

本研究室では、基本的にTeX（読み方は、テフ、テックなど）という文章組版システムを用いて論文・資料作成を行います。
組版とは、文章などのレイアウトを行うなどという意味です。
TeX は Microsoft Word や一太郎などのワープロソフトとは違い、ソースファイルを作成し、コンパイル、プレビューという手順を踏みます。

TeXの利点として

- *数式の出力が非常に綺麗で、高品質な組版が可能であること*
- *現存する様々なOSに移植されていること*

等が挙げられます。
そのうち，LaTeXはマクロ機能を用いたTeXの拡張で最もよく使われるものです。

# LaTeXのインストールの手順
## TeXLive
TeXLiveは幅広いOSで使えるように開発されている世界最大のTeXの集大成です。

公式サイト
https://www.tug.org/texlive/

1. 下記のサイトURLからインストーラ install-tl-windows.exe をダウンロード
https://www.tug.org/texlive/acquire-netinstall.html

2. インストーラに従ってインストール

2018年5月追記：**現在はオンライン環境でもTex文書を書けます**。[Overleaf](https://www.overleaf.com/16096826btsncjjghdvh#/61499327/)や[sharelatex](https://ja.sharelatex.com/)が候補になるでしょう。

# LaTeXの使い方
[参考資料](https://ossyaritoori.hatenablog.com/entry/2017/02/11/TexStudio%E3%81%AE%E4%BD%BF%E3%81%84%E5%BE%97_%E4%BE%BF%E5%88%A9%E6%A9%9F%E8%83%BD%E9%9B%86)

[参考資料](https://github.com/KosekiLab/LaTeX_template/blob/master/template/faq/LaTeX_FAQ.pdf)

# BibTeX
TeXに参考文献を挿入するときに利用するパワフルなツールです。
論文管理システムMendeleyと協調させることでMendeleyの論文リストから
自動でTeX用の参考文献ファイルを生成してくれます。

学会論文や修論・博論などはBibTeXを用いて参考文献を作成すると楽でしょう。.bibファイルは[Mendeley](https://sites.google.com/site/hflabwiki/mendeley)を用いれば簡単に作成することができます。特に指定がない場合，日本語論文・英語論文のおすすめは下記です。

### 日本語文献の場合
```latex
\bibliographystyle{tipsj}
\bibliography{ref.bib}
```

### 英語文献の場合
```latex
\bibliographystyle{ieeetr}
\bibliography{ref.bib}
```

## 修正法
(in Japanese)をつけたかったり，学会の規定に従って微修正したいことがあるかと思います。
その場合は，`.bbl`を開いて中身を本体の`.tex`にコピペし，`\bibliographystyle`と`\bibliography`をコメントアウトしましょう。


# LaTeXの古関研テンプレート

古関研では主に

- 論文形式の発表会資料
- レポート形式の報告会資料

の２つの文書が使われます。

他にも，

- 電気系輪講資料
- 電気学会関連
- IEEE関連

などがあります。

現在それらのサンプルやテンプレートをGitHub上に順次置いているところです。

https://github.com/KosekiLab/LaTeX_template

ぜひ，クローンorダウンロードして活用してください。

(注意)
プリアンブル部には用いるパッケージなどを記述しますが，人によって用いるものが違うので各テンプレートにおいては最小構成のプリアンブルでテンプレートを作成しました。
足りないパッケージの宣言などは各自追加してください。(例 : \usepackage{...})

# Tips
## フォント埋め込み
国際会議に投稿する際は，pdfにフォントを埋め込む必要があります。
そのためには，
`documentclass`
の次の行に下記を記述しましょう。
`\AtBeginDvi{\special{pdf:mapfile dlbase14.map}}`

それでもだめな場合，Acrobatで埋め込むか，AdobePDfやPrimoPDFなどのPDFプリンタで印刷して再度PDFを生成しましょう。

## txfontsの問題点
TeX Liveではなく，あべのりさんのTeXインストーラによりtex環境をインストールした場合のフォントに関する重要な問題を見つけたので共有いたします。

参考文献
[PDFを生成したときtxfontsを使ったTeX文書でフォントが変わる問題の対処法メモ](http://ichiro-maruta.blogspot.jp/2011/03/pdf-txfonts-tex.html)

これを使うと，電気学会推奨の
`\usepackage[varg]{txfonts}`
を使う場合，勝手にフォントがTimes New Romanに置き換えられてしまいます。
修正法は，
C:\w32tex\share\texmf-dist\dvipdfmx\config\dvipdfmx.cfg
の末尾に`f  txr2.map`を一行追加するだけです。

## US letterサイズの原稿の作成法
ACCやCDCなどは，A4でなくLetterサイズでの投稿が求められます。
プリアンブル部に記述してもうまくいかない場合，コマンドプロンプトで下記を実行しましょう。
`dvipdfmx -p letter hoge.dvi`

#ps2pdf.batを使ったeps-pdf変換
Texが入っていれば十中八九このbatファイルが存在するので，
`ps2pdf.bat *.eps`
を実行することで任意のepsをpdfに変換可能です。ただ，こうして生成されるpdfは余白が多いため以下の手順を踏んでcropしてください。

## epstopdf
以下は，[FigTools](https://github.com/ThomasBeauduin/FigTools)を使わず，MATLABの`saveas`で.epsを作ってしまった人や，[Metafile to EPS Converter](http://qiita.com/tubo28/items/1f8672fb164aafa9ab31)でeps画像を作ってしまった人向けです。通常はFigToolsで直でpdfを作ったり，PowerPointでpdfを出力し，[pdfcrop](http://acetaminophen.hatenablog.com/entry/2015/07/18/233500)しましょう。

----------------
.epsでなく，画像を全て.pdfにして埋め込むと，コンパイルが何倍も早くなるだけでなく，出力されるpdfの容量も減少します。下記コマンドでディレクトリ内の.epsを全て.pdfに変換し，includegraphicsしましょう。
.epsから変換される.pdfのpapersizeも.epsのboundingboxになるため，mediabbによる.xbb生成との相性もよいです。

1. Perlのインストール
例：strawberryperl
2. コマンドプロンプトの起動
エクスプローラで変換したいフォルダに行き，ディレクトリのところに`cmd`と打ち込む。
2. 変換
* カレントディレクトリ内のみ変換
コマンドプロンプトで下記を実行。
`for %s in (*.eps) do epstopdf %s`
* サブディレクトリも含めて変換
コマンドプロンプトで下記を実行。
`for /r %s in (*.eps) do epstopdf %s`
参考：[Windowsでファイルの拡張子をまとめて変更する（コマンドプロンプト編）](http://www.atmarkit.co.jp/fwin2k/win2ktips/761renext/renext.html)


## dvipdfmxを用いる際のPDFのバージョン変更
論文提出では時々，PDFのバージョンによって上手く提出できない場合があります。
dvipdfmxはデフォルトでは1.6以降の1.Xのバージョンを指定するようですが，この場合1.4基準でコンパイルする必要があります。

AdobeProを持っている方はAdobeから変更可能ですが，じつはコンパイル時に
`dvipdfmx -V 4 hoge.dvi`
とすることで，バージョンを指定してコンパイルすることが可能です。

その際，埋めこむ図表がpdf1.5以降の形式だとエラーが出るので個人的（by李）にはfigureはpdfだけでなくepsでも持っておいたほうが無難かと思われます。

# (La)TeXの書籍
- [LaTeX2ε美文書作成入門](https://www.amazon.co.jp/%E6%94%B9%E8%A8%82%E7%AC%AC7%E7%89%88-LaTeX2%CE%B5%E7%BE%8E%E6%96%87%E6%9B%B8%E4%BD%9C%E6%88%90%E5%85%A5%E9%96%80-%E5%A5%A5%E6%9D%91-%E6%99%B4%E5%BD%A6/dp/4774187054)
王道です。LaTeXを初めて扱う人が最初に読むべき本。
- [LaTeX2e辞典~用法・用例逆引きリファレンス](https://www.amazon.co.jp/LaTeX2e%E8%BE%9E%E5%85%B8-%E7%94%A8%E6%B3%95%E3%83%BB%E7%94%A8%E4%BE%8B%E9%80%86%E5%BC%95%E3%81%8D%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9-DESKTOP-REFERENCE-%E5%90%89%E6%B0%B8-%E5%BE%B9%E7%BE%8E/dp/4798118141)
LaTeXの機能並びに色々なパッケージのコマンドリファレンス，用例集。
- [LATEX2εコマンドブック](https://www.amazon.co.jp/LATEX2%CE%B5%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%83%96%E3%83%83%E3%82%AF-%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%83%96%E3%83%83%E3%82%AF%E3%82%B7%E3%83%AA%E3%83%BC%E3%82%BA-%E8%97%A4%E7%94%B0-%E7%9C%9E%E4%BD%9C/dp/4797322802)
LaTeXのコマンドリファレンス，マクロを組む人向けの記述もあり。パッケージのことは書いていない。
- [TEXブック―コンピュータによる組版システム](https://www.amazon.co.jp/TEX-%E3%83%96%E3%83%83%E3%82%AF%E2%80%95%E3%82%B3%E3%83%B3%E3%83%94%E3%83%A5%E3%83%BC%E3%82%BF%E3%81%AB%E3%82%88%E3%82%8B%E7%B5%84%E7%89%88%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0-%E3%82%A2%E3%82%B9%E3%82%AD%E3%83%BC%E3%83%BB%E9%9B%BB%E5%AD%90%E5%87%BA%E7%89%88%E3%82%B7%E3%83%AA%E3%83%BC%E3%82%BA-%E3%83%89%E3%83%8A%E3%83%AB%E3%83%89%E3%83%BB-%E3%82%AF%E3%83%8C%E3%83%BC%E3%82%B9/dp/4756101208)
TeXの原典。今ではplain TeXでマクロを組む人のための本。研究室にあります。英語版はpdfが落ちている。
- [文書処理システムLATEX2ε](https://www.amazon.co.jp/%E6%96%87%E6%9B%B8%E5%87%A6%E7%90%86%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0LATEX2%CE%B5-%E3%83%AC%E3%82%B9%E3%83%AA%E3%83%BC-%E3%83%A9%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88/dp/4894711397/ref=sr_1_1?__mk_ja_JP=%E3%82%AB%E3%82%BF%E3%82%AB%E3%83%8A&keywords=latex+lamport&qid=1554277632&s=books&sr=1-1-catcorr)
LaTeXの原典。LaTeXの隠しコマンドについても書いてあったと思う。

# Link
## LaTeX の作法
- [アカデミックヤクザにキレられないためのLaTeX論文執筆メソッド](https://qiita.com/suigin/items/10960e516f2d44f6b6de)
- [イショティハドゥスにキレられないための LaTeX 論文執筆メソッド](https://qiita.com/Ishotihadus/items/bbbb85f54e6a4e7aaac0)
- [使ってはいけない LaTeX のコマンド・パッケージ・作法](http://ichiro-maruta.blogspot.jp/2013/03/latex.html)

## インストール
- [TeXLive 公式ホームページ](https://www.tug.org/texlive/)
- [Windows への TeX インストール（簡単 W32TeX・前編）](http://acetaminophen.hatenablog.com/entry/2015/05/16/142557)
- [Windows への TeX インストール（W32TeX・発展編）](http://acetaminophen.hatenablog.com/entry/2015/05/17/001048)

## pdfcrop
- [LaTeX で PDF の一部だけ表示したい(1)](http://acetaminophen.hatenablog.com/entry/2015/07/18/233500)

## PowerPointに用いるLaTeXの数式画像の生成
- [IguanaTex](http://www.jonathanleroux.org/software/iguanatex/)
- [pptTeX](http://naitaku.github.io/pptTeX/)
- [TeX2img のすゝめ：詳しい使い方（改訂版）](http://acetaminophen.hatenablog.com/entry/tex2img-gui)


