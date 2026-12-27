# Pentomino-Puzzle

## Windowsで実行する手順（PowerShell）

### 1. JDK 25を準備する

Windows用のJDK 25をインストールし、JDKの `bin` フォルダーを環境変数 `Path` に追加します。PowerShellを開き直し、次の両方でバージョンが25で始まることを確認します。

```powershell
java -version
javac -version
```

### 2. コンパイルして解を探索する

エクスプローラーで、このREADMEと `pom.xml` があるプロジェクトのルートを開きます。アドレスバーに `powershell` と入力してEnterキーを押し、次のコマンドを上から順に実行します。

```powershell
$sources = Get-ChildItem -Path .\src\main\java\pentomino\*.java
javac --release 25 -encoding UTF-8 -d .\target\classes $sources.FullName
java -cp .\target\classes pentomino.Main
```

実行中は盤面が順に表示されます。解の総数（2,339件）と出力先が表示されるまで待ちます。再実行すると `target\web` 内の生成ファイルは上書きされます。

### 3. ブラウザで盤面を開く

同じPowerShellで次のコマンドを実行します。

```powershell
Start-Process .\target\web\index.html
```

「解 1 / 2339」と6列×10行の盤面が表示されれば成功です。別の解を表示する方法は [STEP 4](src/README.md#ブラウザで確認する方法) を参照してください。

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
