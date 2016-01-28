Masterブランチの実装例ではPromiseを利用して非同期処理を記述しています。

JavascriptのPromiseには幾つかの種類があるのですが、Javascriptの仕様として策定されたES6でも採用されているPromiseA+を採用しています。

Promiseを利用すると従来のコールバックの問題であった、ネストが深くなってコードが書きづらい・読みづらいという問題を解消できます。

Promiseには独特のパターンがあるため、Promiseに慣れていない場合は難しさを感じるかもしれません。

KiiSDKではコールバックを利用することも可能ですので、慣れていない場合はコールバックを利用ください。

[ガイドドキュメント](http://documentation.kii.com/ja/guides/javascript/)や、[APIリファレンス] (http://docs.kii.com/references/js/storage/latest/) には両方の例が記載されています。