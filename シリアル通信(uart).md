## シリアル通信(uart) - 概要
アニメーションアプリが表示されている時に、uartからIchigoDotSが文字を受け取ると、外部制御モード(MATLED互換)に入ります。
uartを利用するとIchigoJamやパソコン、その他、外部からIchigoDotSを制御できます。

#### 通信速度
115200bps  
設定できる場合、1バイト送信ごとに数ミリ秒のwaitを入れれば、取りこぼし対策になります。
PCのターミナルソフトなどでデータをコピー&ペーストした時に正しく表示できないようでしたら、ターミナルソフトの設定を見なおして下さい。

#### 複数のIchigoDotSの連結
IchigoDotSのTXDを別のIchigoDotSのRXDに接続すると、連携して表示できます。  
左の列の表示データをTXDから出力します。

> 3芯でつなぐお手軽外部ディスプレイ IchigoJam+IchigoDot  
> <http://fukuno.jig.jp/945>

これにより、複数台のIchigoDotSを利用して、証券取引所のLED看板のように流れる文字や絵を表現できます。

#### 他のデバイスとの連結
IchigoDotsのコマンドでエラーが発生する場合、そのコマンドはIchigoDotS用のコマンドではないと判断し、そのままTXDから出力します。
行単位での解釈となります。  
Pancakeを意識しているのですが、未テストです。バイナリモードには対応できません。

# uartコマンド一覧
## MATLED SHOW [Pattern] - パターンの表示
#### 引数
Pattern : マトリクスを左から右へ、列ごとに16進数で表した文字列
#### 出力  
> MATLED SHOW [表示されていたPattern]

マトリクスに指定したパターンを表示します。  
#### 例) 全LED点灯  
> MATLED SHOW FFFFFFFFFFFFFFFF  

#### 例) BitMan  
> MATLED SHOW 0098E41F1FE49800  

16進数|10進数|00|98|E4|1F|1F|E4|98|00
----:|----:|----|----|----|----|----|----|----|----
01|1||||◯|◯|||  
02|2||||◯|◯|||
04|4|||◯|◯|◯|◯||
08|8||◯||◯|◯||◯|
10|16||◯||◯|◯||◯|
20|32|||◯|||◯||
40|64|||◯|||◯||
80|128||◯|◯|||◯|◯|

Patternが短い場合、指定された列数分、表示されているパターンを左にずらし、指定されたパターンを一番右の列に追加します。  
#### 例) 現在の表示を1列左にずらし、一番右の列は中央2行を点灯する  
> MATLED SHOW 18

## MATLED PUSH [Column Pattern] - 1列をスクロールで表示
#### 引数
Column Pattern : 一列分の表示データを10進数で記述する
#### 出力  
> MATLED PUSH [一番左に表示されていた列の表示データを10進数で表現した値]

## MATLED SET [n(0-99)] [pattern] [wait] - アニメーションのセット
#### 引数
n : 表示順序。1から順番に  
pattern : 1画面分の表示データ  
wait : 表示する時間をミリ秒で表現。デフォルト100  
#### 出力  
なし
#### 例) MATLED SET 0 FFFFFFFFFFFFFFFF 100

## MATLED RUN - パターンアニメーション開始
#### 実行後の出力  
> MATLED SHOW [表示されていたPattern]

## MATLED STOP - パターンアニメーション停止
#### 出力  
> STOP

## MATLED SAVE - パターン保存
#### 出力  
> SAVE

## MATLED LOAD - パターン読み込み
#### 出力  
> LOAD

## MATLED CLEAR - パターン消去
#### 出力  
> CLEAR

## MATLED ROTATE n - 表示の向きを指定
#### 引数
n = 0〜3   
マトリクスLEDの出っ張りを上・左になるようにして上から見た場合
<img src="https://github.com/yhironaka/yhironaka.github.io/blob/master/images/IchigoDotS/IchigoDot-Rotate.jpg?raw=true">  

ROTATE|コマンド
----|----
ROTATE=0|MATLED ROTATE 0
ROTATE=1|MATLED ROTATE 1
ROTATE=2|MATLED ROTATE 2
ROTATE=3|MATLED ROTATE 3

#### 出力  
ROTATE n