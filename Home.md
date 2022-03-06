# KUTcs-Beamer

KUTcs は，高知工科大学経済・マネジメント学群[矢内先生](https://yukiyanai.github.io/jp/)の KUT-Beamer を改変した Beamer のテーマです．  
KUT-Beamer のヘッダやフッタをすっきりさせたテーマとなっています．また，25周年記念ロゴを挿入するオプションも追加しました．

## スタイルファイルのダウンロード

`$ git clone https://github.com/falke727/KUT-Beamer.git`  
`$ cd KUT-Beamer`  
`$ git checkout cs`  

## KUTロゴファイルのダウンロード
### 25周年記念ロゴは高知工科大教職員のみ利用可能

以下の学内ページへアクセスして，管理運用容量を読んだ後に `2016_logo05.jpg`, `2016_logo07.jpg`, `2016_logo09.jpg` のファイルをダウンロードします．  
http://www.kochi-tech.ac.jp/kut_J/gakunai/internal/logomark.html

ダウンロードしたファイルは，先ほどクローンした `KUT-Beamer` ディレクトリに配置します．

## ファイルの展開と配置
### TeXLive を `/usr/local` 配下にインストールしていることを仮定
### カレントディレクトリは `KUT-Beamer` であると仮定

`$ sudo mkdir -p /usr/local/texlive/texmf-local/tex/latex/beamer/logo`  
`$ sudo cp beamer* /usr/local/texlive/texmf-local/tex/latex/beamer`  
`$ sudo cp 2016_logo* /usr/local/texlive/texmf-local/tex/latex/beamer/logo`  
`$ sudo mktexlsr`

## cs ファイルだけのオプション
25周年ロゴをタイトルに追加して，各フレーム右上のロゴを25周年記念ロゴに変えるオプション `tflogo` は以下のようにして使います．  
`\usetheme[nonav,simplefoot,jp,tflogo]{KUTcs}`