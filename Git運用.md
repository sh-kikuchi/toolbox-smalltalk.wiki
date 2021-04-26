## Git運用
- main (マスタ：最後、、、その時が来るまでは触れてはいけないもの。）
- develop (開発用ブランチ：作業中のものを適宜マージしていく。）
- feature(作業用ブランチ：作業項目ごとにブランチを切ること）

```
echo "# toolbox-smalltalk" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/sh-kikuchi/toolbox-smalltalk.git
git push -u origin main
```
