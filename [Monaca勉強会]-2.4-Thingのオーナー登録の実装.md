<a target="_blank" href="https://github.com/KiiPlatform/Monaca-Thermometer/wiki/%5BMonaca%E5%8B%89%E5%BC%B7%E4%BC%9A%5D-2.2-%E3%82%B5%E3%82%A4%E3%83%B3%E3%82%A2%E3%83%83%E3%83%97%E5%87%A6%E7%90%86%E3%81%AE%E5%AE%9F%E8%A3%85">2.2</a>
, <a target="_blank" href="https://github.com/KiiPlatform/Monaca-Thermometer/wiki/%5BMonaca%E5%8B%89%E5%BC%B7%E4%BC%9A%5D-2.3-%E3%83%AD%E3%82%B0%E3%82%A4%E3%83%B3%E5%87%A6%E7%90%86%E3%81%AE%E5%AE%9F%E8%A3%85">2.3</a>
でログインまたはサインアップをすませ、thing-register.htmlに遷移しています。

![](https://www.evernote.com/shard/s82/sh/0f7f71e3-b6d7-420b-b690-2abc778e876c/2232fd3d265164d240cfec0414dd85ff/res/730095e3-2e1a-49a1-9524-823fd20068fd/skitch.png?resizeSmall&width=832)

<a target="_blank" href="https://github.com/KiiPlatform/Monaca-Thermometer/blob/tutorial/www/script.js#L81">修正する箇所</a>

オーナーの登録処理は、`KiiThing.registerOwnerWithVendorThingID()`メソッドを利用します。

<a target="_blank" href="http://documentation.kii.com/ja/guides/thingifsdk/thingsdk/thing-client/managing-owner/#javascript_3">ガイドドキュメント</a>

オーナー登録処理が成功したら、Thingの操作をするために、`KiiThing.loadWithVendorThingID()`を利用してThingのインスタンスを取得します。

<a target="_blank" href="http://documentation.kii.com/ja/guides/thingifsdk/thingsdk/thing-client/retrieving-things/#javascript">ガイドドキュメント</a>

- Note: オーナー登録を行う前に`loadWithVendorThingID()`を呼び出すとThingにアクセスする権限がないのでエラーになります。

- Advanced topic: オーナー登録時にすでにオーナーが登録済みだった場合、REST APIはエラーとして処理します。このエラーは成功した場合と同じように扱います。

    <a target="_blank" href="https://github.com/KiiPlatform/Monaca-Thermometer/blob/master-callback/www/script.js#L115">Callbackを利用した実装例</a>

    <a target="_blank" href="https://github.com/KiiPlatform/Monaca-Thermometer/blob/master/www/script.js#L102">Promiseを利用した実装例(参考)</a>

Thingのインスタンスを取得し、$scope.thingに設定したら、
thing-info.htmlに遷移します。
