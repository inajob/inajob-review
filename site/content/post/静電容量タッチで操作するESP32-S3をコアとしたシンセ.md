---
title: 静電容量タッチで操作するESP32-S3をコアとしたシンセ
date: 2026-12-22T21:35:32.884928
description: 静電容量タッチで操作するESP32-S3をコアとしたシンセ
image: /img/静電容量タッチで操作するESP32-S3をコアとしたシンセ.jpg
tags:
  - ESP32-S3
  - MPR121
  - 静電容量タッチ
  - 楽器
---
[Budget Synth Build Simplifies Sound Theory](https://hackaday.com/2026/12/02/budget-synth-build-simplifies-sound-theory/)から発見。画像もここから転載。

減算方式シンセサイザーというのは、倍音を多く含む波形からフィルターで不要な周波数帯域を削り出し、エンベロープで音量の時間変化をつけて音を作る合成手法のことです、オシレーターの素の波形そのままよりも楽器らしい抑揚や表情が出しやすくなります。

この記事では、ESP32-S3-DevKitC-1やPCM5102A DAC、MPR121静電容量タッチセンサーといった手頃な部品を組み合わせたオープンソースのDIYシンセサイザー「TYPE-2 V1.6」が紹介されています。最大7音の同時発音やUSB MIDI対応に加え、フィルターやエンベロープ、アナログ回路の揺らぎを再現する処理を備え、静電容量タッチパッドでルート音と和音ボイシングを組み合わせて演奏できる構成になっており、詳しい回路やファームウェアは元記事やGitHubで確認できます。

デジタル処理でありながらアナログ的な揺らぎを再現しつつ、静電容量タッチによって和音操作のしやすさを両立している点が面白いと感じました。

<iframe width="100%" height="315" src="https://www.youtube.com/embed/demoCZNXgas" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>



