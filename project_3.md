# 計畫名稱：電子圍籬

Code: https://github.com/IISNRL/ntnu-2016-iot/tree/master/term-projects/project3

世風日下，人心惶惶，前陣子才發生的國小女童割喉案，深怕往後類似模仿犯，兒童安全，備受堪憂。
如今，國小校園，我們沒辦法有效管理各種人員進出，假若有心人士翻牆犯案，沒有即時的通報系統，無法掌握可疑份子行蹤

此設計理念乃藉由感測器監控國小圍牆即時狀況，以防陌生人隨意翻牆進入校園。若發現時，立即通報校園安全系統，加強人員取締巡邏，
國小學涯，幸福美滿

## 硬體需求

- Linkit 7688 Duo
- Digital Light Sensor
- Infrared Emitter & Receiver
- 4 pin male jumper to grove 4 pin Conversion Cable
- 冰棒杆(製作簡易校園用)

## 硬體開發

- 步驟一

- 步驟二

## 軟體設計描述

- Digital Light Sensor 感測一整天光線分佈數據，並統計晴天與陰天之光線曲線，使其並不是在低於某個值發出通知，而是比較該時段之光線平均來判斷是否有物體經過。 此舉使得夜晚圍籬能可以發揮作用。

- 步驟二

## 網路應用描述

- 功能一

- 功能二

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

2. 論文