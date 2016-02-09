今回の勉強会ではEdison側で温度センサーから受信した値をアップロードするアプリケーションがセットアップ済みの状態となっています。
<a target="_blank" href="http://www.kaoriya.net/blog/2015/08/02/">こちら</a>のアプリケーションがセットアップされています。

作成したKiiのアプリケーションと接続するためにKii Cloudのアプリケーション設定を変更しましょう。
ターミナルソフトウェアを利用して、Edisonに接続します。

### Edisonの接続先アドレスの確認方法:

ブラウザーで、http://{edisonのデバイス名}.local に移動してください。IPアドレスが表示されます。
{edisonのデバイス名}は、kii-edison-1 のように設定してあります。配布されたEdisonに貼ってある付箋に実際のデバイス名が記載されています。

ブラウザーからIPアドレスを確認するためには、Edisonと同じWiFiネットワークに接続する必要があります。

モバイルルーターなどを使用されている場合は会場のWiFiに切り替えてください。

### SSH接続
```shell
ssh root@{IPアドレス}
```

パスワードは配布されたEdisonに付箋に記載されています。

### 接続先アプリケーションの変更


```shell
cd thermal-monitor
rm data.json
```
data.jsonを削除します。
(別の接続先アプリで接続したことがある場合の情報が残っているため)

### app.jsonの編集

<a target="_blank" href="http://documentation.kii.com/ja/guides/devportal/application_console/#アプリの設定">IDとKEYの確認方法</a>


#### viを利用したことがある方

viで接続先の情報を編集します。

```shell
vi app.json
```

```json
{
    "ID" : "Kii CloudのアプリケーションのID",
    "KEY" : "Kii CloudのアプリケーションのKey",
    "SITE" : "JP"
}
```

#### viを利用したことがない場合

scpを利用してPC上のエディタで編集することも可能です。
(どちらも難しい場合は講師またはアシスタントを呼んでください。)

##### [Mac/ Linuxの場合]
カレントディレクトリにapp.jsonをダンロード
```shell
scp root@{edisonのIPアドレス}:/home/root/thermal-monitor/app.json .
```

PC上のエディタでapp.jsonを編集

Edisonに転送
```shell
scp app.json root@{edisonのIPアドレス}:/home/root/thermal-monitor/
```

##### [Windowsの場合]
TeraTermを使います。

<a target="_blank" href="https://drive.google.com/file/d/0B3hEvo_AAcJobWJqa2hPRk9YWlk/view?usp=sharing">こちら</a>
を参照ください。

### Thing設定の確認

```shell
cat thing.json
{
  "VENDOR_ID": "kii-edison-4",
  "PASSWORD": "設定されたパスワード",
  "TYPE": "thermometer"
}
```
VENDOR_IDはKii Cloud上でこのEdisonをThingとして認識するために利用する文字列、
PASSWORDはKii Cloud上のThingにアクセスするためのパスワードです。
付箋に記載されたEdisonのsshログインと同じ設定になっています。
今回は変更しないで進めます。

### デーモンの再起動

設定変更を反映させるためにデーモンを再起動させます。

```shell
systemctl restart thermal-monitor
```

デーモンの状態を確認

```shell
systemctl status thermal-monitor
● thermal-monitor.service - Thermal monitoring/logging service
   Loaded: loaded (/lib/systemd/system/thermal-monitor.service; enabled)
   Active: active (running) since Fri 2016-01-29 03:28:51 UTC; 10s ago
 Main PID: 389 (node)
   CGroup: /system.slice/thermal-monitor.service
           └─389 node main.js
```

active (running) 状態でエラーがないことを確認しましょう。

### Kii Cloudのコンソールで温度データを確認

ここまでの作業が完了すると、Edisonから温度データのアップロードが開始されます。

developer.kii.com のデータブラウザでアップロードされたデータを確認します。

<a target="_blank" href="https://drive.google.com/file/d/0B3hEvo_AAcJoVnZwU1pNZUlVTEk/view?usp=sharing">確認方法</a>
