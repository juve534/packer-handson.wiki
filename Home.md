Packerのハンズオン資料

## 概要
Packerについて、ハンズオンを通して理解を深めていきます。

## 事前準備

当ハンズオンには事前準備が必要です。

事前にAWS環境とPackerを実行できる環境を用意しておいてください。  
Packerの環境は自身のマシンでも、EC2を立てても問題ありません。  

参考までにMacならhomebrewでインストールが可能です。

```
brew install packer
```

## Pakcerとは
最初にPackerについて説明します。

>HashiCorp Packer automates the creation of any type of machine image. It embraces modern configuration management by encouraging you to use automated scripts to install and configure the software within your Packer-made images. Packer brings machine images into the modern age, unlocking untapped potential and opening new opportunities.

Packerとは、HashiCorp社が作ったマシンイメージを作成するツールです。  
AWS, GCP, Azureといった主要なクラウドサービスのマシンイメージの生成や、vmwareのイメージも作成できます。  
※vmwareのイメージを生成できるので、オンプレミスでも使えるらしい

サーバを1台用意するだけなら、SSHしてコマンド実行でも良いかもですが、複数台となると時間もかかるし、ミスの可能性も増えます。  
Packerでマシンイメージを作ることで、そういったミスを減らすことができます。  

またある程度、準備した状態のマシンイメージを使うことで効率化を図ることにも使われます。  
これをゴールデンイメージと呼びます。  
>https://dev.classmethod.jp/articles/report-session-about-ec2-image-builder-building-virtual-machine-images-made-easy/#toc-7