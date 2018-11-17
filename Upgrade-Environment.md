## 項目
1. [JavaのJDKをインストールする](#javaのjdkをインストールする)
2. [Eclipseの環境を整える](#eclipseの環境を整える)
3. [プロジェクト・ファセットの設定を行う](#プロジェクトファセットの設定を行う)
4. [Tomcatの環境を整える](#tomcatの環境を整える)

## 目的
環境をグレードアップした時にうまく動かない状況からいち早く脱出する

## 手順
### JavaのJDKをインストールする
最近開発環境も便利になったので、[Pleiades](http://mergedoc.osdn.jp)から環境構築すれば勝手に入ります。

<br><br><br><br><br>

### Eclipseの環境を整える
以下のサイトがすごい使えそうなので載せておきます。<br>
http://www.kurabeat.com/wordpress/java-アップデート後の-eclipse-設定変更-mac-os-x-10-10/

#### ※補足
リンク先はMac専用ですが、Windowsでも基本は同じ。<br>
ただし、以下の点のみ注意して設定すること。

- 1.2. JRE の型<br>
資産管理等で複数開発する場合、人によってMacだったりWindowsだったりするので<br>
「MacOS X VM」→「標準 VM」の方が良い

<br><br><br><br><br>

### プロジェクト・ファセットの設定を行う
上記だけではエラーが起きるので以下も実施。<br>
http://honeycomware.hatenablog.jp/entry/2016/11/24/232340

<br><br><br><br><br>

### Tomcatの環境を整える
自分はWebプロジェクトの環境構築をよく行っているので追記。Javaしか興味なければいらない。<br>
利用するTomcatを場合によっては再設定しないと意味不明な挙動を起こす場合があるのでメモ。<br>
詳細は[[こちら|Tomcat-Environment-Construction]]を参照。

<br><br><br><br><br>
