# はじめに
OPLのレジスタ$08には NOTE SEL というビットがあります。仕様書ではかなりのスペースを使って解説が行われているのですが、
機能の意図が書かれておらず、一体何に使う機能なのかがなかなか分かりにくいです。

また、仕様書には決定的な記述ミスがあり、Y8950の場合だと、まるで外部キーボードを制御するビットかのような誤解があります。
実際には外部キーボードとは一切関係がありません。

この NOTE SEL ビットは何のためにあるのでしょうか？

# NOTE SEL ビットの機能
NOTE SELビットは、キースケールレートによるエンベロープ速度の変化が、1オクターブ内のどの位置で発生するかを制御します。
キースケールレートとは、発音する音の高さに比例して、エンベロープの変化速度を変化させる機能です。
OPLの入力クロックが定格(3.58MHz)だった場合、

- NOTE SELが"0"の場合、CとC#の間、F#とGの間で、エンベロープの速度が変わります。
- NOTE SELが"1"の場合、F#とGの間、C#とDの間で、エンベロープの速度が変わります。

# なぜ、NOTE SELが必要なのか？
仕様書には明確な言及がありませんが、おそら、く音階の周波数を設定するF-Numberのテーブルと関係があると考えられます。

OPLで1オクターブの音を定義する、ノート✕F-Numberの対応表は、仕様書の中で2つ提案されています。１つはC#キー基準で作る標準的なテーブル(後述の表A)です。もう1つはGキー基準で作る高精度なテーブル(後述の表B)です。著者では、標準的なテーブルを利用した場合はNOTE SELを0に、高精度なテーブルを利用した場合はNOTE SELビットを1に設定することが想定されているのではないかと考えています。

以下、詳しく説明します。

# NOTE SELとF-Numberテーブルの関係
キースケールレートによるエンベロープ速度の変化は、F-Numberの値に比例して細かく変わるわけではありません。オクターブが変わった場合と、F-Numberの上位ビットが変化した場合にのみ変わります。OPLの内部では、オクターブと、F-Number(発音周波数を指定するレジスタ)の上位ビットから、「キースケーリング番号」を計算しています。
キースケーリング番号が大きいほど、エンベロープの速度が速くなります。

NOTE SELが"0"の場合、オクターブと、F-NumberのMSB(最上位1ビット)から、キースケーリング番号は次の表に従って決まります。

#### NOTE SEL=0の場合のキースケーリング番号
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
  <td>キースケーリング番号</td>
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

このF-Numberテーブルでは、C#〜F#はF-NumberのMSBが0、からG〜CはF-NumberのMSBが1になっています。したがって、先ほどのキースケーリング番号の表と合わせると、1オクターブ内のキースケーリング番号がF#とGの間で変わることになります。キーボード上で表現してみると、各ノートとキースケール番号の対応は、次の図のようになります（オクターブ3から5を抜粋したものです）。

#### C#基準のF-Numberテーブル(その2)で、NOTE SEL=0の場合のキースケーリング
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

このテーブルは、F-NumberのMSBがすべて1です。NOTE SELを"0"にしたまま、表Bのテーブルを使った場合、各ノートのキースケーリング番号は次のようになります。オクターブが変わるとキースケールは2づつ変化しますが、1オクターブ内ではキースケーリング番号が変化しません。

#### G基準のF-Numberテーブル(その2)で、NOTE SEL=0の場合のキースケーリング
![](https://github.com/digital-sound-antiques/emu8950/wiki/images/Type0_Notesel1.png)

ここで、NOTE SELを"1"に設定すると、キースケーリング番号の計算は、F-NumberのMSBではなく、上位2ビット目を基準にしたものに変わります。

#### NOTE SEL=1の場合のキースケーリング番号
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
  <td>キースケーリング番号</td>
</tr>
</table>

このキースケーリング番号の計算式と、表BのF-Numberに従うと、D#とDの間でF-Numberの上位2位のビットが0から1に変わるので、音の高さとキースケーリング番号の対応は次の図のようになります。
キースケーリング番号が、約1/2オクターブで1づつ変化するようになりました（F-Numberのビット数の関係で、正確に1/2オクターブではなく、半音ずれたところが変化点になってはいますが）。

#### G基準のF-Numberテーブル(その2)で、NOTE SEL=1の場合のキースケーリング
![](https://github.com/digital-sound-antiques/emu8950/wiki/images/Type0_Notesel1.png)

# 仕様書に書かれていないケース
仕様書には、NOTE SEL=1 で F-NumberのMSBが0だった場合のキースケーリング番号の計算式が掲載されていませんが、著者の観測では以下のとおりです。

#### NOTE SEL=1で、F-NumberのMSBが0の場合のキースケーリング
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

表AのF-Numberテーブルを元に、NOTE SELを1に設定した場合、各ノートのキースケーリング番号は次のようになります。

#### C#基準のF-Numberテーブル(その1)でNOTE SEL=1の場合のキースケーリング
![](https://github.com/digital-sound-antiques/emu8950/wiki/images/Type0_Notesel1.png)

ただし、NOTE SEL=1かつF-NumberのMSBが0の場合の表が仕様書に掲載されていないことから、著者は、C#基準のF-Numberテーブルを選択した状態で、NOTE SEL=1に設定して使うことは、設計者の想定していない使い方ではないかと考えています。

# 補足： 仕様書の誤記
## Y8950の仕様書
以下は、Y8950のアプリケーションマニュアルからの引用です。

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

けっこう盛大に間違っていて、

- 説明文中で "1" が "0" になってしまっている箇所がある。
- D6="0" と D6="1" の表が実は逆である。
- "Keyboard Split No." は "Key Scaling No." の誤記である。

という感じです。

## YM3812 の仕様書
Y8950と比べると、$08 レジスタ全体の説明文と、NOTE SELビットの説明文が変わっています。英訳もY8950と比べると無茶苦茶になっていて逆に意味が分かりませんが、「keyboard split for keyboard scaling of rate」という表記があり、どうやらキースケールに関係しそうな機能だということは分かります。Y8950と比べると外部キーボードI/Fが存在しないので、こちらは外部キーボードと誤解することはなさそうですが...。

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
> D6 = "0"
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




