# 英文CVの更新

原稿は `cv.tex`、サイトのCVアイコンから開くファイルは `cv.pdf` です。
原稿とフッターの更新年月を編集し、このフォルダで次のコマンドを実行してください。

```sh
latexmk -pdf cv.tex
latexmk -c cv.tex
```

OverleafではコンパイラにpdfLaTeXを指定できます。生成されたPDFがA4・2ページに収まっていることを確認し、原稿とPDFを一緒に更新してください。
