OPL and its derivatives, such as YM3526, Y8950, YM3812, YMF262 and YMF278B have a function called 'NOTESEL'.

#### Register $08 on OPL/OPL2
|D7|D6|D5|D4|D3|D2|D1|D0|
|---|---|---|---|---|---|---|---|
|CSM|NOTESEL||||||

The NOTESEL function has a decent amount of explanation in the OPL specification. However, it is difficult to understand the meaning of this feature because there are significant description errors in the specification, and neither the intent of the feature nor the use cases are described. What is the purpose of the NOTESEL? How does it work?

# Y8950 (OPL) specification
The following is a quote from the Y8950 application manual.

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
> <table><tr><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;2</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;3</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;4</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;5</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;6</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;7</td><td>Octave</td></tr><tr><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;2</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;3</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;4</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;5</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;6</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;7</td><td>Block data</td></tr><tr><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td>F-Num•MSB</td></tr><tr><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>F-Num•2nd</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td><td>Keyboard split No.</td></tr></table>
>
> D6 = "1"
> <table><tr><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;2</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;3</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;4</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;5</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;6</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;7</td><td>Octave</td></tr><tr><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;0</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;1</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;2</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;3</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;4</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;5</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;6</td><td colspan="2">&nbsp;&nbsp;&nbsp;&nbsp;7</td><td>Blockdata</td></tr><tr><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>0</td><td>1</td><td>F-Num•MSB</td></tr><tr><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>*</td><td>F-Num•2nd</td></tr><tr><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td><td>8</td><td>9</td><td>10</td><td>11</td><td>12</td><td>13</td><td>14</td><td>15</td>  <td>Keyboard split No.</td></tr></table>* DON'T CARE

This specification has the following errors.

- "1" is incorrectly written as "0" in some part.
- The tables for D6="0" and D6="1" are reversed.
- Keyboard Split No." is wrong. "Keyboard Scale No." is correct.

Further, the term "KEYBOARD SPLIT" reminds us of the Y8950's external keyboard I/F, but there is no relationship between NOTESEL and the external keyboards.

# Functionality of NOTESEL
The OPL has a feature called rate key-scaling, which changes the envelope speed (rate) in proportion to the pitch of the note being played. The NOTESEL bit controls the splitting point in one octave where the envelope speed changes.

Aassuming that the input clock of OPL is rated 3.58MHz and A=440Hz,

- When NOTESEL=0, the speed of the envelope changes between notes F# and G. 
- When NOTESEL=1, the speed of the envelope changes between notes C# and D.

Note that once the octave is changed, the envelope speed will change regardless of the NOTESEL value.

# Why NOTESEL is needed?
Internally, the OPL has 16 levels of rate key scaling to vary the envelope speed. These 16 levels are mapped evenly to 8 octaves; in other words, the envelope speed is will be changed at every half-octave. However, the splitting point of the half-octave depends on the contents of the <b>F-Number table</b>. Some correction is needed depending on which table is selected and it is controlled by NOTESEL.

Specifically, the following seems to be the designer's intention.

- If we select C#-based note vs. F-Number table (Table A in the later section), NOTESEL should be set to 0.
- If we select G-based note vs. F-Number table (Table B in the later section), NOTESEL should be set to 1.

# Rate key-scaling and F-Number
In rate-key scaling, the change in envelope rate is roughly proportional to the value of the F-Number. The rate depends only the octave and the upper 2bits of the F-Number.

When NOTESEL is 0, the <b>key scale number</b> is determined by the octave and the F-Number MSB (most significant bit) according to the following table. The key scale number is a value that represents the effect of rate key-scaling. It has 16 levels from 0 to 15. The higher the value, the faster the envelope rate is.

#### Key scale number when NOTESEL=0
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
  <td>Key scale number</td>
</tr>
</table>

We can see what the MSB in F-Number means by looking at the F-Number table. The following is F-Number table based on C# ranged in a single octabe, taken from 3-1-8 in the Y8950 specification.

#### Table A. C# based F-Number table
<table>
<tr><td rowspan="2">Note</td><td rowspan="2">Freq.(Hz)</td><td rowspan="2">F-Number</td><td colspan="10"></td></tr>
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

In this table, the F-Number MSB (D<sub>9</sub>) is 0 for C# to F# and the F-Number MSB (D<sub>9</sub>) is 1 for G to C. Therefore, when combined with the previous table of key scale numbers, the key scale number within an octave will change between F# and G.

Represented on the keyboard image, the correspondence between each scale and the key scale numbers looks like the following diagram ( excerpt of octaves 3 to 5).

#### Note and Key scale No. for C#-based F-Number and NOTESEL=0
![](https://github.com/digital-sound-antiques/emu8950/wiki/images/Type0_Notesel0.png)

# Alternative F-Number table.
There is another way to make OPL's F-Number table: a table that takes advantage of the F-Number's 10-bit width to increases the accuracy of the frequency. The following is the G based F-Number table, taken from the Y8950 specification.

#### Table B. G based F-Number table
<table>
<tr><td rowspan="2">Note</td><td rowspan="2">Freq.(Hz)</td><td rowspan="2">F-Number</td><td colspan="10"></td></tr>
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

This table has an F-Number MSB (D<sub>9</sub>) that is all 1. If we use the Table B with NOTESEL=0, the key scale number of each note is as the following image.

#### Note vs. Key scale number -  G-based F-Number and NOTESEL=0
![](https://github.com/digital-sound-antiques/emu8950/wiki/images/Type1_Notesel0.png)
In this image, the key scale number changes two per one octave. In other words, the key scale number does not change within an octave.

# The Effect of NOTESEL
Here if we set NOTESEL to 1, the key scale number calculation will change to one based on the upper second bit (D<sub>8</sub>) instead of the MSB as follows.

#### Key scale No. when NOTESEL=1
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
  <td>Key scale number</td>
</tr>
</table>

In Table B, notice that the upper second bit of the F-Number (D<sub>8</sub>) changes from 0 to 1 between notes D# and D. The key scale number of each note for NOTESEL=1 is as shown in the following figure.

#### Note vs. Key scale number - G-based F-Number and NOTESEL=0
![](https://github.com/digital-sound-antiques/emu8950/wiki/images/Type1_Notesel1.png)

Note: The key scale number change point is not exactly a half-octave, but a half note off. But we can't make the F-Number table by shifting a semitone, because the F-Number will exceed 10bits. The author think this is the limitation of OPL.

# Case not mentioned in the specification
The specification does not provide a table for calculating the key scaling number when NOTESEL=1 and the MSB of the F-Number is 0. According to the author's research, when the MSB is 0, it is the same as when the second highest bit is 0. The table is as follows.

#### Key scale No. when NOTESEL=1 and F-Number MSB=0.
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
  <td>Key scale number</td>
</tr>
</table>

The author thinks this is not how the designer envisioned it to be used, but if we set NOTESEL=1 with the F-Number Table A, the key scale number for each note would look like following.

#### Note vs. Key scale number -  C#-based F-Number and NOTESEL=1
![](https://github.com/digital-sound-antiques/emu8950/wiki/images/Type0_Notesel1.png)

# Appendix: Other Specifications
## YM3812 (OPL2) Specification
Compared to Y8950, the description of the $08 register and the description of the NOTESEL bit have changed.
The relevant sections of the YM3812 specification are quoted below.

> 3-1-3 CSM Mode/Keyboard Split: Address ($08)
> This register sets the mode to the music mode or speech synthesize mode, and determines the keyboard split for keyboard scaling of rate.
>
> ...
>
> D6 (NOTESEL): This bit controls the split point of the keyboard. When "0", the keyboard split is the second bit from the most siginificant bit (MSB) of the F-Number. The MSB of the F-Number is controlled when "1". This is illustrated below.
>
> ...

YM3812 has no external keyboard I/F, so It seems unlikely that NOTESEL will be mistaken for an external keyboard-related function. But it's still difficult to understand the function and intent from this point on in a single reading. Compared to the Y8950, the translation is not quite right, or it's even more confusing. On the other hand, there is the notation "keyboard split for keyboard scaling of rate" thus We can imagine that it is something related to the rate key-scaling.

Also, as with Y8950, the following points remain incorrect

- The tables for D6="0" and D6="1" are reversed.
- "Keyboard split number" is incorrect. "Key scaling number" is correct.

## YMF262 (OPL3) Specification
It's a fairly simple description.

> NTS (NOTE SEL) Keyboard split selection
> Select the keyboard split method to determine the key scale number.

The table of key scale numbers has at last been revised to "Key scale No." from "Keyboard split number". The table looks the same as OPL2, but the author has not checked the actual OPL3 chip, so it's unclear whether this specification is correct or wrong.

## YMF278B (OPL4) Specification
Now that the meaning of "keyboard split" is explained, we can finally guess the design intent.

> 08H KEYBOARD SPLIT SELECTION
>
> Eight octaves are split into a total of 16 and rate key scaling is performed by splitting one octave in half.
>
> This octave splitting is called "keyboard split".
> 
> NTS determines the keyboard split separation point.
> When NTS is set to "0", the separation point is determined by the higher two bits of the F number.
> When NTS is set to "1", the separation point is determined byt the MSB of the F number.

The key scale number table looks the same as OPL3, but The author haven't checked whether this is correct or incorrect compared to the actual OPL4.