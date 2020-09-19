# はじめに
OPLのレジスタ$08のビット6にNOTESELという機能ビットがあります。

#### レジスタ $08

|D7|D6|D5|D4|D3|D2|D1|D0|
|---|---|---|---|---|---|---|---|
|CSM|NOTESEL||||||

このNOTESELという機能、仕様書ではそこそこの量の解説が書かれています。しかし、仕様書に大幅な記述ミスがあるうえ、機能の意図もユースケースも書かれていないため、読んでもなかなか意味が分かりません。このNOTESELは何のためにあるのでしょうか？どのように使うのでしょうか？

# Y8950 (OPL) の仕様書
以下は、Y8950のアプリケーションマニュアルからの引用です。

> <b>3-1-7. CSM/KEYBOARD-SPLIT/SAMPLE/DA-AD/64K/ROM: ADDRESS[$08]</b>
> This address is used to specify the compsite sinusoidal modeling mode, AD/DA conersion, and type of external memory.
>
> ...
>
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

この仕様書は以下の点が間違っています。

- 説明文中で "1" が "0" になってしまっている箇所がある。
- D6="0" と D6="1" の表が逆転している。
-  "Key Scale No." と書くべき場所が "Keyboard Split No." になってしまっている。

「KEYBOARD SPLIT」という単語はY8950の外部キーボードI/Fを連想させますが、NOTESELと外部キーボードは一切関係がありません。

# NOTESELの機能
OPLには、レートキースケーリングという、発音する音の高さに比例して、エンベロープの速度（レート）を変化させる機能があります。
NOTESELは、レートキースケーリングによるエンベロープ速度の変化が、1オクターブ内のどの位置で起こるかを制御します。

具体的には、OPLの入力クロックが定格3.58MHz、A=440Hzを前提とした場合、

- NOTESELが"0"の場合、F#とGの間で、エンベロープの速度が変わります。
- NOTESELが"1"の場合、C#とDの間で、エンベロープの速度が変わります。

なお、オクターブが変わった場合は、NOTESELの値に関わらずエンベロープ速度の変化が起こります。

# なぜ、NOTESELが必要なのか？
OPLの内部的には、レートキースケーリングによるエンベロープ速度の変化は0から15の16段階あります。この16段階は8オクターブに均等にマッピングでき、言い換えると、1/2オクターブ毎にエンベロープの速度が変わるように設定できます。ただし、1/2オクターブの基準点は、F-Numberテーブル（1オクターブ分の音階に対するF-Number設定値のテーブル）の内容によって変わります。そこで、補正が必要です。この補正を制御するのがNOTESELです。

具体的には

- C#基準のF-Numberテーブル（後述の表A）を利用した場合はNOTESEL=0に
- G基準のF-Numberテーブル（後述の表B）を利用した場合はNOTESEL=1に

それぞれ設定することが設計者の意図と思われます。NOTESELという用語は、おそらく「音階（ノート）テーブルの選択」といった意味合いではないかと推測されます。

# F-Numberとレートキースケーリング
レートキースケーリングによるエンベロープ速度の変化は、F-Numberの値に比例して細かく変わるわけではありません。オクターブと、F-Numberの上位ビット2ビットのみが影響します。

NOTESELが0の場合、OPLの内部では、オクターブと、F-NumberのMSB(最上位1ビット)から、キースケール番号が次の表に従って決まります。キースケール番号はレートキースケーリングの効果を表す値で、0〜15の16段階あります。値が大きいほど、エンベロープの速度が速くなります。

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

#### 表A. C#基準のF-Numberテーブル
<table>
<tr><td rowspan="2">音階</td><td rowspan="2">周波数<br>(4oct)</td><td rowspan="2">F-Number</td><td colspan="10"></td></tr>
<tr><td>D<sub>9</sub></td><td>D<sub>8</sub></td><td>D<sub>7</sub></td><td>D<sub>6</sub></td><td>D<sub>5</sub></td><td>D<sub>4</sub></td><td>D<sub>3</sub></td><td>D<sub>2</sub></td><td>D<sub>1</sub></td><td>D<sub>0</sub></td></tr>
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
</table>

このF-Numberテーブルでは、C#〜F#はF-NumberのMSB(D<sub>9</sub>)が0、からG〜CはF-NumberのMSB(D<sub>9</sub>)が1になっています。したがって、先ほどのキースケール番号の表と合わせると、1オクターブ内のキースケール番号はF#とGの間で変わることになります。キーボード上で表現してみると、各音階とキースケール番号の対応は、次の図のようになります（オクターブ3から5を抜粋したものです。色が変わっている部分でキースケール番号が変化しています）。

#### 各ノートのキースケール番号:C#基準のF-NumberテーブルかつNOTESEL=0の場合
![](https://github.com/digital-sound-antiques/emu8950/wiki/images/Type0_Notesel0.png)

仕様書のNOTESELの説明「This bit is used to specify the separating points for keyboard splits in one octave.（訳：このビットは１オクターブ内のキーボードスプリットの分割点を指定するために使います。」は、この図のようなキーボードとオクターブ分割をイメージしながら書かれたものではないかと想像します。

# もう１つのF-Numberテーブル
ところで、OPLのF-Numberテーブルはもう一つ作り方があります。F-Numberのビット幅を10bit最大まで生かし、周波数指定の精度を上げたテーブルです。以下はY8950の仕様書からの引用で、Gを基準とした1オクターブ分のF-Numberテーブルです。

#### 表B. G基準のF-Numberテーブル
<table>
<tr><td rowspan="2">音階</td><td rowspan="2">周波数<br>(4oct)</td><td rowspan="2">F-Number</td><td colspan="10"></td></tr>
<tr><td>D<sub>9</sub></td><td>D<sub>8</sub></td><td>D<sub>7</sub></td><td>D<sub>6</sub></td><td>D<sub>5</sub></td><td>D<sub>4</sub></td><td>D<sub>3</sub></td><td>D<sub>2</sub></td><td>D<sub>1</sub></td><td>D<sub>0</sub></td></tr>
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
</table>

このテーブルは、F-Numberの MSB(D<sub>9</sub>)がすべて1です。NOTESEL=0の状態で、表Bのテーブルを使った場合、各ノートのキースケール番号は次のようになります。

#### 各ノートのキースケール番号:G基準のF-NumberテーブルかつNOTESEL=0の場合
![](https://github.com/digital-sound-antiques/emu8950/wiki/images/Type1_Notesel0.png)
オクターブが変わるとキースケールが2づつ変化してしまっており、1オクターブ内ではキースケール番号が変化しません。

# NOTESELの効果
ここで、NOTESELを1に設定すると、キースケール番号の計算は、F-NumberのMSBではなく、上位2ビット目(D<sub>8</sub>)を基準にしたものに変わります。

#### NOTESEL=1におけるキースケール番号
<table>
<tr>
  <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;2</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;3</td>
  <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;4</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;5</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;6</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;7</td>
  <td>Octave</td>
</tr><tr>
</tr><tr>
  <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td>
  <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td>
  <td>F-Number MSB (D<sub>9</sub>)</td>
</tr><tr>
  <td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td>
  <td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td>
  <td>F-Number 2nd (D<sub>8</sub>)</td>
</tr><tr>
  <td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td>
  <td>8</td><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td>
  <td>キースケール番号</td>
</tr>
</table>

表BのF-Number（その２）に従うと、D#とDの間でF-Numberの上位2ビット目((D<sub>8</sub>)が0から1に変わるので、このキースケール番号の表から得られる各ノートのキースケール番号は次の図のようになります。

#### 各ノートのキースケール番号:G基準のF-NumberテーブルかつNOTESEL=1の場合
![](https://github.com/digital-sound-antiques/emu8950/wiki/images/Type1_Notesel1.png)
補足: キースケール番号の変化点が、1/2オクターブびったり（6音）ではなく半音ずれています。かといってF-Numberテーブルを半音ずらしてG#を基準に作ることはできません。F-Numberが10bitsを超えてしまうためです。回路を複雑にしないため、ここで変化点が半音ずれてしまうことは妥協されているのではないかと思います。

# 仕様書に書かれていないケース
仕様書には、NOTESEL=1 で F-NumberのMSBが0だった場合のキースケーリング番号の計算式が掲載されていません。著者の調査では、MSBが0のときは上位2ビット目が0だった時と同じです。表にすると以下のとおりです。

#### NOTESEL=1で F-Number MSBが0の場合のキースケーリング
<table>
<tr>
  <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;2</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;3</td>
  <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;4</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;5</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;6</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;7</td>
  <td>Octave</td>
</tr><tr>
</tr><tr>
  <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td>
  <td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td>
  <td>F-Number MSB (D<sub>9</sub>)</td>
</tr><tr>
  <td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td>
  <td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td>
  <td>F-Number 2nd (D<sub>8</sub>)</td>
</tr><tr>
  <td>0</td><td>0</td><td>2</td><td>2</td><td>4</td><td>4</td><td>6</td><td>6</td>
  <td>8</td><td>8</td><td>10</td><td>10</td><td>12</td><td>12</td><td>14</td><td>14</td>
  <td>キーススケール番号</td>
</tr>
</table>

設計者の想定外の使い方とは思いますが、もし表AのF-Numberテーブルを使った状態で、NOTESEL=1に設定すると、各ノートのキースケール番号は次のようになるでしょう。

#### 各ノートのキースケール番号:C#基準のF-NumberテーブルかつNOTESEL=1の場合
![](https://github.com/digital-sound-antiques/emu8950/wiki/images/Type0_Notesel1.png)

# 付録： 他の仕様書
## YM3812 (OPL2) の仕様書
Y8950と比べると、$08 レジスタ全体の説明文と、NOTESELビットの説明文が変わっていますが、以下の点が誤っています。

- D6="0" と D6="1" の表が逆転している。
-  "Key Scaling No." が "Keyboard split number" になってしまっている。

説明文中の"0"と"1"の取り違えは直っていますが、表の"0"と"1"の逆転は直っていません。さらに、Y8950と比べると英語が無茶苦茶で意味が通じなくなっていますが、「keyboard split for keyboard scaling of rate」という表記があり、どうやらキースケールに関係しそうな機能だということは分かるようになっています。Y8950と比べると外部キーボードI/Fが存在しないので、こちらは外部キーボードと誤解することはなさそうですが、一読してここから機能と意図を理解するのは困難です。以下に YM3812 の仕様書の当該箇所を引用します。

> 3-1-3 CSM Mode/Keyboard Split: Address ($08)
> This register sets the mode to the music mode or speech synthesize mode, and determines the keyboard split for keyboard scaling of rate.
>
> ...
>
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

NTS=0と1の場合の表はOPL2と同じように見えますが、著者はOPL3の実物を確認していないため、この仕様書が正しいのか間違いなのかは不明です。

> NTS (NOTE SEL) Keyboard split selection
> Select the keyboard split method to determine the key scale number.
>
> ...
>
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



