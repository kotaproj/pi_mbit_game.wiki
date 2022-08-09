Welcome to the pi_mbit_game wiki!

# ラズパイとマイクロビットでゲームを作る

## 概要

- ラズパイとマイクロビットを使ってゲームを作る
- 作るゲームは、障害避けゲーム
  - Chromeの恐竜ゲームのようなもの
  - ↓のような感じ
  - ![system drawio](https://user-images.githubusercontent.com/59393206/183636338-e53a4fbf-2093-4b02-98dc-282892bf683a.png)

## 技術要素

- マイクロビット
  - ble通信 - 送信側
  - 加速度センサー情報の送信
- ラズパイ
  - ble通信 - 受信側
  - 加速度センサーデータの判定
  - ゲームフレームワーク(pyxel)

## やること

- microbitとラズパイを接続する
  - スイッチ
  - 温度計
  - 加速度センサー
- ゲーム作り1
  - pyxelの説明
  - ゲーム作り
- ゲーム作り2
  - microbitと連動

## メモ

- microbitとラズパイの接続はok
- 64bit os - rasppiでpyxel動作ok
  - ![2022-08-09-20-31-36](https://user-images.githubusercontent.com/59393206/183637250-91c37a3b-2e4f-4147-8ac0-a05ded335457.png)
  - ※pyxelはビルドが必要なため、各自のインストールではなく、
　マイクロSDカードを提供する形で進めることが望ましい
  64bitでできることは確認済み