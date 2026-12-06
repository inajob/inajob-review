---
title: CDC-NCMの仕組みでマイコンボードをWiFiアダプタにする
date: 2026-12-06T22:03:36.857081
description: CDC-NCMの仕組みでマイコンボードをWiFiアダプタにする
image: /img/CDC-NCMの仕組みでマイコンボードをWiFiアダプタにする.jpg
tags:
  - CDC-NCM
  - USB
  - ESP32-S3
  - Raspberry Pi Pico 2
---
[Quick WIFI Adapter Through USB](https://hackaday.com/2026/11/22/quick-wifi-adapter-through-usb/)から発見。画像もここから転載。

CDC-NCMというのはUSBネットワークデバイスクラスのひとつで、イーサネットフレームをそのままUSB経由でやり取りできる規格であり、LinuxやmacOS、Windows 11では標準ドライバだけで認識させられる仕組みのことです。

この記事では、ESP32-S3やRaspberry Pi Pico 2 Wなどの対応マイコンを即席のUSB Wi-Fiドングルとして使えるArduino向けヘッダオンリーライブラリ「TinyWifiDongle」が紹介されており、スケッチ数行の記述でマイコン自身がIPアドレスを持たずにUSBとWi-Fiの間でイーサネットフレームを透過ブリッジし、PC側がルーターのDHCPから直接アドレスを取得できるようにしています。

ブラウザからのWi-Fi設定やロギング機能も備え、通信速度はフルスピードUSBの制約もあって数百KB/s程度ながら、ドライバ更新や軽量なIoT機器の通信確認といった用途に向いており、具体的なコード例や対応ボードの設定、既知の注意点などは記事やリポジトリのドキュメントで確認できます。

手元にある余ったマイコンボードが、数行のコードを書くだけですぐに実用的なネットワーク機器に化けるという手軽さが面白いと感じました。



