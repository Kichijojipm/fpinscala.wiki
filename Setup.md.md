# Windows環境

## JDK(Java Development Kit)のインストール

Scalaはご存じの通り、JVM(Java Virtual Machine)上で実行される言語です。
そのため、Scalaを使うためにはJDK(Java Development Kit)をインストールする必要が有ります。

## Oracleのサイトからダウンロード

JDKのインストール方法はいろいろな所で解説されていますので、
ここでは詳細は割愛しますが、
自分の環境に合わせてOracleのサイトからインストーラをダウンロードしてインストールしてください。

[Java SE - Downloads](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

# Mac環境

## Homebrewによるインストール

macOSでは `brew cask` コマンドでインストールできます。以下の1行で最新版がインストールされます。

``brew cask install java``

# Linux環境

## OpenJDKのインストール

Linuxの場合は、パッケージマネージャーから簡単にインストールできるOpenJDKを使った方が良いでしょう。

[OpenJDK](http://openjdk.java.net/)

`yum` や、　`apt` といったパッケージマネージャーからインストールしてください。

# ツール

## Gitのインストール

[Gitのインストール](https://git-scm.com/book/ja/v1/%E4%BD%BF%E3%81%84%E5%A7%8B%E3%82%81%E3%82%8B-Git%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)

macOSでは `brew` コマンドでインストールします。

``brew install git``

## サンプルコードのダウンロード

任意のディレクトリに、サンプルコードのリポジトリをクローンします。

``git clone https://github.com/Kichijojipm/fpinscala.git``


