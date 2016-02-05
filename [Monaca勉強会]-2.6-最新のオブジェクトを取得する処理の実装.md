<a target="_blank" href="https://github.com/KiiPlatform/Monaca-Thermometer/wiki/%5BMonaca%E5%8B%89%E5%BC%B7%E4%BC%9A%5D-2.5-%E6%B8%A9%E5%BA%A6%E3%82%92%E4%BF%9D%E5%AD%98%E3%81%97%E3%81%A6%E3%81%84%E3%82%8B%E3%82%AA%E3%83%96%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%AE%E4%B8%80%E8%A6%A7%E3%82%92%E5%8F%96%E5%BE%97%E3%81%99%E3%82%8B%E5%87%A6%E7%90%86%E3%81%AE%E5%AE%9F%E8%A3%85">2.5</a> 
で作成したリストのアイテムをクリックすると、ng-clickとして設定された $scope.loadTemperatures()関数がコールされます。
引数のitemには、選択された日時と同じIDを持つKiiObjectが設定されています。

<a target="_blank" href="https://github.com/KiiPlatform/Monaca-Thermometer/blob/tutorial/www/script.js#L122">修正する箇所</a>

loadTemperatures()関数の中ではオブジェクトの更新処理を実装します。
更新処理を実装するのは、選択したオブジェクトがリストの作成時から更新されている場合があるためです。

オブジェクトの更新処理は、`KiiObject.refresh()`メソッドを利用して実装します。

<a target="_blank" href="http://documentation.kii.com/ja/guides/javascript/managing-data/object-storages/retrieving/">ガイドドキュメント</a>

ガイドではKiiObjectのインスタンスをIDから生成していますが、このプログラムではクエリですでにKiiObjectのインスタンスが生成されていますので、引数で渡されたKiiObjectから直接`refersh()`メソッドをコールしましょう。

更新が成功したら、いよいよグラフ表示画面のhourly-temperatures.htmlに遷移します。
hourly-temperatures.htmlでは更新したオブジェクトを参照して一時間分の温度のグラフ表示を行いますので、
`$scope.hourlyTemperaturesObject`にオブジェクトのインスタンスを設定しておきます。
