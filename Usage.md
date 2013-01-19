This script says how to use xSwipe.pl.

Before running the script, you must first do some preparations.

**1.Install X11::GUITest**
To install libx11-guitest-perl from synaptic package manager
Or run the script on the terminal run as <pre><code>sudo apt-get install libx11-guitest-perl</code></pre>

**2.Enable SHMConfig**
Open /etc/X11/xorg.conf.d/50-synaptics.conf with your favorite text editor and edit it to enable SHMConfig
<pre><code>
------------------------------------------------------------------------
Section "InputDevice"
#....
Option "SHMConfig" "on"
------------------------------------------------------------------------
</code></pre>
That's it for preparation.

**3.Run xSwipe**
Next, you type <pre><code>perl xSwipe.pl</code></pre> on terminal and run.
However, you should set "eventKey.cfg" into the same directory.

You can use "swipe" with 3 or 4 fingers, and "swipe" can call an evcent.

* back/forward on browser
* move Workspaces
* move a window
* open Launcher
* open a Terminal
* close a window

You can change the settings for swipe with eventKey.cfg

Please let me know if you have any questions about this program.

---
Japanese

xSwipe.plの使い方を示しています.

このスクリプトを使うことで、タッチパッドを備えたLinuxマシンは
macbookのようにスワイプを使えるようになります。

まず、スクリプトを動かす前に、いくつか準備があります。

**１．X11::GUITestのインストール**
　libx11-guitest-perlをsynapticパッケージマネージャからインストール
　もしくはTerminal上で実行　sudo apt-get install libx11-guitest-perl

**２．SHMConfigの有効化**
/etc/X11/xorg.conf.d/50-synaptics.conf をお好みのテキストエディタで編集し、
SHMConfigを有効にする

<pre><code>
------------------------------------------------------------------------
Section "InputDevice"
#....
Option "SHMConfig" "on"
------------------------------------------------------------------------
</code></pre>
これで準備は終わりです。

**xSwipeの実行**
次に端末上で"perl xSwipe.pl"と入力して実行します。
同じディレクトリ内にeventKey.cfgがなければ動作しません。

3本指、4本指でスワイプすることで、様々なイベントが実行できます。

現在デフォルトの設定はgnome-shell用になっています。

3本指スワイプ
・左右＝ブラウザの戻る/進む
・上下＝ワークスペースの移動
4本指スワイプ
・上下左右＝Super（WinKey）

適宜eventKey.cfgを修正して使ってください

何か質問があればご連絡ください。