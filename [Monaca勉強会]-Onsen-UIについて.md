勉強会用のアプリケーションは<a target="_blank" href="https://angularjs.org/">AngularJS</a>と
<a target="_blank" href="http://ja.onsen.io/">Onsen UI</a>を利用して作成しました。

初めての方には難しく聞こえるかもしれませんが、
どちらもとても素晴らしいライブラリで、実際にはこれらを使うことで実装はとても簡単になっています。

勉強会ではユーザーインターフェースのhtmlファイルはすでに実装された状態で
ロジックの部分だけを実装しますので、必要となる部分だけに焦点を当てて説明します。

## なぜ利用するのか?
Onsen UIを利用することで、Mobileアプリケーションに最適なUIを簡単に作成することができます。

## アラートダイアログ

アプリケーションは処理が失敗した際にアラートダイアログを表示します。

<a target="_blank" href="http://ja.onsen.io/guide/overview.html#UsingAlert">ons.notification.alert()</a> を使ってエラーを表示しましょう。


## 画面遷移

画面遷移には
<a target="_blank" href="http://ja.onsen.io/guide/overview.html#PageNavigation">ons-navigator</a> を使用します。
<a target="_blank" href="https://github.com/KiiPlatform/Monaca-Thermometer/blob/tutorial/www/script.js#L66">こちらの例</a>
のようにmyNavigator.pushPage()をコールするだけで画面遷移ができます。

とても簡単ですね!

なお、myNavigatorという変数名は、index.htmlにons-navigatorのvar属性として定義されています。
```html
<body ng-controller="AppCtrl">
    <ons-navigator var="myNavigator" page="login.html">
    </ons-navigator>
</body>
```

また、前の画面に戻る機能は、ons-toolbarにons-back-buttonを配置して実現しています。
(htmlに組み込み済みのため、勉強会では実装は不要です。)

これもとても簡単ですね!

www/temperatures.html
```html
    <ons-toolbar>
        <div class="left"><ons-back-button>戻る</ons-back-button></div>
        <div class="center">温度データ</div>
    </ons-toolbar>
```
