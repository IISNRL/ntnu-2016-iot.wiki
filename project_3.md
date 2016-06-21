# 計畫名稱：電子圍籬

Code: https://github.com/IISNRL/ntnu-2016-iot/tree/master/term-projects/project3

世風日下，人心惶惶，前陣子才發生的國小女童割喉案，深怕往後類似模仿犯，兒童安全，備受堪憂。
如今，國小校園，我們沒辦法有效管理各種人員進出，假若有心人士翻牆犯案，沒有即時的通報系統，無法掌握可疑份子行蹤

此設計理念乃藉由感測器監控國小圍牆即時狀況，以防陌生人隨意翻牆進入校園。若發現時，立即通報校園安全系統，加強人員取締巡邏，
國小學涯，幸福美滿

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

- 使用 PIR 感測是否有人經過，如果是則開啟 Infrared Emitter

- 使用Digital Light Sensor來感測光的強度，並根據前後光感值的差是否跨過閾值來啟動 Infrared Receiver

- 如果同時開啟，Receiver 端會接收到訊號，並發送Email通知

## 軟體設計描述

- 在linkit 7688端，前後光感設三秒 delay，測得其變化

- 於linkit內安裝ffmpeg，並使用其可提供JavaScript執行的功能，完成視訊串流

## 網路應用描述

- 功能一 即時串流 webcam 至 Media Cloud Sandbox

- 功能二 使用 Temboo 與 Ethernet 發送 Email

## 實驗/Demo

youtube 影片？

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

