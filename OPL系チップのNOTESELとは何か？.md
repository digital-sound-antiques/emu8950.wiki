# はじめに
OPLのレジスタ$08にはビット6にNOTESELという機能があります。仕様書ではかなりのスペースを使って解説が行われているのですが、
誤記もあり、機能の意図もユースケースも書かれていません。このNOTESELは何のためにあるのでしょうか？どのように使うのでしょうか？

# NOTESELの機能
NOTESELは、レートキーススケーリング機能によるエンベロープ速度の変化が、1オクターブ内のどの位置で発生するかを制御します。レートキースケーリングとは、発音する音の高さに比例して、エンベロープの変化速度（レート）を変化させる機能です。
OPLの入力クロックが定格(3.58MHz)だった場合、

- NOTESELが"0"の場合、CとC#の間、F#とGの間で、エンベロープの速度が変わります。
- NOTESELが"1"の場合、F#とGの間、C#とDの間で、エンベロープの速度が変わります。

仕様書にはこのような書き方はされておらず、また利用法についても全く言及がありません。

# なぜ、NOTESELが必要なのか？
レートキースケーリングによる速度変化は16段階あります。この速度変化を、OPLが表現可能な8オクターブに均等にマップするためです。
オクターブの半分毎にレートを1づつ変化させるためです。

具体的には、仕様書に掲載されているC#基準の音階×F-Numberテーブル（後述の表A)利用した場合はNOTESELを0に、G基準の音階×F-Numberテーブル（後述の表B）を利用した場合はNOTESELビットを1に設定することが想定されていると思われます。

以下、なぜそう考えるに至ったかを詳しく説明していきます。

# NOTESELとF-Numberテーブルの関係
レートキースケーリングによるエンベロープ速度の変化は、F-Numberの値に比例して細かく変わるわけではありません。オクターブが変わった場合と、F-Numberの上位ビットが変化した場合にのみ変わります。OPLの内部では、オクターブと、F-Number(発音周波数を指定するレジスタ)の上位ビットから、「キースケール番号」を計算しています。
キースケール番号は0〜15の16段階あり、値が大きいほど、エンベロープの速度が速くなります。

NOTESELが0の場合、OPLの内部では、オクターブと、F-NumberのMSB(最上位1ビット)から、キースケール番号が次の表に従って決まります。

#### NOTESEL=0の場合のキースケール番号
<table>
<tr>
  <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;2</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;3</td>
  <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;4</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;5</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;6</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;7</td>
  <td>Octave</td>
</tr><tr>
  <td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td>
  <td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td>
  <td>F-Number MSB</td>
</tr><tr>
  <td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
  <td>8</td><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td>
  <td>キースケール番号</td>
</tr>
</table>

F-NumberのMSBにどういう意味があるかは、F-Numberのテーブルを見ると分かります。次はY8950の仕様書の3-1-8から引用した、C#を基準とした1オクターブ分のF-Numberテーブルです。

#### 表A. C#基準のF-Numberテーブル（その１）
<table>
<tbody><tr><td rowspan="2">音階</td><td rowspan="2">周波数<br>(4oct)</td><td rowspan="2">F-Number</td><td colspan="2">$B0～$B8</td><td colspan="8">$A0～$A8</td></tr>
<tr><td>D<sub>1</sub></td><td>D<sub>0</sub></td><td>D<sub>7</sub></td><td>D<sub>6</sub></td><td>D<sub>5</sub></td><td>D<sub>4</sub></td><td>D<sub>3</sub></td><td>D<sub>2</sub></td><td>D<sub>1</sub></td><td>D<sub>0</sub></td></tr>
<tr><td>C#</td><td>277.2</td><td>363</td><td>0</td><td>1</td><td>0</td><td>1</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>1</td></tr>
<tr><td>D </td><td>293.7</td><td>385</td><td>0</td><td>1</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td></tr>
<tr><td>D#</td><td>311.1</td><td>408</td><td>0</td><td>1</td><td>1</td><td>0</td><td>0</td><td>1</td><td>1</td><td>0</td><td>0</td><td>0</td></tr>
<tr><td>E </td><td>329.6</td><td>432</td><td>0</td><td>1</td><td>1</td><td>0</td><td>1</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
<tr><td>F </td><td>349.2</td><td>458</td><td>0</td><td>1</td><td>1</td><td>1</td><td>0</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td></tr>
<tr><td>F#</td><td>370.0</td><td>485</td><td>0</td><td>1</td><td>1</td><td>1</td><td>1</td><td>0</td><td>0</td><td>1</td><td>0</td><td>1</td></tr>
<tr><td>G </td><td>392.0</td><td>514</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td></tr>
<tr><td>G#</td><td>415.3</td><td>544</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
<tr><td>A </td><td>440.0</td><td>577</td><td>1</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td></tr>
<tr><td>A#</td><td>466.2</td><td>611</td><td>1</td><td>0</td><td>0</td><td>1</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1</td><td>1</td></tr>
<tr><td>B </td><td>493.9</td><td>647</td><td>1</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>1</td><td>1</td></tr>
<tr><td>C </td><td>523.3</td><td>686</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>1</td><td>1</td><td>0</td></tr>
</tbody></table>

このF-Numberテーブルでは、C#〜F#はF-NumberのMSBが0、からG〜CはF-NumberのMSBが1になっています。したがって、先ほどのキースケール番号の表と合わせると、1オクターブ内のキースケール番号はF#とGの間で変わることになります。キーボード上で表現してみると、各音階とキースケール番号の対応は、次の図のようになります（オクターブ3から5を抜粋したものです）。

#### C#基準のF-Numberテーブル(その2)で、NOTE SEL=0の場合
![](https://github.com/digital-sound-antiques/emu8950/wiki/images/Type0_Notesel0.png)

ところで、OPLのF-Numberテーブルはもう一つ作り方があります。F-Numberのビット幅を10bit最大まで生かして、周波数指定の精度を上げる作り方です。以下はY8950の仕様書からの引用で、Gを基準とした1オクターブ分のF-Numberテーブルです。

#### 表B. G基準のF-Numberテーブル（その２）
<table>
<tbody><tr><td rowspan="2">音階</td><td rowspan="2">周波数<br>(4oct)</td><td rowspan="2">F-Number</td><td colspan="2">$B0～$B8</td><td colspan="8">$A0～$A8</td></tr>
<tr><td>D<sub>1</sub></td><td>D<sub>0</sub></td><td>D<sub>7</sub></td><td>D<sub>6</sub></td><td>D<sub>5</sub></td><td>D<sub>4</sub></td><td>D<sub>3</sub></td><td>D<sub>2</sub></td><td>D<sub>1</sub></td><td>D<sub>0</sub></td></tr>
<tr><td>G </td><td>392.0</td><td>514</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td></tr>
<tr><td>G#</td><td>415.3</td><td>544</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
<tr><td>A </td><td>440.0</td><td>577</td><td>1</td><td>0</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td></tr>
<tr><td>A#</td><td>466.2</td><td>611</td><td>1</td><td>0</td><td>0</td><td>1</td><td>1</td><td>0</td><td>0</td><td>0</td><td>1</td><td>1</td></tr>
<tr><td>B </td><td>493.9</td><td>647</td><td>1</td><td>0</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>1</td><td>1</td></tr>
<tr><td>C </td><td>523.3</td><td>686</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>1</td><td>1</td><td>0</td></tr>
<tr><td>C#</td><td>554.4</td><td>727</td><td>1</td><td>0</td><td>1</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>1</td><td>0</td></tr>
<tr><td>D </td><td>587.3</td><td>770</td><td>1</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td><td>0</td></tr>
<tr><td>D#</td><td>622.2</td><td>816</td><td>1</td><td>1</td><td>0</td><td>0</td><td>1</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
<tr><td>E </td><td>659.3</td><td>864</td><td>1</td><td>1</td><td>0</td><td>1</td><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
<tr><td>F </td><td>698.5</td><td>916</td><td>1</td><td>1</td><td>1</td><td>0</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>0</td></tr>
<tr><td>F#</td><td>740.0</td><td>970</td><td>1</td><td>1</td><td>1</td><td>1</td><td>0</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td></tr>
</tbody></table>

このテーブルは、F-NumberのMSBがすべて1です。NOTESELを0にしたまま、表Bのテーブルを使った場合、各ノートのキースケール番号は次のようになります。オクターブが変わるとキースケールは2づつ変化しますが、1オクターブ内ではキースケール番号が変化しません。

#### G基準のF-Numberテーブル(その2)で、NOTESEL=0の場合
![](https://github.com/digital-sound-antiques/emu8950/wiki/images/Type0_Notesel1.png)

ここで、NOTESELを1に設定すると、キースケール番号の計算は、F-NumberのMSBではなく、上位2ビット目を基準にしたものに変わります。

#### NOTESEL=1の場合のキースケール番号
<table>
<tr>
  <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;2</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;3</td>
  <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;4</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;5</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;6</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;7</td>
  <td>Octave</td>
</tr><tr>
</tr><tr>
  <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td>
  <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td>
  <td>F-NumberのMSB</td>
</tr><tr>
  <td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td>
  <td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td>
  <td>F-Numerの上位2ビット目</td>
</tr><tr>
  <td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
  <td>8</td><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td>
  <td>キースケール番号</td>
</tr>
</table>

表BのF-Number（その２）に従うと、D#とDの間でF-Numberの上位2位のビットが0から1に変わるので、このキースケール番号の表から得られる各ノートのキースケール番号は次の図のようになります。


#### G基準のF-Numberテーブル(その2)で、NOTESEL=1の場合
![](https://github.com/digital-sound-antiques/emu8950/wiki/images/Type0_Notesel1.png)

（キーススケール番号の変化点が、1/2オクターブびったりではなく半音ずれていますが、F-Numberの精度的に上位2ビット目の検査だけでは正確に1/2オクターブちょうどを判定できないためです。おそらく回路を複雑にしすぎないための妥協でしょう...）。

# 仕様書に書かれていないケース
仕様書には、NOTESEL=1 で F-NumberのMSBが0だった場合のキースケーリング番号の計算式が掲載されていません。著者の調査ではMSBが0のときは上位2ビット目が0だった時と同じとなります。表にすると以下のとおりです。

#### NOTESEL=1で、F-NumberのMSBが0の場合のキースケーリング
<table>
<tr>
  <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;2</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;3</td>
  <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;4</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;5</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;6</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;7</td>
  <td>Octave</td>
</tr><tr>
</tr><tr>
  <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td>
  <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td>
  <td>F-NumberのMSB</td>
</tr><tr>
  <td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td>
  <td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td>
  <td>F-Numerの上位2ビット目</td>
</tr><tr>
  <td>0</td><td>0</td><td>2</td><td>2</td><td>4</td><td>4</td><td>6</td><td>6</td>
  <td>8</td><td>8</td><td>10</td><td>10</td><td>12</td><td>12</td><td>14</td><td>14</td>
  <td>キースケーリング番号</td>
</tr>
</table>

もし、表AのF-Numberテーブルを使った状態で、NOTESEL=1に設定すると、各ノートのキースケール番号は次のようになります。

#### C#基準のF-Numberテーブル(その1)でNOTESEL=1の場合
![](https://github.com/digital-sound-antiques/emu8950/wiki/images/Type0_Notesel1.png)

ただし、NOTESEL=1でF-NumberのMSBが0の場合の表が仕様書に掲載されていないことから、著者は、C#基準のF-Numberテーブルを選択した状態で、NOTESEL=1に設定して使うことは、設計者の想定していない使い方ではないかと考えています。

# 補足： 仕様書の誤記
NOTESELに関しては、OPL仕様書には大きな記述ミスがあり、そこも機能の利用法が分からなくなる原因となっています。

## Y8950 (OPL) の仕様書
以下は、Y8950のアプリケーションマニュアルからの引用です。
この仕様書は以下の点が間違っています。

- 説明文中で "1" が "0" になってしまっている箇所がある。
- D6="0" と D6="1" の表が逆転している。
-  "Key Scaling No." が "Keyboard Split No." になってしまっている。

Y8950は外部キーボードが接続できるため、「Keyboard Split」という用語が、外部キーボードの制御機能と誤読される原因となっています。

> <b>3-1-7. CSM/KEYBOARD-SPLIT/SAMPLE/DA-AD/64K/ROM: ADDRESS[$08]</b>
> This address is used to specify the compsite sinusoidal modeling mode, AD/DA conersion, and type of external memory.
> ...
> D6 (NOTESEL): This bit is used to specify the separating points for keyboard splits in one octave. 
When this bit is set to "0", the separating points are specified by the second bits from F-Number MSB; 
when this bit is set to "0", the separating points are specified by the F-Number MSB. 
Tables below show the setting conditions. (Also refer to "F-Number/BLOCK".)
>
> D6 = "0"
> <table>
> <tr>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;2</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;3</td>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;4</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;5</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;6</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;7</td>
>   <td>Octave</td>
> </tr><tr>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;2</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;3</td>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;4</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;5</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;6</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;7</td>
>   <td>Block data</td>
> </tr><tr>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td>
>   <td>F-Num•MSB</td>
> </tr><tr>
>   <td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td>
>   <td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td>
>   <td>F-Num•2nd</td>
> </tr><tr>
>   <td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
>   <td>8</td><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td>
>   <td>Keyboard split No.</td>
> </tr>
> </table>
>
> D6 = "1"
> <table>
> <tr>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;2</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;3</td>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;4</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;5</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;6</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;7</td>
>   <td>Octave</td>
> </tr><tr>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;2</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;3</td>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;4</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;5</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;6</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;7</td>
>   <td>Blockdata</td>
> </tr><tr>
>   <td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td>
>   <td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td>
>   <td>F-Num•MSB</td>
> </tr><tr>
>   <td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td>
>   <td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td>
>   <td>F-Num•2nd</td>
> </tr><tr>
>   <td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
>   <td>8</td><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td>
>   <td>Keyboard split No.</td>
> </tr>
> </table>
> * DON'T CARE

## YM3812 (OPL2) の仕様書
Y8950と比べると、$08 レジスタ全体の説明文と、NOTESELビットの説明文が変わっていますが、以下の点が誤っています。

- D6="0" と D6="1" の表が逆転している。
-  "Key Scaling No." が "Keyboard split number" になってしまっている。

説明文中の"0"と"1"の取り違えは直っていますが、表の"0"と"1"の逆転は直っていません。さらに、Y8950と比べると英語が無茶苦茶で意味が通じなくなっていますが、「keyboard split for keyboard scaling of rate」という表記があり、どうやらキースケールに関係しそうな機能だということは分かるようになっています。Y8950と比べると外部キーボードI/Fが存在しないので、こちらは外部キーボードと誤解することはなさそうですが、一読してここから機能と意図を理解するのは困難です。以下に YM3812 の仕様書の当該箇所を引用します。

> 3-1-3 CSM Mode/Keyboard Split: Address ($08)
> This register sets the mode to the music mode or speech synthesize mode, and determines the keyboard split for keyboard scaling of rate.
> ...
> D6 (NOTESEL): This bit controls the split point of the keyboard. When "0", the keyboard split is the second bit from the most siginificant bit (MSB) of the F-Number. The MSB of the F-Number is controlled when "1". This is illustrated below.
>
> D6 = "0"
> <table>
> <tr>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;2</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;3</td>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;4</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;5</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;6</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;7</td>
>   <td>Octave</td>
> </tr><tr>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;2</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;3</td>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;4</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;5</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;6</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;7</td>
>   <td>Block data</td>
> </tr><tr>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td>
>   <td>F-Num•MSB</td>
> </tr><tr>
>   <td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td>
>   <td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td>
>   <td>F-Num•2nd</td>
> </tr><tr>
>   <td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
>   <td>8</td><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td>
>   <td>Keyboard split number</td>
> </tr>
> </table>
>
> D6 = "1"
> <table>
> <tr>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;2</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;3</td>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;4</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;5</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;6</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;7</td>
>   <td>Octave</td>
> </tr><tr>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;2</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;3</td>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;4</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;5</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;6</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;7</td>
>   <td>Block Data</td>
> </tr><tr>
>   <td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td>
>   <td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td>
>   <td>F-Num•MSB</td>
> </tr><tr>
>   <td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td>
>   <td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td>
>   <td>F-Num•2nd</td>
> </tr><tr>
>   <td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
>   <td>8</td><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td>
>   <td>Keyboard split number</td>
> </tr>
> </table>
> * DON'T CARE

## YMF262 (OPL3) の仕様書
かなり単純な記述になっています。表内の「Keyboard split number」がついに「Key scale No.」に修正されています。

NTS=0と1の場合の表はOPL2と同じように見えますが、OPL3の実物での動作を確認していないため、この仕様書の記載が間違っているかどうかは分かりません。

> NTS (NOTE SEL) Keyboard split selection
> Select the keyboard split method to determine the key scale number.
> ...
> When NTS=0
> <table>
> <tr>
>   <td>BLOCK Data</td>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;2</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;3</td>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;4</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;5</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;6</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;7</td>
> </tr><tr>
> </tr><tr>
>   <td>F-NUMBER MSB</td>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td>
> </tr><tr>
>   <td>F-NUMBER 2nd</td>
>   <td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td>
>   <td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td>
> </tr><tr>
>   <td>Key scale No.</td>
>   <td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
>   <td>8</td><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td>
> </tr>
> </table>
>
> When NTS=1
> <table>
> <tr>
>   <td>BLOCK Data</td>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;2</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;3</td>
>   <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;4</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;5</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;6</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;7</td>
> </tr><tr>
>   <td>F-NUMBER MSB</td>
>   <td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td>
>   <td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td>
> </tr><tr>
>   <td>F-NUMBER 2nd</td>
>   <td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td>
>   <td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td>
> </tr><tr>
>   <td>Key scale No.</td>
>   <td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
>   <td>8</td><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td>
> </tr>
> </table>
> *: Don't care

## YMF278B (OPL4) の仕様書
ついに 「keyboard split」 の意味が説明されました。Key scale No.の表はOPL3と同一です。

> 08H KEYBOARD SPLIT SELECTION
>
> Eight octaves are split into a total of 16 and rate key scaling is performed by splitting one octave in half.
>
> This octave splitting is called "keyboard split".
> 
> NTS determines the keyboard split separation point.
> When NTS is set to "0", the separation point is determined by the higher two bits of the F number.
> When NTS is set to "1", the separation point is determined byt the MSB of the F number.



