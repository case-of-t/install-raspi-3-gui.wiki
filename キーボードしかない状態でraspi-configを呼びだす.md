GUIインストールしたものの、マウスがない場合にメニューを操作してターミナルからraspi-configを起動する方法を示します。

## ターミナル（コマンド入力画面）を開く

<kbd>Win</kbd>キーを押した後、矢印キー（<kbd>↑</kbd><kbd>↓</kbd><kbd>→</kbd><kbd>←</kbd>）でメニューを移動し、
下の画像の様に、Terminalを選びEnterを押します。

![raspi-3-keylayout-no-mouse-001](https://github.com/case-of-t/install-raspi-3-gui/blob/master/docs/imgs/raspi-3-keylayout-no-mouse-001.png)

## ターミナルからraspi-configを開く

Terminal画面では、rootユーザーになるために
```
sudo su -
```
を入力して<kbd>Enter</kbd>。（最後のハイフンも忘れずに）

![raspi-3-keylayout-no-mouse-002](https://github.com/case-of-t/install-raspi-3-gui/blob/master/docs/imgs/raspi-3-keylayout-no-mouse-002.png)

rootユーザーになれたら、
```
raspi-config
```
を入力して<kbd>Enter</kbd>。
で、テキストベースの設定画面を表示することができます。

![raspi-3-keylayout-no-mouse-003](https://github.com/case-of-t/install-raspi-3-gui/blob/master/docs/imgs/raspi-3-keylayout-no-mouse-003.png)


![raspi-3-keylayout-no-mouse-003](https://github.com/case-of-t/install-raspi-3-gui/blob/master/docs/imgs/raspi-3-keylayout-no-mouse-004.png)

# raspi-configの操作

<kbd>ESC</kbd>キーで終了することができます。  
または矢印キーや<kbd>Tab</kbd>キー、<kbd>Shift</kbd>＋<kbd>Tab</kbd>キーでメニューから下の OK / Cancelなどに移動して Enterキー（スペースかも）で決定します。

設定方法に関しては他ページや他サイトを参考にしてください。

## 終了する

黒い画面で `exit`<kbd>Enter</kbd>でrootを抜けて、もう一度`exit`<kbd>Enter</kbd>でターミナルを終了します。  
黒い画面の時に 右上の×ボタン（ウィンドウを閉じる）で終了しても問題ありません。
