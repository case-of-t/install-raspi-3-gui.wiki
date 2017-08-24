ラズパイのGUI画面から、地域設定を行います。  
日本語入力のインストールは含みません。

この設定で、メニューの日本語表示、時計の補正などが行われます。

マウスがある前提で進めますが、キーボードしかない場合は、最初のメニューを開くためには<kbd>Windows</kbd>キーと矢印キー、
ダイアログの操作は<kbd>Tab</kbd>キーなどで項目を移動して操作することもできます。

## 設定画面を開いて設定を行う

スタートメニューから`Preferences`と辿って`Raspberry Pi Configuration`を選択します。

![raspi-3-gui-setting](https://github.com/case-of-t/install-raspi-3-gui/blob/master/docs/imgs/raspi-3-gui-setting.png)

`Localisation`タブを選択します

![raspi-3-gui-setting-locale](https://github.com/case-of-t/install-raspi-3-gui/blob/master/docs/imgs/raspi-3-gui-setting-locale.png)

`Set Locale`から地域の設定を行います。  
Language に `ja`を選びます。残り二つは自動で選択されます。

![raspi-3-gui-setting-locale](https://github.com/case-of-t/install-raspi-3-gui/blob/master/docs/imgs/raspi-3-gui-setting-lang.png)


`Set Timezone`からタイムゾーンの設定をおこないます。  
AreaからJapanを選んでください。  
ちなみに、他の環境でタイムゾーンの設定を行う際、Japanがない場合もあります。そういう場合は東京の標準時刻はグリニッジ標準時から +9時間なので、GMT +9を選択します。

![raspi-3-gui-setting-timezone](https://github.com/case-of-t/install-raspi-3-gui/blob/master/docs/imgs/raspi-3-gui-setting-timezone.png)

`Set WiFi Country`からWiFi Country Codeの設定をおこないます。  
これは、国の規定にあった動作（たとえば利用する通信チャンネル）をさせるために必要です。
ルーターなどとの通信設定は<b style="color: red;">含まれません。</b>

![raspi-3-gui-setting-wifi-country-code](https://github.com/case-of-t/install-raspi-3-gui/blob/master/docs/imgs/raspi-3-gui-setting-wifi-country-code.png)

設定が終わって`Raspberry Pi Configuration`ダイアログでOKを押すと、以下のダイアログ（設定を反映するには再起動が必要）が表示されるので、`Yes`で再起動してください。

![raspi-3-gui-setting-finish](https://github.com/case-of-t/install-raspi-3-gui/blob/master/docs/imgs/raspi-3-gui-setting-finish.png)


再起動後はメニューやごみ箱が日本語になっていると思います。  
なお、すべてが日本語になるわけではありません。アプリケーションの言語はアプリケーションが対応していればアプリケーション側の日本語表示に切り替えることができます（たとえばScratchは`File`の左側にある地球儀マークから`日本語`を選べば日本語表示になります）