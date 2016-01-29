今回の勉強会ではEdison側で温度センサーから受信した値をアップロードするアプリケーションがセットアップ済みの状態となっています。
([こちら](http://www.kaoriya.net/blog/2015/08/02/) のアプリケーションがセットアップされています。)

作成したKiiのアプリケーションと接続するためにKii Cloudのアプリケーション設定を変更しましょう。
ターミナルソフトウェアを利用して、Edisonに接続します。

### Edisonの接続先アドレスの確認方法:

ブラウザーで、http://{edisonのデバイス名}.local に移動してください。IPアドレスが表示されます。
{edisonのデバイス名}は、kii-edison-1 のように設定してあります。配布されたEdisonに貼ってある付箋に実際のデバイス名が記載されています。

### SSH接続
```shell
ssh root@{IPアドレス}
```

パスワードは配布されたEdisonに付箋に記載されています。

### 接続先アプリケーションの変更

```shell
cd thermal-monitor
vi app.json
```

```json
{
    "ID" : "Kii CloudのアプリケーションのID",
    "KEY" : "Kii CloudのアプリケーションのKey",
    "SITE" : "JP"
}
```
