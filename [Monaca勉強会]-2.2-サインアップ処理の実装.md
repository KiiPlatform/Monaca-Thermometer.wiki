![](https://www.evernote.com/shard/s82/sh/7e23f0c6-b73c-4d69-98bd-528fe845b061/163c118595531d6b28620519766fb9e4/res/f2e737bb-4216-4628-92cf-1dd86d4b8bc6/skitch.png?resizeSmall&width=832)

<a target="_blank" href="https://github.com/KiiPlatform/Monaca-Thermometer/blob/tutorial/www/script.js#L72">修正する箇所</a>

サインアップ処理は`KiiUser.register()`メソッドを利用します。

<a target="_blank" href="http://documentation.kii.com/ja/guides/javascript/managing-users/sign-up/">ガイドドキュメント</a>

登録に成功したら、thing-register.htmlに遷移します。
失敗したら、アラートを表示しましょう。
アラート表示にもOnsen UIを使用します。

例:
```javascript
                ons.notification.alert({
                    message: 'signup failed. ' + error,
                    title: 'signup',
                    buttonLabel: 'OK',
                    animation: 'default'
                });                
```

実装が終わったら、実際に試してみましょう。

ユーザー名には、アルファベット、数字、'_', '-', '.' が利用できます。
有効な文字数は3-64文字です。

パスワードには、アルファベット、数字、記号が利用できます。
有効な文字数は4-64文字です。

(実際のアプリでは、入力された文字列が受付可能なフォーマットかどうか確認するのが望ましいですが、
今回の講座では省略しています。)

ユーザー登録が成功したら、ユーザーコンソールで確認してみましょう。
<a target="_blank" href="https://drive.google.com/file/d/0B3hEvo_AAcJoaTBVMGJmQnBiTU0/view?usp=sharing">ユーザーコンソールの見方</a>

#### 画面遷移について
画面遷移にはOnsen UIのページナビゲーションを使用しています。
詳細については<a target="_blank" href="https://github.com/KiiPlatform/Monaca-Thermometer/wiki/%5BMonaca%E5%8B%89%E5%BC%B7%E4%BC%9A%5D-Onsen-UI%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6">こちら</a> を参照ください。
