[修正する箇所] (https://github.com/KiiPlatform/Monaca-Thermometer/blob/tutorial/www/script.js#L89)

Edisonで動作するプログラムはThingスコープの'temperatures'という名前のバケットに温度データを保存しています。
温度データは1分ごとに更新され、1時間ごとに新しいオブジェクトが作成されます。

// TODO: 図を挿入する。

ここでは'temperatures'バケットから新しい順に最大24時間分の温度データが保存されたオブジェクトをリストする処理を実装します。

バケットのオブジェクトをリストするには、`KiiBucket.executeQuery()`メソッドを利用します。

[実装例](https://github.com/KiiPlatform/Monaca-Thermometer/blob/master/www/script.js#L129)

実装のコツ:
- Objectの最終更新時刻でクエリの結果をソートする際は'_modified'プロパティを利用します。
- クエリが返す最大のアイテム数を設定するには、`KiiQuery.setLimit()`メソッドを利用します。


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

![](https://www.evernote.com/shard/s82/sh/be94c14d-3da4-455f-b736-8d58164038c3/25af5559cff19f5269f37a78c9103695/res/cecff4db-cb87-49ed-84b2-400bf92fe79c/56aefb457e21930c5c7a1762.jpg?resizeSmall&width=832)