# Pentomino-Puzzle

## STEP 1　探索した解をJavaで保存する

6列×10行の盤面で、反転による重複を除いた解を発見順に取得できるようにしました。

## STEP 2　解をJavaScriptファイルに出力する

プロジェクトのルートから `pentomino.Main` を実行すると、探索した全解を発見順に `target/web/solutions.js` に書き出します。再実行するとファイルを上書きします。

## STEP 3　HTMLとCSSで盤面を作成する

最初の解をHTMLに記述し、CSS Gridで6列×10行に配置しました。12種類のピースを色と文字で区別できます。

## STEP 4　JavaScriptで解を表示する

HTMLに固定していた盤面を、`solutions.js` のデータから生成するように変更しました。Javaの実行後に `target/web/index.html` をブラウザで開くと、最初の解と解の総数が表示されます。

各STEPの実装内容、別の解を表示する方法、検証結果は [src/README.md](src/README.md) に記載しています。
# Pentomino-PuzzleHTML
