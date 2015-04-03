本節では chilo テーマの基本的な使用方法とカスタマイズの方法を記述します．

## パラメータ引数

iBooks 等から chilo テーマでカスタマイズされた画面を表示させるには，通常の moodleへのアクセスに使われる URL に対して，chiloflag パラメータを付加します（GET メソッド）．chiloflag パラメータはビットフラグにより機能を表現します（表 1）．

表1 chiloflag パラメータ

|ビット|内容|
|---|---|
|1|iBooks に戻るリンクを表示する|
|2|シンプル表示を解除する|

以下に指定例を示します．

* iBook に戻るリンクを表示する  
https://chilo-dev-lms26p.ueo.co.jp/course/view.php?id=2&chiloflag=1
* シンプル表示を解除する  
https://chilo-dev-lms26p.ueo.co.jp/course/view.php?id=2&chiloflag=2
* iBooks に戻るリンクを表示 + シンプル表示の解除  
https://chilo-dev-lms26p.ueo.co.jp/course/view.php?id=2&chiloflag=3
* デフォルト状態（PC から見た状態）を確認する  
https://chilo-dev-lms26p.ueo.co.jp/course/view.php?id=2&chiloflag=0

## 常にシンプル表示にする方法

theme/chilo/javascript/styleSwitcher.js の最初にある ALLWAYS SIMPLE を trueに書き換えることで，引数の指定にかかわらず，常にシンプル表示にすることができます．

    (function( window, document ){
    var /* 常に デザインをシンプル化する場合は、true にします*/
    ALLWAYS_SIMPLE = false,

## タイトルの表示・非表示

theme/chilo/style/custom.css の最初の方にある，以下を変更することでタイトルの表示，非表示を設定できます．

    /* 要素の非表示 */
    /* .simple-view h1, (4) タイトルを非表示にする */

## 「iBooks へ戻る」リンク画像の差し替え方法
theme/chilo/pix/returniBooks.png が，「iBooks へ戻る」リンクの画像ファイルです．画像を変更する場合はこれを差し替えて下さい．