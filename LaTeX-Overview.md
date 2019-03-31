このページは報告会や発表会で用いるLaTeXについてまとめているページです。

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
[LaTeX Install](https://sites.google.com/site/hflabwiki/tools/latex/latex-install)のページでLaTeXのインストールの手順を説明します。

2018年5月追記：**現在はオンライン環境でもTex文書を書けます**。[Overleaf](https://www.overleaf.com/16096826btsncjjghdvh#/61499327/)や[sharelatex](https://ja.sharelatex.com/)が候補になるでしょう。

# LaTeXの使い方
[LaTeX Editor](https://sites.google.com/site/hflabwiki/tools/latex/latex-editor)のページでLaTeXを使ってソースファイルをコンパイルする方法や
エディタの紹介をします。

# LaTeXで使える便利なツール
[LaTeX Tools](https://sites.google.com/site/hflabwiki/tools/latex/latex-tools)のページでLaTeXで使える便利なツールを紹介します。

# LaTeXの古関研テンプレート

堀藤本研では主に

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

