---
title: ESP32-S3で動くレトロ風デスクトップOS
date: 2026-12-24T23:16:49.17947
description: ESP32-S3で動くレトロ風デスクトップOSを紹介します
image: /img/ESP32-S3で動くレトロ風デスクトップOS.jpg
tags:
  - ESP32-S3
---
[V OS Turns an ESP32-S3 Touch Board Into a Tiny Retro PC With Windows, Apps and a Mouse](https://circuitdigest.com/news/v-os-turns-an-esp32-s3-touch-board-into-a-tiny-retro-pc-with-windows-apps-and-a-mouse)から発見。画像もここから転載。

ESP32-S3というのは、Espressifが作るWi-FiとBluetooth内蔵のマイコンで、240MHzのデュアルコアとPSRAM、液晶を直結できる端子を持ち、小型のタッチ液晶ボードによく使われます。ふつうは1つの画面に1つの機能を出す使い方がほとんどで、ウィンドウを重ねるデスクトップ環境を載せるのはあまり例がありません。

この記事では、Volos ProjectsがESP32-S3のタッチ液晶ボード向けに公開しているデスクトップ環境「V OS」を紹介しています。Bluetoothマウスをつなぐと、重ねて表示できるウィンドウ、時計と電池残量を表示するタスクバー、右クリックメニューを備えた昔のPCのような画面になり、計算機、数式が使える表計算、MP3プレーヤー、Wi-Fi経由のインターネットラジオ、ペイント、シンセなどが動きます。独自のプログラミング言語VScriptのエディタとブラウザ上のシミュレータもあり、ChromeかEdgeからUSB経由で書き込むだけでインストールでき、対応ボードはWaveshareの4種類です。

ウィンドウを重ねて音楽を裏で流すようなことが、ブラウザから書き込むだけでマイコンの画面で動くのは面白く、手元のタッチ液晶ボードの使い道として試してみたくなります。



<iframe width="100%" height="315" src="https://www.youtube.com/embed/w2930lM8KJU" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

