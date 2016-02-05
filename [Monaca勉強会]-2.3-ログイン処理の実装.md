<a target="_blank" href="https://github.com/KiiPlatform/Monaca-Thermometer/wiki/%5BMonaca%E5%8B%89%E5%BC%B7%E4%BC%9A%5D-2.2-%E3%82%B5%E3%82%A4%E3%83%B3%E3%82%A2%E3%83%83%E3%83%97%E5%87%A6%E7%90%86%E3%81%AE%E5%AE%9F%E8%A3%85">2.2</a>
でサインアップ処理を実装しました。thing-register.html で実行される処理を実装する前に
ログインの処理も実装しておきましょう。

<a target="_blank" href="https://github.com/KiiPlatform/Monaca-Thermometer/blob/tutorial/www/script.js#L63">修正する箇所</a>

ログイン処理は `KiiUser.authenticate`メソッドを利用します。

<a target="_blank" href="http://documentation.kii.com/ja/guides/javascript/managing-users/sign-in/">ガイドドキュメント</a>

ログインが成功したら、サインアップと同様にthing-register.htmlに遷移します。
