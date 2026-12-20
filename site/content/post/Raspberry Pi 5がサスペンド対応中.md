---
title: Raspberry Pi 5がサスペンド対応中
date: 2026-12-20T21:57:23.730975
description: Raspberry Pi 5がサスペンド対応中
image: /img/Raspberry Pi 5がサスペンド対応中.jpg
tags:
  - Raspberry Pi5
---
[Suspend to RAM comes to Raspberry Pi 5 - Raspberry Pi](https://www.raspberrypi.com/news/suspend-to-ram-comes-to-raspberry-pi-5/)から発見。画像もここから転載。

サスペンド・トゥ・RAM（S2RAM）は、メモリだけに通電して他の回路を止め、次に電源を入れたときに起動し直さず元の状態へ戻る省電力モードです。ノートPCの蓋を閉じたときになる状態がこれです。

この記事では、Raspberry Pi 5、Compute Module 5、Raspberry Pi 500/500+向けに、サスペンド・トゥ・RAMのプレビュー版が公開されたと紹介しています。64ビットのRaspberry Pi OS（Trixie）で、SDカードかeMMC、NVMeから起動する構成が対象です。サスペンド中の消費は230〜370mW、コンセントからの消費は450mW程度（600mW未満）に収まり、復帰は電源ボタンかRTC、HDMI CEC、HDMIのホットプラグで行えます。

常時通電が前提だったPi 5に「必要なときだけ起きる」という選択肢が増えたのが面白いところで、RTCで起こして撮影してまた眠るような使い方ができるようになったのは大きいと思います。





<iframe width="100%" height="315" src="https://www.youtube.com/embed/mnWZ-kwKFzc" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>


