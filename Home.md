テーマの使用方法
============

パラメータ引数
---------------------------------
通常のmoodleへのアクセスに使われるURLに対して、chiloflag パラメータを付加します（GETメソッド）  
chiloflag パラメータはビットフラグにより機能を表現します。

|ビット|内容|
|---|---|
|0|デフォルト状態を表示する|
|1|iBooks に戻るリンクを表示する|
|2|シンプル表示を解除する|
|3|iBooks に戻るリンクを表示する + シンプル表示の解除|

例）  
http://example.net/course/view.php?id=2&chiloflag=2

デフォルトをシンプル表示にする方法
---------------------------------
theme/chilo/javascript/styleSwitcher.js の最初にある、  
ALLWAYS SIMPLE が trueの状態で、デフォルトをシンプル表示にすることができます。

    (function( window, document ){
    var /* 常に デザインをシンプル化する場合は、true にします*/
    ALLWAYS_SIMPLE = true,

デフォルトでシンプル表示をさせたくない場合は、false に切り替えてください。

表示・非表示をする箇所の設定
---------------------------------
theme/chilo/style/custom.css で、画面上での表示・非表示を設定できます。

例）タイトルの表示・非表示を切り替えたい場合  

表示  

    /* .simple-view h1, (4) タイトルを非表示にする */

非表示  

    .simple-view h1, /* (4) タイトルを非表示にする */

iBooksへ戻る の差し替え方法
---------------------------------
画像やURL先を変更したい場合、theme/chilo/javascript/styleSwitcher.js の以下を変更してください。

    elm.href      = 'ibooks:';
    elm.innerHTML = '<img src="/theme/chilo/pix/returniBooks.png">';

例）iBooksの戻る処理をやめ、指定のURLを入れたい場合  

    elm.href      = 'http://example.net/';


利用例
============
CHiLOテーマは、画面を非表示にしてしまう性質上、サイト全体のテーマとして利用すると影響範囲が大きいので、  
サイトの利用目的がCHiLO以外も利用しているのであれば、特定のコースだけ設定することをお勧めします。

設定方法
---------------------------------
1. 管理者でMoodleにログインしてテーマ設定（/admin/settings.php?section=themesettings）に移動
2. コーステーマを許可する
3. コース作成時に、アピアランスの項目でChiloのテーマを強制する
