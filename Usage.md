ファイルを`User Procedures`フォルダ以下の好きな場所にダウンロードします．

プロシージャファイルに以下のように記述することで，igor-writerが提供する関数が使えるようになります．
```igorpro
#include "writer.string" // 文字列に関する関数を読み込む 
#include "writer.wave"   // テキストウェーブに関する関数を読み込む
#include "writer" // その両方を読み込む
```

igor-writerでは， split, nullといった一般的な単語を関数名として使っています．関数名の重複を避けるためには，上の例のかわりに次のように書いてください．
```igorpro
#include "writer.static" // 関数をwriter#splitといった形式で使えるようになる
#include "w.static"      // 関数をw#splitといった形式で使えるようになる
```
