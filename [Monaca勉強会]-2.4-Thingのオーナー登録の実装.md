[修正する箇所] (https://github.com/KiiPlatform/Monaca-Thermometer/blob/tutorial/www/script.js#L81)

オーナーの登録処理は、`KiiThing.registerOwnerWithVendorThingID()`メソッドを利用します。

[ガイドドキュメント](http://documentation.kii.com/ja/guides/thingifsdk/thingsdk/thing-client/managing-owner/#javascript_3)

オーナー登録処理が成功したら、Thingの操作をするために、`KiiThing.loadWithVendorThingID()`を利用してThingのインスタンスを取得します。

[ガイドドキュメント](http://documentation.kii.com/ja/guides/thingifsdk/thingsdk/thing-client/retrieving-things/#javascript)

Note: オーナー登録を行う前に`loadWithVendorThingID()`を呼び出すとThingにアクセスする権限がないのでエラーになります。

Advanced topic: オーナー登録時にすでにオーナーが登録済みだった場合、REST APIはエラーとして処理します。このエラーは無視してしまって問題ありません。

[実装例](https://github.com/KiiPlatform/Monaca-Thermometer/blob/master/www/script.js#L102)