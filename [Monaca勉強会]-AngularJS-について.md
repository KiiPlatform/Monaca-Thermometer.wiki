勉強会用のアプリケーションは<a target="_blank" href="https://angularjs.org/">AngularJS</a>
と<a target="_blank" href="http://ja.onsen.io/">Onsen UI</a>を利用して作成しました。

初めての方には難しく聞こえるかもしれませんが、
どちらもとても素晴らしいライブラリで、実際にはこれらを使うことで実装はとても簡単になっています。

勉強会ではユーザーインターフェースのhtmlファイルはすでに実装された状態で
ロジックの部分だけを実装しますので、必要となる部分だけに焦点を当てて説明します。

## AngularJSのModule
index.htmlとscript.jsの最初の行を見てみましょう。
AngularJSのModuleを見つけることができます。

www/index.html

```html
<!DOCTYPE HTML>
<html ng-app="myApp">
<head>
...
```

www/script.js

```javascript
var app = angular.module('myApp', ['onsen']);
...
```

Moduleとは何でしょうか？
<a target="_blank" href="https://docs.angularjs.org/guide/concepts">AngularJSの公式のサイト</a>では

> a container for the different parts of an app including controllers, services, filters, directives which configures the Injector

と説明されています。なんだか難しいですが
簡単に言うと複数の部品を格納する入れ物だということです。
(Injectorについてはここでは説明を省略します。)

angular.module()という関数が実際にどのようなことを行っているのか、appがどんなオブジェクトなのかは今はあまり気にする必要がありません。
'myApp'という名前を介して、HTML(View)とJavascriptの紐付けが行われていることがわかれば十分です。
第二引数に['onsen'] を指定することで、Onsen UIが提供するライブラリを後述するControllerの中で利用することができます。
(これがInjectorです。)

## AngularJSのController
つぎにControllerがindex.htmlとscript.jsのどこに記述されているか探してみましょう。

www/index.html

```html
...
<body ng-controller="AppCtrl">
    <ons-navigator var="myNavigator" page="login.html">
    </ons-navigator>
</body>
```

www/script.js

```javascript
app.controller("AppCtrl", ["$scope", function($scope){
...
```

ここでも、'AppCtrl'という名前を介して、ViewとJavascriptの紐付けが行われていますね。
Controllerとは何でしょうか？
<a target="_blank" href="https://docs.angularjs.org/guide/concepts">AngularJSの公式のサイト</a>では

> the business logic behind views

と説明されています。
View(HTML)から発生したイベントを処理したり、Viewに表示するデータを更新したりする場所と理解しておけば十分です。
このControllerを全部自分で書くのは勉強会では時間がたりませんので、今回はイベント発生時にコールされる関数のスケルトン(空の関数の定義)を用意しています。

## AngularJSのScope
Controllerの説明のところで、

```javascript
["$scope", function($scope){..
```

というのが出てきました。これは何でしょうか。
<a target="_blank" href="https://docs.angularjs.org/guide/concepts">AngularJSの公式のサイト</a>では

> context where the model is stored so that controllers, directives and expressions can access it

と説明されています。
controllersについては説明しました。model, directives, expressionsとは何でしょうか。
実際の例を見てみましょう。

www/login.html

```html
...
        <div>ユーザー名</div>
        <input class="text-input" ng-model="loginName" type="text"/>
        <div>パスワード</div>
        <input class="text-input" ng-model="password" type="password"/>
        <section style="padding: 8px">
            <ons-button ng-click="login(loginName, password)">ログイン</ons-button>
            <ons-button ng-click="signup(loginName, password)">新規登録</ons-button>
        </section>
...
```

`ng-model="loginName"` はmodelを定義しています。これによって紐付けられたJavascriptの中から

```javascript
var loginName = $scope.loginName;
```
といった形でアクセスできます。

`ng-click="login(loginName, password)"` はdirectiveです。
この例ではボタンがクリックされた際に紐付けられたJavascriptの関数を実行します。

```javascript
$scope.login = function(loginName, password) {
    // ng-modelにより、loginName, passwordにはフォームで入力された値が設定されています。
}
```

expressionについては別のHTMLを見てみましょう。

thing-info.html

```html
...
        <div>デバイス名: {{thing.getVendorThingID()}}</div>
        <div>デバイスID: {{thing.getThingID()}}</div>
...
```

{{}}で囲むことでHTMLから$scopeで定義されたオブジェクトを参照することができます。
