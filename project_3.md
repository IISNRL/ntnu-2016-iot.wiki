# 計畫名稱：電子圍籬

Code: https://github.com/IISNRL/ntnu-2016-iot/tree/master/term-projects/project3

世風日下，人心惶惶，前陣子才發生的國小女童割喉案，深怕往後類似模仿犯，兒童安全，備受堪憂。
如今，國小校園，我們沒辦法有效管理各種人員進出，假若有心人士翻牆犯案，沒有即時的通報系統，無法掌握可疑份子行蹤!

此設計理念乃藉由感測器監控國小圍牆即時狀況，以防陌生人隨意翻牆進入校園，夜間加強裝置，能避免夜間遭有意人士藏匿校內，學童上學生命有害。即時通報系統，立即通報校園安全，加強人員取締巡邏，國小學涯，幸福美滿。

## 硬體需求

- Arduino Yun
- Linkit 7688 Duo
- Digital Light Sensor
- Infrared Emitter & Receiver
- PIR
- 空盒子(模擬圍牆)
- Android cellphone 
- usb otg cable
- logic webcam 

## 硬體開發
日間:

- 圍牆上安裝camera，每個牆柱上PIR紅外線人體感測、牆上內外設置兩組Infrared Emitter及Receiver。

- 在牆柱間設置PIR紅外線人體感測，當感測是否有人經過時，兩道防線在圍牆上的 Infrared Emitter及Receiver會被開啟

- 當有意人士跨越圍牆，第一道Infrared 被中斷，系統會將影像訊息發出系統警報到警衛手機，警衛可在手機上即時辨別當下的情況。

夜間:

- 圍牆上安裝camera、每個牆柱上PIR紅外線人體感測、牆上內外設置兩組Infrared Emitter及Receiver、**使用Digital Light Sensor來感測光的強度。**

- 在牆柱間設置PIR紅外線人體感測，當感測是否有人經過時，感測光會開啟達到嚇阻效用

- 設置在圍牆上的光感測器會開始接收光源，當有人作勢跨越圍牆，產生影子或者遮光，**_因夜間在校園躲藏方便，必須更早發現有意人士的行蹤，_**所以根據前後光感值的差，設置在圍牆上的兩道防線 Infrared Emitter及Receiver就會被開啟。

- 系統會將影像訊息發出系統警報到警衛手機，警衛可在手機上即時辨別當下的情況。

## 軟體設計描述

- 在linkit 7688端，前後光感設三秒 delay，測得其變化
- 於linkit內安裝ffmpeg，並使用其可提供JavaScript執行的功能，完成視訊串流

## 網路應用描述

- 功能一 即時串流 webcam 至 Media Cloud Sandbox
- 功能二 使用 Temboo 與 Ethernet 發送 Email

## 實驗/Demo

youtube：https://www.youtube.com/watch?v=tRtZFsQdQPw&feature=youtu.be

## 參考資料

1. 網站

(linkit 7688 duo Basic Guideline)
https://labs.mediatek.com/site/global/developer_tools/mediatek_linkit_smart_7688/whatis_7688/index.gsp

(紅外線接收基本指引 非linkit 與 非Grove Infrared Sensor)
http://yehnan.blogspot.tw/2013/05/arduino.html

(紅外線接收基本指引，Grove Infrared Sensor)
http://www.seeedstudio.com/wiki/Grove_-_Infrared_Emitter#IRSendRev_Library

(PIR的使用說明)
http://coopermaa2nd.blogspot.tw/2011/03/arduino-pir-motion-sensor-led.html

(Temboo)
https://temboo.com/library

(Media Cloud Sandbox)
https://mcs.mediatek.com/

![linkit 7688](http://imgur.com/uflV9aZ)
![webcam](http://imgur.com/W6EoRj6)
![demo](http://imgur.com/32qr7ks)
![Yun](http://imgur.com/wdU2t0h)
![IR omitter](http://imgur.com/SrkzwHX)
![Light Sensor](http://imgur.com/TOlP8sf)
![IR receiver](http://imgur.com/x2kSHOP)
![師大分部](https://drive.google.com/file/d/0B9r50R1Kq1EUdzI4Z3ZSMUhOWkk/view?usp=sharing)
