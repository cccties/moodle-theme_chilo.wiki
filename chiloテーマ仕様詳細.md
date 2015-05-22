## パラメータと引数

iBooks 等から chilo テーマでカスタマイズされた画面を表示させるには、通常の moodleへのアクセスに使われる URL に対して、_chiloflag_ パラメータを付加します（GET メソッド）。chiloflag パラメータはビットフラグにより機能を表現します（表 1）。

表1 chiloflag パラメータ

|ビット|内容|
|---|---|
|1|iBooks に戻るリンクを表示する|
|2|シンプル表示を解除する|

以下に指定例を示します。

* iBook に戻るリンクを表示する  
http://example.net/course/view.php?id=2&chiloflag=1
* シンプル表示を解除する  
http://example.net/course/view.php?id=2&chiloflag=2
* iBooks に戻るリンクを表示 + シンプル表示の解除  
http://example.net/course/view.php?id=2&chiloflag=3
* デフォルト状態（PC から見た状態）を確認する  
http://example.net/course/view.php?id=2&chiloflag=0

## 常にシンプル表示にする方法

_theme/chilo/javascript/styleSwitcher.js_ の最初の方にある _ALLWAYS SIMPLE_ を _true_に書き換えることで、引数の指定にかかわらず、常にシンプル表示にすることができます。

```javascript
(function( window, document ){
var /* 常に デザインをシンプル化する場合は、true にします*/
ALLWAYS_SIMPLE = false,
```

## タイトルの表示・非表示

_theme/chilo/style/custom.css_ の最初の方にある、以下の部分のコメントアウトをはずすことで、タイトルを非表示にできます。

```
/* .simple-view h1, (4) タイトルを非表示にする */
```

## 「iBooks へ戻る」リンク画像の差し替え方法
_theme/chilo/pix/returniBooks.png_ が、「iBooks へ戻る」リンクの画像ファイルです。画像を変更する場合はこれを差し替えて下さい。