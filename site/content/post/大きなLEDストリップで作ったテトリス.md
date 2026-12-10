---
title: 大きなLEDストリップで作ったテトリス
date: 2026-12-10T21:50:31.156459
description: 大きなLEDストリップで作ったテトリス
image: /img/大きなLEDストリップで作ったテトリス.jpg
tags:
  - NeoPixel
  - 表示機
  - フルカラーマトリクスLED
---
[Giant Tetris Built From LED Strips](https://hackaday.com/2026/11/30/giant-tetris-built-from-led-strips/)から発見。画像もここから転載。

LEDマトリクスの光拡散というのは、LED直視の強い点光源をそのまま使うとブロックの境界がぼやけたり隣り合うマスへ光が漏れたりして、ドット絵の輪郭が曖昧になりやすいという現象です。

この記事では、木製ベースにアドレサブルLEDテープを配置し、ESP32で制御する大型テトリス表示機が紹介されています。各マスに3Dプリントの白い拡散キューブを被せつつ、キューブ同士のあいだに黒い仕切り層を入れて隣への光漏れを抑えており、上部の小型パネルでネクストやスコアを表示できるほか、アプリから別ゲームや時計・照明モードにも切り替えられる構成になっています。細かな設計や部品構成が気になる人は元記事を確認してみてください。

白い拡散キューブと黒い仕切り層を組み合わせて光の混ざりを抑える工夫の点が面白いと感じました。



<iframe width="100%" height="315" src="https://www.youtube.com/embed/p2wlPBvy3fA" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>



