![](https://www.evernote.com/shard/s82/sh/0f7f71e3-b6d7-420b-b690-2abc778e876c/2232fd3d265164d240cfec0414dd85ff/res/730095e3-2e1a-49a1-9524-823fd20068fd/skitch.png?resizeSmall&width=832)

[修正する箇所] (https://github.com/KiiPlatform/Monaca-Thermometer/blob/tutorial/www/script.js#L81)

オーナーの登録処理は、`KiiThing.registerOwnerWithVendorThingID()`メソッドを利用します。

[ガイドドキュメント](http://documentation.kii.com/ja/guides/thingifsdk/thingsdk/thing-client/managing-owner/#javascript_3)

オーナー登録処理が成功したら、Thingの操作をするために、`KiiThing.loadWithVendorThingID()`を利用してThingのインスタンスを取得します。

[ガイドドキュメント](http://documentation.kii.com/ja/guides/thingifsdk/thingsdk/thing-client/retrieving-things/#javascript)

- Note: オーナー登録を行う前に`loadWithVendorThingID()`を呼び出すとThingにアクセスする権限がないのでエラーになります。

- Advanced topic: オーナー登録時にすでにオーナーが登録済みだった場合、REST APIはエラーとして処理します。このエラーは成功した場合と同じように扱います。
[実装例](https://github.com/KiiPlatform/Monaca-Thermometer/blob/master/www/script.js#L102)

Thingのインスタンスを取得し、$scope.thingに設定したら、
thing-info.htmlに遷移します。
