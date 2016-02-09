<a target="_blank" href="https://github.com/KiiPlatform/Monaca-Thermometer/wiki/%5BMonaca%E5%8B%89%E5%BC%B7%E4%BC%9A%5D-2.4-Thing%E3%81%AE%E3%82%AA%E3%83%BC%E3%83%8A%E3%83%BC%E7%99%BB%E9%8C%B2%E3%81%AE%E5%AE%9F%E8%A3%85">2.4</a>
でオーナー登録を済ませ、Thingをロードしました。thing-info.htmlに遷移しています。

![](https://www.evernote.com/shard/s82/sh/cc25e658-f957-4a59-b9da-c6f772644deb/efd3c2df912f0404b4c28b186f3e9fbf/res/5c8505e9-e1d9-4fda-8b5e-07bc83a3b66a/skitch.png?resizeSmall&width=832)

thing-info.htmlでボタンをクリックした後に温度データの一覧を表示する処理を実装します。

<a target="_blank" href="https://github.com/KiiPlatform/Monaca-Thermometer/blob/tutorial/www/script.js#L95">修正する箇所</a>

Edisonで動作するプログラムはThingスコープの'temperatures'という名前のバケットに温度データを保存しています。
温度データは1分ごとに更新され、1時間ごとに新しいオブジェクトが作成されます。

![](https://www.evernote.com/shard/s82/sh/0d272256-d974-4c01-b23d-94391415079e/07cb7b8b6487f7a82ebe0641e6da5ddf/res/5f51e565-fde0-4079-8603-c89a0bd936ba/skitch.png?resizeSmall&width=832)

ここでは'temperatures'バケットから新しい順に最大24時間分の温度データが保存されたオブジェクトをリストする処理を実装します。

バケットのオブジェクトをリストするには、`KiiBucket.executeQuery()`メソッドを利用します。

<a target="_blank" href="https://github.com/KiiPlatform/Monaca-Thermometer/blob/master-callback/www/script.js#L138">Callbackを利用した実装例</a>

<a target="_blank" href="https://github.com/KiiPlatform/Monaca-Thermometer/blob/master/www/script.js#L129">Promiseを利用した実装例(参考)</a>


実装のコツ:
- Objectの最終更新時刻でクエリの結果をソートする際は'_modified'プロパティを利用します。
- クエリが返す最大のアイテム数を設定するには、`KiiQuery.setLimit()`メソッドを利用します。

オブジェクトの配列が取得できたら、temperatures.htmlに遷移します。

### temperatures.html の実装について

```html
    <div ng-repeat="item in temperatureObjects track by $index">
        <ons-list-item ng-click="loadTemperatures(item)">{{localTime(item.getUUID())}}</ons-list-item>
    </div>
```

AngularJSのng-repeatを利用してリスト画面を作成しています。

$scope.temperatureObjects には取得したKiiObjectの配列を格納します。

ng-repeatを利用することでプログラミング言語のfor文のような書き方でリストなどを構成することができます。

`ons-list-item` に配列から取り出したKiiObjectのIDを設定しています。
KiiObjectのIDはEdison側のプログラムによってオブジェクトを最初にアップロードした時刻が設定されています。
$scope.localTime()関数(実装済み)を利用して、KiiObjectのIDをローカル時間・日本語に変換してリストの文字列として設定しています。
この処理が$scope.temperatureObjectsに設定した配列の要素一個ずつに繰り返して実行されます。

![](https://www.evernote.com/shard/s82/sh/3dc12fc2-8fdc-4246-92d1-0b8348d99430/107f4afb323e4bf6ff676cb58c45828a/res/89622415-b683-4d77-9ca8-0fe263093443/skitch.png?resizeSmall&width=832)
