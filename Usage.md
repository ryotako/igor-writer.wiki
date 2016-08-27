ファイルを`User Procedures`フォルダ以下の好きな場所にダウンロードします．

プロシージャファイルに以下のように記述することで，igor-writerが提供する関数が使えるようになります．
```igorpro
#include "writer" 

Function/WAVE list2wave(s)
  String s
  return writer#split(s,";") // 接頭辞 writer# を付けて関数を呼び出す．
End

```

`writer#`という接頭辞が必要なのは関数名の重複を避けるためです．接頭辞に`writer#`は長すぎると思われる方，あるいは既にwriterというモジュール名を使用している方は，代わりに以下のように書いてください.
```igorpro
#include "writer.w"  // 関数をw#splitといった形式で使えるようになる．
#include "writer.wr" // 関数をwr#splitといった形式で使えるようになる.
```
このようにして読み込まれるプロシージャファイルwriter.w.ipf， writer.wr.ipfの内容は，モジュール名を除いてwriter.ipfと同一です．