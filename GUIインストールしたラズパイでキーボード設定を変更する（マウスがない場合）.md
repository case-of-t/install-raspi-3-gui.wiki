マウスがない場合に、ターミナルからキーボード設定を変更する方法を示します。  
テキストベースの設定画面、raspi-configを使用します。

## ターミナルからraspi-configを開く

<kbd>Windows</kbd>キーと矢印キーから`Preferences` → `Terminal` を開きます。

詳しくはこのwikiの
[https://github.com/case-of-t/install-raspi-3-gui/wiki/%E3%82%AD%E3%83%BC%E3%83%9C%E3%83%BC%E3%83%89%E3%81%97%E3%81%8B%E3%81%AA%E3%81%84%E7%8A%B6%E6%85%8B%E3%81%A7raspi-config%E3%82%92%E5%91%BC%E3%81%B3%E3%81%A0%E3%81%99](キーボードしかない状態でraspi configを呼びだす) を参照してください。

## キーボードの設定を変更する

以下の画像に従って設定を進めていきます。
操作方法は、カーソルキーと<kbd>Enter</kbd>キーで選択と決定を行います。

`Localisation Options`を選択  
![raspi-3-keylayout-no-mouse-004](https://github.com/case-of-t/install-raspi-3-gui/blob/master/docs/imgs/raspi-3-keylayout-no-mouse-004.png)

`Change Keyboard Layout`を選択  
![raspi-3-keylayout-no-mouse-005](https://github.com/case-of-t/install-raspi-3-gui/blob/master/docs/imgs/raspi-3-keylayout-no-mouse-005.png)

`Generic 105-key (Intl) PC`を選択  
![raspi-3-keylayout-no-mouse-006](https://github.com/case-of-t/install-raspi-3-gui/blob/master/docs/imgs/raspi-3-keylayout-no-mouse-006.png)

`Other`を選択  
![raspi-3-keylayout-no-mouse-007](https://github.com/case-of-t/install-raspi-3-gui/blob/master/docs/imgs/raspi-3-keylayout-no-mouse-007.png)

`Japanese`を選択  
![raspi-3-keylayout-no-mouse-008](https://github.com/case-of-t/install-raspi-3-gui/blob/master/docs/imgs/raspi-3-keylayout-no-mouse-008.png)

ここも`Japanese`を選択  
![raspi-3-keylayout-no-mouse-009](https://github.com/case-of-t/install-raspi-3-gui/blob/master/docs/imgs/raspi-3-keylayout-no-mouse-009.png)

`The default for the keyboard layout`を選択  
![raspi-3-keylayout-no-mouse-010](https://github.com/case-of-t/install-raspi-3-gui/blob/master/docs/imgs/raspi-3-keylayout-no-mouse-010.png)

Compose key aka Multi_key は 説明見る限り`No compose key`でよいでしょう。  
![raspi-3-keylayout-no-mouse-011](https://github.com/case-of-t/install-raspi-3-gui/blob/master/docs/imgs/raspi-3-keylayout-no-mouse-011.png)

<kbd>Control</kbd>+<kbd>Alt</kbd>+<kbd>Backspace</kbd>を X Serverの中断キーにするかどうか  
使う予定ないので`<No>`を選択しました。  
ちなみにこれはCUIインストールの場合は出てきません。  
![raspi-3-keylayout-no-mouse-012](https://github.com/case-of-t/install-raspi-3-gui/blob/master/docs/imgs/raspi-3-keylayout-no-mouse-012.png)

最初の画面に戻りました。  
<kbd>Tab</kbd>キーで下の段に移動し、矢印キーで`<Finish>`を選択します。
![raspi-3-keylayout-no-mouse-013](https://github.com/case-of-t/install-raspi-3-gui/blob/master/docs/imgs/raspi-3-keylayout-no-mouse-013.png)

黒い画面に戻ったら、コロンが入力できることを確認します（レイアウトが変更されたことを確認します）。  
![raspi-3-keylayout-no-mouse-014](https://github.com/case-of-t/install-raspi-3-gui/blob/master/docs/imgs/raspi-3-keylayout-no-mouse-014.png)

問題なければ、`exit`<kbd>Enter</kbd>でrootを抜けて、もう一度`exit`<kbd>Enter</kbd>でターミナルを終了します。  
![raspi-3-keylayout-no-mouse-015](https://github.com/case-of-t/install-raspi-3-gui/blob/master/docs/imgs/raspi-3-keylayout-no-mouse-015.png)
