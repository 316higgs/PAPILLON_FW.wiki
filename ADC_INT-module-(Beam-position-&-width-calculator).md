# PAPILLON FW: Beam Position & Width Calculator

# Contents
### - [Firmware Design](https://github.com/316higgs/PAPILLON_FW/wiki/_new#firmware-design)
### - [I/O](https://github.com/316higgs/PAPILLON_FW/wiki/_new#io)
### - [Signals](https://github.com/316higgs/PAPILLON_FW/wiki/_new#signals)
### - [IP](https://github.com/316higgs/PAPILLON_FW/wiki/_new#ip)

# Firmware Design

**PAPILLON firmwareの2022年版は[こちら](https://github.com/316higgs/PAPILLON_FW/tree/v2022)で管理している。**

**環境：**

**OS: Windows 10 Pro (2022.1月現在Windows 11でのVivadoはサポートされてない)**

**Firmware Design Tool: Vivado v2019.2 HL design edition**


<details>
<summary>1. Initialization of Signal (Starting ADC_INT module)</summary>

ADC_INT moduleが呼ばれるとまず`sRST`が最初に立ち上がり、`initADC_INT`が立ち上がる。ここで`initADC_INT`が立ち上がったことで各信号が初期化され、`initADC_INT`は`WRITE_ENABLE`が立ち上がるとOFFになる。

また波形の読み込み開始を示す`intwe`は`WRITE_ENABLE`を見てONになり、ここからSSEMから入力された波形を各ch1サンプルずつ読み込んでいき、最初にペデスタルの計算をしていく。

```verilog
FD RST_FD(.D(WRITE_ENABLE), .C(SYSCLK), .Q(intwe));

always@(posedge SYSCLK) begin
  if (sRST) begin
    initADC_INT <= 1'b1;
  end
  else begin
    initADC_INT <= ~WRITE_ENABLE;
  end
end
```
![](https://user-images.githubusercontent.com/58967550/185020699-c8cc0dcb-3392-4b4f-bd92-0093a4d5afdb.png)
|:--|
| *最初にADC_INT moduleのinputとして`sRST`がONになると`init_ADC_INT`がONになり、これによって以降の計算で用いる各信号が初期化される。`sRST`がOFFになってから13クロック置いて`WRITE_ENABLE`がONになり、これを見て`initADC_INT`はOFFに、`intwe`はONになる。`intwe`がONになったことでSSEMから入力された波形の読み込みを開始する。* |
</details>

<details>
<summary>2. Pedestal Calculation</summary>

各信号の初期化を終えたあと、ADC_SiTCP_RAWモジュール内で波形の読み込みが始まることで立ち上がる`WRITE_ENABLE`を見て`intwe`が立ち上がる。このタイミングでSSEMからの波形情報を取り込んで計算に使うが、まずは各chのペデスタルを計算する。PAPILLONボードに実装されたADC chipの設定は
**80 MHzで640サンプルをサンプリングする(8 usecのtime windowに相当)**
が、**640サンプル中最初の64サンプル(800 nsec相当)をペデスタル計算に使い、その後の576サンプルを位置・幅計算に使う**ことにする。

ここでペデスタルは64サンプル分の波高の平均と定義する。`CountClkPed`はクロックに同期して1, 2, 1, 2…と繰り返してカウントをとる信号で、`CountCalPed`はサンプル数を数える信号になっている。読み込まれる波形は2クロックあたり1サンプル分読み込まれる仕様のため、`CountClkPed`が2回数えた時に1回サンプル数と波高を足し上げていく(`CountClkPed==1`の時に1クロック遅れてその波高を足す)。生の波形`RawWDXX`を`SumRawWDXX`を64サンプル分足し上げ、64サンプル目で足し上げ終了を示す`FinPedCal`が立ち上がる。

```verilog
else if (intwe) begin
  RawWD00[12:0] <= {1'd0, WRITE_DATA[12*1-1 : 12*0]};
  RawWD01[12:0] <= {1'd0, WRITE_DATA[12*2-1 : 12*1]};
  ...
  RawWD23[12:0] <= {1'd0, WRITE_DATA[12*24-1 : 12*23]};
        
  CountClkPed[1:0] <= CountClkPed[1:0] + 2'd1;
  if (CountClkPed[1:0]==2'd2) begin
    CountClkPed[1:0] <= 2'd1;
  end
        
  if (CountClkPed[1:0]==2'd2 & CountCalPed<=16'd63) begin
    CountCalPed[16:0] <= CountCalPed[16:0] + 17'd1;
  end
        
  if (CountClkPed[1:0]==2'd1 & CountCalPed<=16'd63) begin
    SumRawWD00[47:0] <= SumRawWD00[47:0] + {36'd0, WRITE_DATA[12*1-1 : 12*0]};
    SumRawWD01[47:0] <= SumRawWD01[47:0] + {36'd0, WRITE_DATA[12*2-1 : 12*1]};
    ...
    SumRawWD23[47:0] <= SumRawWD23[47:0] + {36'd0, WRITE_DATA[12*24-1 : 12*23]};
  end

  if (CountCalPed==17'd63) begin
    FinPedCal <= 1'd1;
  end
  ...
end
```
![Untitled 1](https://user-images.githubusercontent.com/58967550/185022266-3673dadb-f1ce-4f6e-a47e-2accf895f5f9.png)
|:--|
| *`intwe`がONになると`CountClkPed`はクロックを数え、`CountCalPed`は2クロックおきにサンプル数を数える。`RawWDXX`は`WRITE_DATA`から生の波形を受けているが、`WRITE_DATA`の値は2クロックおきに値が変わるため2クロックおきで`SumRawWDXX`として波形の足しあげをしていく。* |

![Untitled 2](https://user-images.githubusercontent.com/58967550/185022349-89aee06a-66fe-4624-bd9a-b2c9a30571ad.png)
|:--|
| *`CountCalPed`が64サンプルを数え終えると足しあげ終了を示すFinPedCalが立ち上がり、次に平均を求めるための割り算に入る。* |

これで波形の足し上げができたら平均を求めるために割り算をする必要があるが、もし
$2^n$の割り算であれば
$n$回のbit shiftで実現できる。
$64 = 2^6$なので、`FinPedCal`が立ち上がるのを見てから各chの`SumRawXX`を右に6 bit分シフトする。割り算をした際の四捨五入も考慮するために割った時の直下のbitである`SumRawWDXX[5]`が1の場合は切り上げで+1した値を`pedestalXX`に入れ、0の場合はそのままの値を入れる。この割り算は`FinPedCal`から1クロック遅れて各ch一斉に行ない、それと同時にペデスタル計算の終了を示す`DecidedPed`が立ち上がる。この`DecidedPed`の立ち上がりを見てこの後は計算したペデスタルと残り576サンプルを使いビーム位置・幅計算を進めていく。

```verilog
else if (intwe) begin
  ...
  if (FinPedCal==1'b1) begin
    if (SumRawWD00[5]==1'b1) begin
      pedestal00[12:0] <= SumRawWD00[18:6] + 1'd1;
    end
    else begin
      pedestal00[12:0] <= SumRawWD00[18:6];
    end
    if (SumRawWD01[5]==1'b1) begin
      pedestal01[12:0] <= SumRawWD01[18:6] + 1'd1;
    end
    else begin
      pedestal01[12:0] <= SumRawWD01[18:6];
    end
    ...
    if (SumRawWD23[5]==1'b1) begin
      pedestal23[12:0] <= SumRawWD23[18:6] + 1'd1;
    end
    else begin
      pedestal23[12:0] <= SumRawWD23[18:6];
    end
          
    DecidedPed <= 1'b1;
  end
end
```
![Untitled 3](https://user-images.githubusercontent.com/58967550/185022446-675e6f02-4035-4646-9b17-77004c3b1161.png)
|:--|
| *64サンプルの足しあげが終わった後`FinPedCal`がONになり、この後各ch一斉にbitシフトにより割り算を行なうことでペデスタルの計算をする。ここでは0ch目の信号量`SumRawWD00`が130,171で、これをサンプル数の64で割った2,034が`pedestal00`に出力されている。ここで割り算の結果は四捨五入を考慮している。ペデスタルの計算が終わると`DecidedPed`がONになり、この後は計算したペデスタルと後ろ576サンプルを用いてビーム位置・幅計算を進めていく。* |
</details>

<details>
<summary>3. Accumulation of Signal Quantities</summary>

`initADC_INT`によって残り576サンプルの積算信号量をするため`IntQNow`はONになり初期化時点からスタンバイ状態にある。ペデスタル計算が終わった後、`DecidePed`がONになることで実際に残り576サンプルの信号量の足しあげが始まる。ここでの信号量の足しあげはペデスタル計算の時と同様で`CountClk`がクロックを数え、`CountCal`がサンプル数を数えていて、生の波高`RawWDXX`からペデスタル`pedestalXX`を引いたもの`WDXX`を2クロックおきに`sumQXX`として足しあげていく(`CountClk==1`の時に1クロック遅れて`WDXX`を足していく)。

576サンプルの足しあげが終わったら信号量足しあげのスタンバイを示す`IntQNow`をOFFにし、ビーム位置・幅の計算開始を示す`StartCal`をONにする。

```verilog
else if (DecidedPed & IntQNow) begin
  
  CountClk[1:0] <= CountClk[1:0] + 2'd1;
  if (CountClk[1:0]==2'd2) begin
    CountClk[1:0] <= 2'd1;
  end
        
  if (CountClk[1:0]==2'd2 & CountCal<=16'd575) begin
    CountCal[16:0] <= CountCal[16:0] + 15'd1;
  end

  //Substitute the pedestal subtracted wave form
  WD00[12:0] <= RawWD00[12:0] - pedestal00[12:0];
  WD01[12:0] <= RawWD01[12:0] - pedestal01[12:0];
  ...
  WD23[12:0] <= RawWD23[12:0] - pedestal23[12:0];

  if (CountClk[1:0]==2'd1 & CountCal<=16'd575) begin
    //Accumulate signal quantities
    //This sumQ = Previous sumQ + { 36bit 0s, 12bit wave form }
    sumQ00[47:0] <= sumQ00[47:0] + { {36{WD00[12]}}, WD00[11:0] };
    sumQ01[47:0] <= sumQ01[47:0] + { {36{WD01[12]}}, WD01[11:0] };
    ...
    sumQ23[47:0] <= sumQ23[47:0] + { {36{WD23[12]}}, WD23[11:0] };
  end

  //End of accumulated integration
  if (CountCal==16'd575) begin
    IntQNow  <= 1'b0;  //OFF flag for accumulation integration
    StartCal <= 1'b1;  //ON flag for the next calculation (position and width)
  end
end
```

![Untitled 4](https://user-images.githubusercontent.com/58967550/185022797-88463ba8-51fe-4638-ad25-c43fa197794c.png)
|:--|
| *`DecidedPed`が立ち上がるともともと初期化した時からONになってた`IntQNow`とのANDがONになり、これによって残り576サンプルを用いた積算信号量の計算が始まる。基本的にはペデスタル計算の時と同じように2クロックおきで波高を足しあげていくが、直前に計算したペデスタルを引いた波高を足しあげている点に違いがある。例えば今の場合0ch目のペデスタル`pedestal00`は2,034と計算されていて、`WD00`は(モニタリング用に導入された)`DelayedRawWD00`からこの2,034を引いた値になっていることがわかる。そして`sumQ00`は2クロックおきにこの`WD00`を足しあげて0→-1→-2と変化していることも確認できる。* |

ここで端のストリップほどundershootを起こしやすいことから積算した信号量は比較的小さい値を持つ傾向にあり、このような小さい積算信号量をもつストリップもビーム位置計算に用いると計算結果の精度が落ちることがわかっている。そこで「**積算値が1200よりも小さいストリップの積算信号量は使わない**」という選別を次に行なう。
</details>

<details>
<summary>4. Selection of Accumulated Signal Quantities</summary>

信号量の積算が終わるとビーム位置・幅計算の開始を示す`StartCal`が立ち上がる。Undershootを起こしやすい端のストリップを計算から除くため積算信号量の選別を行なうが、選別のスタンバイを示す信号`LongQstripNow`が初期化でONになっておりそこに合わせて`StartCal`がONになることで実際に選別を開始する。

`ChCounter`は各chを数えており、これに合わせて該当するchの選別を行なう(ただし実際は`ChCounter`の数字から-2したchを見ていることに注意)。各chの積算信号量`sumQXX`が正かつ1200より大きい場合に`UseThisQstrip`をONにする。

選別の結果を受けて
$Q_{\mathrm{ch}}>1200$となるchについて積算信号量`sumQXX`の値を改めて`Qstrip`として取り出し、同時にストリップ位置を`xstrip`として取得する。
$Q_{\mathrm{ch}}$, $x_{\mathrm{ch}}$の取り出しは選別とは別に`QstripNow`がスタンバイとなっていて、`StartCal`とのANDがONになることで始まる。`Qstrip`は`UseThisQstrip`の結果を参照しているため、そのタイミングは`UseThisQstrip`から1クロックだけ遅れている。24ch分の取り出しが終わったら
$Q_{\mathrm{ch}}$, $x_{\mathrm{ch}}$の取り出し終了を示す`QstripNow`をOFFにする。

`LongQstripNow`は後でこれをdelayさせたものを
$\sum Q_{\mathrm{ch}}$や
$Q_{\mathrm{ch}}x_{\mathrm{ch}}^2$などの計算のスタンバイを示す信号に使うが、`LongQstripNow`をOFFにするタイミングが早すぎると
$Q_{\mathrm{ch}}x_{\mathrm{ch}}^2$
の計算などで後半のchを計算できずに終わってしまう。実際後々の計算は1クロック以上delayさせた結果を用いたりするため`LongQstripNow`の立ち下がりには余裕を持たせて長めにとる必要がある。そこで`ChCounter`が100を数えるまで待ってから`LongQstripNow`をOFFにする。

```verilog
//Initialization
if (initADC_INT) begin
  ChCounter[7:0]   <=  8'd0;
  UseThisQstrip     <=  1'b0;
  LongQstripNow     <=  1'b1;
  ...
end
//Setting Qstrip and xstrip (after accumulated integration)
else if (StartCal & LongQstripNow) begin
  ChCounter[7:0]   <= ChCounter[7:0] + 8'd1;
  case(ChCounter[7:0])
    5'd0:  UseThisQstrip <= (sumQ00[47:0]>48'd1200 && (~sumQ00[47]));
    5'd1:  UseThisQstrip <= (sumQ01[47:0]>48'd1200 && (~sumQ01[47]));
    ...
    5'd23: UseThisQstrip <= (sumQ23[47:0]>48'd1200 && (~sumQ23[47]));
    default: UseThisQstrip <= 1'b0;
  endcase

  if (ChCounter[7:0]==8'd100) begin
    LongQstripNow <= 1'b0;
  end
end
```

```verilog
//Initialization
if (initADC_INT) begin
  Qstrip[47:0]      <= 48'd0;
  xstrip[15:0]      <= 16'd0;
  QstripNow         <=  1'b1;  //ON flag for setting Qstrip and xstrip
end
//Setting Qstrip and xstrip (after accumulated integration)
else if (StartCal & QstripNow) begin

  //Selection
  if (UseThisQstrip) begin
    case (ChCounter[7:0]-8'd1)
      5'd0:  Qstrip[47:0] <= sumQ00[47:0];
      5'd1:  Qstrip[47:0] <= sumQ01[47:0];
      ...
      5'd23: Qstrip[47:0] <= sumQ23[47:0];
      default: Qstrip[47:0] <= 48'd0;
    endcase
  end 
  else begin
    Qstrip[47:0] <= 48'd0;
  end

  //Set strip position
  case (ChCounter[7:0]-8'd1)
    5'd0:  xstrip[15:0] <= STRIP_POSITION[16*1-1 : 16*0];   //ch.0
    5'd1:  xstrip[15:0] <= STRIP_POSITION[16*2-1 : 16*1];   //ch.1
    ...
    5'd23: xstrip[15:0] <= STRIP_POSITION[16*24-1 : 16*23]; //ch.23
    default: xstrip[15:0] <= 16'd0;
  endcase

  if (ChCounter[7:0]-8'd1==8'd24) begin
    QstripNow <= 1'b0;  //OFF flag after setting Qstrip and xstrip
  end
end
```

![Untitled 5](https://user-images.githubusercontent.com/58967550/185023004-a60f2a3f-c36d-406c-b804-c6470ba11610.png)
|:--|
| *積算計算が終わると`LongQstripNow & StartCal`と`QstripNow & StartCal`がONになり、積算信号量の選別・`Qstrip`, `xstrip`の取り出しが始まる。`ChCounter`は各chを表すカウンタとしてインクリメントし、これと同期して求められた各chの積算信号量が1200より大きいかどうかの比較結果を`UseThisQstrip`に入れている(`ChCounter`の読みから-2したchを`UseThisQstrip`が判定していることに注意)。この結果を受けてもし1200より大きければその値を、そうでなければ0を`Qstrip`に入れる(この場合はch.10-13が1200より大きい値をとっている)。また`Qstrip`と同時に対応するストリップ位置を`xstrip`に入れる。* |

![Untitled 6](https://user-images.githubusercontent.com/58967550/185023116-0426bae7-8882-4808-b865-06524d6b51c8.png)
|:--|
| *`QstripNow`は`Qstrip`と`xstrip`の取り出しが24ch分終わったらOFFになる。* |

![Untitled 7](https://user-images.githubusercontent.com/58967550/185023180-90a5bf29-2395-4c61-aed1-7593b4d3391a.png)
|:--|
| *`LongQstripNow`は1クロックずつdelayさせたものを後々の計算で用いるが、後の計算で使う信号は1クロック以上delayさせたものもあるため、単に`LongQstripNow`を1クロックだけ遅延させたものを使うと後半のchを計算しきれない。そのため`LongQstripNow`を立ち下げるタイミングに余裕を持たせ`ChCounter`が100になるまで立ち下げを待つ。* |

また選別と並行して`StartCal`が立ち上がると`StartSum`も1クロック遅れて立ち上がり、これにより選別された積算信号量をch間で足し上げ、ビーム位置計算(加重平均)における分母
$\sum Q_{\mathrm{ch}}$の計算が次に進められる。
</details>

<details>
<summary>5. Integration of Accumulated Singal Quantities for 24 Channels</summary>

$Q_{\mathrm{ch}}$の選別と並行してビーム位置を計算するために
$\sum Q_{\mathrm{ch}}$の計算を進めていく。足しあげのスタンバイを示す`SumStandby`は初期化でONになり、そこに計算開始を示す`StartSum`がONになることで実際に足しあげが始まる。`StartSum`はビーム位置計算開始を表す`StartCal`に1クロック遅れて同期しており、`SumStandy`の立ち下がりは`LongQstripNow`の立ち下がりに1クロック遅れて同期している。

StartSumがONになってから各chの信号量`Qstrip`を1クロック遅れて追いかける形で`SumQstrip`として足しあげていく。

```verilog
//Initialization
if (initADC_INT) begin
  ...
  StartSum          <=  1'b0;
  ...
end
//Setting Qstrip and xstrip (after accumulated integration)
else if (StartCal & LongQstripNow) begin
  ...
  StartSum          <= StartCal;       //ON flag for taking summation
  ...
end

//====== Sigma Qstrip ======
//Initialization
if (initADC_INT) begin
  SumQstrip[63:0]     <= 64'd0;
  SumStandby          <=  1'b1;  //ON flag for taking summation
  ...
  beamintensity       <=  1'b0;
  xstripcopy[15:0]    <= 16'd0;
end
//Summation
else if (StartSum) begin
  //Format: SumQstrip = Previous SumQstrip + { 16bit 0s, 48bit Qstrip}
  SumQstrip[63:0]  <= SumQstrip[63:0] + { {16{Qstrip[47]}}, Qstrip[47:0] };
  xstripcopy[15:0] <= xstrip[15:0];

  SumStandby       <= LongQstripNow;
  ...
end

//Check SumQstrip > 0 or not
if (StartSum && (~SumStandby)) begin
  beamintensity <= ( (SumQstrip[63:0]>64'd0) ? 1'b1 : 1'b0 );
end
```
![Untitled 8](https://user-images.githubusercontent.com/58967550/185023255-7c8009a8-6b7d-4b7a-acc0-d032ca726ecd.png)
|:--|
| *選別された`Qstrip`を1クロック遅れて追いかけながら`SumQstrip`として足し上げていく。この場合は実質ch.10-13までの7,631+32,652+30,071+2,391を足し上げて`SumQstrip`は72,745を出力している。* |

これでビーム位置計算の分母ができたが、分子
$Q_{\mathrm{ch}}x_{\mathrm{ch}}$の計算はXilinxが用意している掛け算器`multiplier0`を用いて行なわれる。

実際この計算は各chの積算信号量`Qstrip`とストリップ位置`xstrip`を掛け算することから始まるが、そのタイミングは`SumQstrip`の計算と同じで掛け算器は`SumStandby & StartSum`がONになっている間動作する。したがって`SumQstrip`の動きと同じく`Qstrip`, `xstrip`から1クロック遅れて追いかけながらそれらを掛け算していく。

また
$Q_{\mathrm{ch}}x_{\mathrm{ch}}$の計算で用いている掛け算器はファームウェア全体のタイミング設計のためにパイプラインレジスタを5つ入れているため、結果を5クロック分遅延して出力される仕様になっている。ビーム位置は
$\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}$を
$\sum Q_{\mathrm{ch}}$で割ることで求められるが、
$\sum Q_{\mathrm{ch}}$を掛け算器の遅延に揃えるため`SumQstrip`→`SumQstrip_1st`→`SumQstrip_2nd`→`SumQstrip_3rd`→`SumQstrip_4th`と4クロック分遅延させる。

```verilog
//====== xstrip*Qstrip ======
wire [63:0] Qstrip_x_xstrip;

//Format: A*B = P
mult_gen_0 multiplier_0 (
  .CLK(SYSCLK),               //Clock (Calculate according to this timing)
  .A(xstrip[15:0]),           //A
  .B(Qstrip[47:0]),           //B
  .CE(SumStandby & StartSum), //Enable (Valid during the same interval as summation)
  .P(Qstrip_x_xstrip[63:0])   //result output
);
```

```verilog
//Four times delay SumQstrip and xstripcopy in order to align the timing with Qstrip_x_xstrip
//1st delay
reg [63:0] SumQstrip_1st;
reg [15:0] xstripcopy_1st;
always@(posedge SYSCLK) begin
  if (initADC_INT) begin
    SumQstrip_1st[63:0]  <= 64'd0;
    xstripcopy_1st[15:0] <= 16'd0;
  end
  else if (StartSum) begin
    SumQstrip_1st[63:0]  <= SumQstrip[63:0];
    xstripcopy_1st[15:0] <= xstripcopy[15:0];
  end
end
//2nd delay
reg [63:0] SumQstrip_2nd;
reg [15:0] xstripcopy_2nd;
always@(posedge SYSCLK) begin
  if (initADC_INT) begin
    SumQstrip_2nd[63:0]  <= 64'd0;
    xstripcopy_2nd[15:0] <= 16'd0;
  end
  else if (StartSum) begin
    SumQstrip_2nd[63:0]  <= SumQstrip_1st[63:0];
    xstripcopy_2nd[15:0] <= xstripcopy_1st[15:0];
  end
end
//3rd delay
reg [63:0] SumQstrip_3rd;
reg [15:0] xstripcopy_3rd;
always@(posedge SYSCLK) begin
  if (initADC_INT) begin
    SumQstrip_3rd[63:0]  <= 64'd0;
    xstripcopy_3rd[15:0] <= 16'd0;
  end
  else if (StartSum) begin
    SumQstrip_3rd[63:0]  <= SumQstrip_2nd[63:0];
    xstripcopy_3rd[15:0] <= xstripcopy_2nd[15:0];
  end
end
//4th delay (the timing delay match with Qstrip_x_xstrip)
//Use them for beam position calculation
reg [63:0] SumQstrip_4th;
reg [15:0] xstripcopy_4th;
always@(posedge SYSCLK) begin
  if (initADC_INT) begin
    SumQstrip_4th[63:0]  <= 64'd0;
    xstripcopy_4th[15:0] <= 16'd0;
  end
  else if (StartSum) begin
    SumQstrip_4th[63:0]  <= SumQstrip_3rd[63:0];
    xstripcopy_4th[15:0] <= xstripcopy_3rd[15:0];
  end
end
```
![Untitled 9](https://user-images.githubusercontent.com/58967550/185024492-64784bb6-2ff2-4333-a2d7-ca62522a6fff.png)
|:--|
| *`SumStandby & StartSum`がONになっている間`Qstrip`と`xstrip`を1クロック遅れて追いかけながら`Qstrip_x_xstrip`を計算していく。また`Qstrip_x_xstrip`の結果は該当のchの`Qstrip`と`xstrip`から5クロック目に出力される(例えば7,831 × (-632) = -4,822,792)。この理由のために`SumQstrip`の結果の出力は`Qstrip_x_xstrip`と4クロック分ズレているため4クロックdelayさせた`SumQstrip_4th`をビーム位置計算に用いる。* |

$\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}$の計算を次に進めるが、この計算のスタンバイを示す信号は`WeightSumStandby`でこれと合わせて`StartWeightSum`が立ち上がることで`SumQstrip_x_xstrip`の計算が始まる。`StartWeightSum`は`StartSum`に1クロック遅れて同期しており、`WeightSumStandby`は`SumStandby`に1クロック遅れて立ち下がる。

```verilog
//====== Sigma xstrip*Qstrip ======
reg [63:0] SumQstrip_x_xstrip; //Summed Qstrip_x_xstrip

always@(posedge SYSCLK) begin
  //Initialization
  if (initADC_INT) begin
    SumQstrip_x_xstrip[63:0] <= 64'd0;
  end
  //x_strip_x_Qstrip
  else if (WeightSumStandby & StartWeightSum) begin
    SumQstrip_x_xstrip[63:0] <= SumQstrip_x_xstrip[63:0] + Qstrip_x_xstrip[63:0];
  end
end
```
![Untitled 10](https://user-images.githubusercontent.com/58967550/185025779-79bf854b-3ac2-4aca-aa46-bd619e4f138d.png)
|:--|
| *`WeightSumStandby & StartWeightSum`がONになると`Qstrip_x_xstrip`を1クロック遅れて追いかけながら`SumQstrip_x_xstrip`として足しあげていく。この場合ch.10-13の-4,822,792 - 5,942,664 + 8,028,957 + 1,714,347を足しあげて`SumQstrip_x_xstrip`は-1,022,152を出力している。* |
</details>

<details>
<summary>6. Caluculation of Beam Position $X$ </summary>

ビーム位置は加重平均

$$
X[\mathrm{mm}]=\frac{ \sum Q_{\mathrm{ch}}x_{\mathrm{ch}} }{ \sum Q_{\mathrm{ch}} }
$$

で計算する。そのためにこれまで分子と分母をそれぞれ計算してきたが、最後にこれを割り算する。割り算器dividerは`StartDivider`の立ち上がりをきっかけに動作する。この`StartDivider`はまず`SumQstrip_x_xstrip`の計算中を示す`WeightSumStandby`が立ち下がった後FDにより2クロック後に`eavr`が立ち上がるが、`(~eavr) & (~WeightSumStanby)`の形で値を渡すことによってスパイク状の信号として振る舞う。そのため形としては

1. `WeightSumStandby`が立ち下がる
2. まだこの段階では`eavr`はOFFになっていて、このとき`StartDivider`はONになる
3. 次のクロックの立ち上がりで`eavr`はFDにより立ち上がり、`StartDivider`はOFFになる

となる。実際には何段階かにわけて最終的な割り算の値を商と剰余にわけて出力する。

```verilog
//====== Beam Position X = (Sigma xstrip*Qstrip) / (Sigma Qstrip) ======
wire StartDivider;
wire eavr;
wire EndDivider;
wire [63:0] BeamPosQ;
wire [63:0] BeamPosR;

//Start divider after calculation of SumQstrip_x_xstrip
//(Interval is specified by WeightSumStandby)
FD RST_FD1 (.D(~WeightSumStandby), .C(SYSCLK), .Q(eavr));
assign StartDivider = (~eavr) & (~WeightSumStandby);

//Format: B/A = { BeamPosQ(Quotient), BeamPosR(Remainder) }
divider CalBeamPosition (
  .aclk(SYSCLK),                                           //System clock
  .s_axis_divisor_tvalid(StartDivider),                    //Start flag for denominator
  .s_axis_divisor_tdata(SumQstrip_4th[63:0]),              //Denominator A
  .s_axis_dividend_tvalid(StartDivider),                   //Start flag for numerator
  .s_axis_dividend_tdata(SumQstrip_x_xstrip[63:0]),        //Numerator B
  .m_axis_dout_tvalid(EndDivider),                         //End flag of calculation
  .m_axis_dout_tdata( { BeamPosQ[63:0], BeamPosR[63:0] } ) //result output
);
```
![Untitled 11](https://user-images.githubusercontent.com/58967550/185026155-dbcba69f-6f38-4ff4-8621-b21134d24c1d.png)
|:--|
| *`SumStandby & StartSum`がONの間`SumQstrip`の計算が行なわれ、それが終わると`SumStandby`はOFFになる。`SumQstrip_x_xstrip`の計算が終わると`WeightSumStandby`はOFFになり、その後1クロック飛ばして`eavr`が立ち上がることで位置計算のための割り算開始を示す`StartDivider`はスパイク状の信号になる。その後何段階かに分けて割り算が行なわれ、最終的な結果にたどり着くと`EndDivider`が立ち上がる。今の場合`SumQstrip`が72,745、`SumQstrip_x_xstrip`が-1,022,152となっていてこれを割り算した位置の結果`BeamPosQ`は-14と出力されている。* |

割り算が終わると`EndDivider`という信号が立ち上がり、ビーム位置計算が終わる。この結果を用いて次はビーム幅計算を行なうが、ビーム幅は直前で計算したビーム位置を
$X$として

$$
\sigma_{X}[\mathrm{mm}]=\sqrt{ \frac{\sum Q_{\mathrm{ch}}\left(x_{\mathrm{ch}}-X\right)^2}{\sum Q_{\mathrm{ch}}} } = \sqrt{\left|\frac{\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}^2}{\sum Q_{\mathrm{ch}}}-X^2\right|}
$$

で計算される(
$X$周りのRMSを計算している)。実際のFWでは最右の表式で計算を実装している。これを計算するためにビーム位置の2乗などを次に計算していく。
</details>

<details>
<summary>7. Get $\sum_{\mathrm{ch}}Q_{\mathrm{ch}}x_{\mathrm{ch}}^2$ for Beam Width Calculation</summary>

$\sum_{\mathrm{ch}}Q_{\mathrm{ch}}x_{\mathrm{ch}}$の計算(5. Integration of Accumulated Singal Quantities for 24 Channels)で見たように
$Q_{\mathrm{ch}}x_{\mathrm{ch}}$(`Qstrip_x_xstrip`)の計算は`SumStandby & StartSum`がONになっている間行なわれる。これをコピーし、もう一個chが同期した
$x_{\mathrm{ch}}$をかけてあげることで
$Q_{\mathrm{ch}}x_{\mathrm{ch}}^2$を計算することができる。

そこで`SumStandby & StartSum`から1クロック遅れた`WeightSumStandby & StartWeightSum`がONになっている間に計算した
$Q_{\mathrm{ch}}x_{\mathrm{ch}}$(`Qstrip_x_xstrip`)を`Delayed_Qstrip_x_xstrip`としてコピーしておく。

ここにもう一個(ちゃんとchが同期した)ストリップ位置を掛けることで
$Q_{\mathrm{ch}}x_{\mathrm{ch}}^2$を得ることができるが、そのために`StartSum`($\sum_{\mathrm{ch}}Q_{\mathrm{ch}}$の計算中を示すフラグ)がONになっている間にストリップ位置`xstrip`をコピーしておく。しかし
$\sum_{\mathrm{ch}}Q_{\mathrm{ch}}x_{\mathrm{ch}}$の計算(5. Integration of Accumulated Singal Quantities for 24 Channels)で説明したように、`Qstrip_x_xstrip`はDSPのパイプラインステージを5に設定しているため結果の出力に5クロックだけ遅延が生じている。これによって`xstrip`のコピーには1クロックだけ遅らせただけでは`Qstrip_x_xstrip`と同じchを見ることができず、計5クロック遅らせたもの(`xstripcopy_4th`)を使うべきである([ファームウェアの該当箇所](https://github.com/316higgs/PAPILLON_FW/blob/6787119781806ddae3bab32262212cd09f867e72/PAPILLON_v20220812/PAPILLON_v20220812.srcs/sources_1/imports/sources_1/imports/sources_1/new/ADC_INT.v#L935-L988))。結果として`xstripcopy_4th`と`Qstrip_x_xstrip`が同じchを見ていて、
$Q_{\mathrm{ch}}x_{\mathrm{ch}}^2$を計算するためにそれぞれ1クロックずつdelayさせた`Delayed_xstrip`と`Delayed_Qstrip_x_xstrip`を計算に用いる。

```verilog
//====== xstrip*xstrip*Qstrip ======
wire [79:0] xstrip2_x_Qstrip;        //xstrip_x_xstrip_x_Qstrip for width calculation
reg [63:0] Delayed_Qstrip_x_xstrip;
reg [15:0] Delayed_xstrip;           //xstrip -> xstripcopy -> Delayed_xstrip

//Use delayed signals for calculation
//(IPs themselves should not be connected directly)
always@(posedge SYSCLK) begin

  //Initialization
  if (initADC_INT) begin
    Delayed_Qstrip_x_xstrip[63:0] <= 64'd0;
    Delayed_xstrip[15:0]          <= 16'd0;
  end
  //Delay
  else if (WeightSumStandby & StartWeightSum) begin
    Delayed_Qstrip_x_xstrip[63:0] <= Qstrip_x_xstrip[63:0];
    Delayed_xstrip[15:0]          <= xstripcopy_4th[15:0];  //use four times delayed xstripcopy due to pipeline latency
  end
end
```
![Untitled 12](https://user-images.githubusercontent.com/58967550/185027164-5d7000fd-5f30-47e0-897c-76c190a1f97e.png)
|:--|
| *`xstrip`→`xstripcopy`→`xstripcopy_1st`→`xstripcopy_2nd`→`xstripcopy_3rd`→`xstripcopy_4th`と計5クロック分遅延させた`xstripcopy_4th`が`Qstrip_x_xstrip`と同じchを見ている。
また`xstrip2_x_Qstrip`を計算するためにそれぞれを1クロック遅らせた`Delayed_xstrip`と`Delayed_Qstrip_x_xstrip`が同じchを見ており、これらを計算に用いる。* |

ここから掛け算器を用いて
$Q_{\mathrm{ch}}x_{\mathrm{ch}}^2$を計算するが、そのタイミングは掛け算のスタンバイを示す`DelayedStandby`と、`StartWeightSum`から1クロック遅れて立ち上がる`StartDelay`が共にONになる時に掛け算を始め、結果を`xstrip2_x_Qstrip`として出力する。またここでもファームウェア全体のタイミング設計のために掛け算器のパイプラインレジスタを6つ入れているため該当のchから6クロック遅れて結果が出力される。

```verilog
//Format: A*B = P
//Pipeline stage: 6 (2022.7.26)
mult_gen_1 multiplier_1 (
  .CLK(SYSCLK),                       //Clock (Calculate according to this timing)
  .A(Delayed_Qstrip_x_xstrip[63:0]),  //A
  .B(Delayed_xstrip[15:0]),           //B
  .CE(DelayedStandby & StartDelay),   //Enable (Valid during the same interval as weighted summation)
  .P(xstrip2_x_Qstrip[79:0])          //result output
);
```
![Untitled 13](https://user-images.githubusercontent.com/58967550/185027437-44904ab3-045a-40f1-b633-7d6b1319adf7.png)
|:--|
| *`StartWeightSum`から1クロック遅れて`DelayedStandby & StartDelay`がONになると掛け算が始まる。ここでの乗算器はパイプラインステージを6に設定しているためカーソル位置で示すch.10の掛け算の結果はそこから6クロック分遅延して出力されている(ch.10だと-4,822,792 × (-632) = 3,048,004,544)。* |

ここから計算された
$Q_{\mathrm{ch}}x_{\mathrm{ch}}^2$(`xstrip2_x_Qstrip`)を足しあげていくが、それは足しあげのスタンバイを示す`StartSquareWeight`と`StartDelay`から1クロック遅れて立ち上がる`StartSquareWeight`とが共にONになる間で行なう。`xstrip2_x_Qstrip`の値を1クロック遅れで追いかけながら足していき、その結果は`Sumxstrip2_x_Qstrip`に出力されていく。

```verilog
//====== Sigma xstrip*xstrip*Qstrip ======
reg [79:0] Sumxstrip2_x_Qstrip;

always@(posedge SYSCLK) begin
  //Initialization
  if (initADC_INT) begin
    Sumxstrip2_x_Qstrip[79:0] <= 80'd0;
  end
  //xstrip_x_xstrip_x_Qstrip
  else if(SquareWeightStandby & StartSquareWeight) begin
    Sumxstrip2_x_Qstrip[79:0] <= Sumxstrip2_x_Qstrip[79:0] + xstrip2_x_Qstrip[79:0];
  end
end
```
![Untitled 14](https://user-images.githubusercontent.com/58967550/185027532-a06eb69c-7cb9-4e3e-8e81-21b246cc1d74.png)
|:--|
| *`SquareWeightStandby & StartSquareWeight`がONになっている間`xstrip2_x_Qstrip`を足しあげていく。
ここではch.10-13の3,048,004,544 + 1,081,564,848 + 2,143,731,519 + 1,229,186,799 = 7,502,487,710が`Sumxstrip2_x_Qstrip`として出力されている。* |
</details>

<details>
<summary>8. Get $\sum_{\mathrm{ch}}Q_{\mathrm{ch}}x_{\mathrm{ch}}^2 / \sum_{\mathrm{ch}}Q_{\mathrm{ch}}$ for Beam Width Calculation</summary>

次に得られた`Sumxstrip2_x_Qstrip`と`SumQstrip`を割り算することで幅計算のルートの中にある
$\sum_{\mathrm{ch}}Q_{\mathrm{ch}}x_{\mathrm{ch}}^2 / \sum_{\mathrm{ch}}Q_{\mathrm{ch}}$を計算していく。
$\sum_{\mathrm{ch}}Q_{\mathrm{ch}}x_{\mathrm{ch}}^2$の計算が終わって`SquareWeightStandby`がOFFになると1クロック空けて`erms`が立ち上がり、それによって割り算の開始を示すスパイク上の信号`StartDivider2`を作ることができる。この信号をきっかけに割り算を行ない、その結果と剰余を`PartBeamWidQ`、`PartBeamWidR`にそれぞれ出力する。

```verilog
//====== (Sigma xstrip*xstrip*Qstrip) / (Sigma Qstrip) ======
wire        erms;
wire        StartDivider2;
wire        EndDivider2;
wire [63:0] PartBeamWidQ;
wire [63:0] PartBeamWidR;

FD RST_FD3 (.D(~SquareWeightStandby), .C(SYSCLK), .Q(erms));
assign StartDivider2 = (~erms) & (~SquareWeightStandby);

//Format: B/A = { PartBeamWidQ(Quotient), PartBeamWidR(Remainder) }
divider CalPartBeamWidth(
  .aclk(SYSCLK),                                      //System clock
  .s_axis_divisor_tvalid(StartDivider2),              //Start flag for denominator
  .s_axis_divisor_tdata(SumQstrip[63:0]),             //Denominator A
  .s_axis_dividend_tvalid(StartDivider2),             //Start flag for numerator
  .s_axis_dividend_tdata(Sumxstrip2_x_Qstrip[63:0]),  //Numerator B
  .m_axis_dout_tvalid(EndDivider2),                   //End flag of calculation
  .m_axis_dout_tdata( { PartBeamWidQ[63:0], PartBeamWidR[63:0] } ) //result output
);
```

![Untitled 15](https://user-images.githubusercontent.com/58967550/185027758-0a30f4c1-aeda-4174-889a-b85e08e7d94b.png)
|:--|
| *`Sumxstrip2_x_xQstrip`の計算が終わって`SquareWeightStandby`がOFFになると1クロック空けて`erms`が立ち上がる。これによって`StartDivider2`はスパイク上の信号となり、これが割り算を開始する合図の信号となる。ここでは7,502,487,710 / 72,745の商103,134が正しく出力されている。また、dividerによる割り算が終わると`EndDivider2`が立ち上がる。* |

これで
$\sum_{\mathrm{ch}}Q_{\mathrm{ch}}x_{\mathrm{ch}}^2 / \sum_{\mathrm{ch}}Q_{\mathrm{ch}}$の計算ができたが、幅を計算するためには位置計算の結果の2乗
$X^2$が必要になるため次にこれを計算する。
</details>

<details>
<summary>9. Squared Beam Position $X^2$ for Beam Width Calculation</summary>

ビーム位置のための割り算が終わり`EndDivider`が立ち上がると次にビーム位置の2乗
$X^2$を計算するために`StartDelayPos`が立ち上がる。実際には位置計算のための割り算が始まってから立ち上がる`eavr`と、割り算が終わったことを示す`EndDivider`を使って以下のように`StartDelayPos`を立ち上げる：

```verilog
//Delay flag design
always@(posedge SYSCLK) begin
  //Initialization
  if (initADC_INT) begin
    DelayPosStandby <= 1'b1;
    StartDelayPos   <= 1'b0;
  end
  //Delay flag
  else if (eavr & (~EndDivider)) begin
    StartDelayPos <= 1'b1;
  end
  //OFF DelayPosStandby
  else if (eavr & EndDivider) begin
    DelayPosStandby <= 1'b0;
  end
end
```

`DelayPosStandby & StartDelayPos`がONになるとまずは計算したビーム位置の結果を`Delayed_BeamPos`として取り出してくる。その後にこの`Delayed_BeamPos`を使ってビーム位置の2乗
$X^2$を計算する。ここで2乗を計算する時はIPの掛け算器を使っていて、`DelayPosStandby & StartDelayPos`がONになることで動作が始まる。2乗の値は`BeamPosSquare`として得られる。

```verilog
always@(posedge SYSCLK) begin

  //Initialization
  if (initADC_INT) begin
    Delayed_BeamPos[63:0] <= 64'd0;
  end
  //Delay BeamPosQ->DelayBeamPosQ
  else if (DelayPosStandby & DelayPosStandby) begin
    Delayed_BeamPos[63:0] <= BeamPosQ[63:0];
  end
end

//Format: A*B = P
mult_gen_2 SquareBeamPosition (
  .CLK(SYSCLK),                         //Clock (Calculate according to this timing)
  .A(Delayed_BeamPos[15:0]),            //A
  .B(Delayed_BeamPos[15:0]),            //B
  .CE(DelayPosStandby & StartDelayPos), //Enable (Valid during the same interval as weighted summation)
  .P(BeamPosSquare[31:0])               //result output
);
```
![Untitled 16](https://user-images.githubusercontent.com/58967550/185027983-704c7878-8490-4b5a-ba15-4e838d6cd48b.png)
|:--|
| *`SumQstrip_x_xstrip`の計算が終わると`WeightSumStandby`はOFFになり、その後1クロック飛ばして`eavr`が立ち上がるが、`eavr & (~EndDivider)`がONになると1クロック後に`StartDelayPos`が立ち上がる。
また位置計算のための割り算が終わると`EndDivider`が立ち上がり、それによって`DelayPosStandby`はOFFになる。`DelayPosStandby & StartDelayPos`がONになるとビーム位置の2乗`BeamPosSquare`の計算を行なう。ここでは最終的なビーム位置の計算結果は-14で、それが得られた後に計算された2乗の値`BeamPosSquare`は(-14)×(-14) = 196と正しく計算されている。* |

これで幅計算のための準備ができたので次からビーム幅の計算に移る。
</details>

<details>
<summary>10. Calculation of Beam Width $\sigma_{X}$</summary>

ビーム幅は

$$
\sigma_{X}[\mathrm{mm}]=\sqrt{ \frac{\sum Q_{\mathrm{ch}}\left(x_{\mathrm{ch}}-X\right)^2}{\sum Q_{\mathrm{ch}}} } = \sqrt{\left|\frac{\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}^2}{\sum Q_{\mathrm{ch}}}-X^2\right|}
$$

で定義されるが、まずはルートの中を計算する。基本的には8.と9.で得られた
$\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}^2 / \sum Q_{\mathrm{ch}}$と
$X^2$を引くだけだが、ルートの中身は正でなければいけないため、その絶対値をとるようにする。

最初に
$X^2-\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}^2/\sum Q_{\mathrm{ch}}$の計算をし、その結果を`BeamWidSquare`として出力する。その結果が正なのか負なのかは先頭のbit`BeamWidSquare[47]`が0か1かで判断でき、もし正であればそれをそのまま`UnsignedBeamWidSquare`に入れ、もし負であればその絶対値を取った値を同じく`UnsignedBeamWidSquare`に入れる。

```verilog
//====== Squared Beam Width sigma*sigma ======
wire [47:0] BeamWidSquare;
assign BeamWidSquare[47:0] = PartBeamWidQ[47:0] - BeamPosSquare[31:0];

//====== Sign check of squared beam width ======

//Unsigned squared beam width
//If BeamWidSquare is positive...
if (BeamWidSquare[47]==1'b0) begin
  UnsignedBeamWidSquare[47:0] <= BeamWidSquare[47:0];
  StartSQRT <= EndDivider2;  //ON after getting unsigned squared beam width
end
//If BeamWidSquare is negative...
else if (BeamWidSquare[47]==1'b1) begin
  UnsignedBeamWidSquare[47:0] <= 48'd0 - BeamWidSquare[47:0];
  StartSQRT <= EndDivider2;  //ON after getting unsigned squared beam width
end
```
![Untitled 17](https://user-images.githubusercontent.com/58967550/185028477-cb242d43-307d-451e-9474-619c8eaf6235.png)
|:--|
| *ここでは`PartBeamWidQ`が103,134、`BeamPosSquare`は196なのでそれを引くと103,134 - 196 = 102,938となる。結果は正なのでこの値をそのまま`UnsignedBeamWidSquare`に入れている。* |

このようにして得られた`UnsignedBeamWidSquare`のルートをとってあげればそれが幅計算の結果になるが、ルートを取る計算はXilinxが用意しているIPで実装する。`StartSQRT`の立ち上がりでルートをとるが、これは`BeamWidSquare`の符号チェックをした段階で`EndDivider2`を参照しONになる。ルートをとった結果は`BeamWid`に出力され、これがビーム幅の計算結果となる。ルートを取り終えたら`EndSQRT`が立ち上がる。

```verilog
//====== Beam Width sigmaX = sqrt( X*X - (Sigma xstrip*xstrip*Qstrip)/(Sigma Qstrip) ) ======
wire [31:0] BeamWid;
wire EndSQRT;

//Format: sqrt(A)
cordic_0 CalBeamWidth(
  .aclk(SYSCLK),                                        //System clock
  .s_axis_cartesian_tvalid(StartSQRT),                  //Enable
  .s_axis_cartesian_tdata(UnsignedBeamWidSquare[47:0]), //Input A
  .m_axis_dout_tvalid(EndSQRT),                         //End flag
  .m_axis_dout_tdata(BeamWid[31:0])                     //result output
);
```
![Untitled 18](https://user-images.githubusercontent.com/58967550/185028775-74506c53-6efa-44a3-95fd-1e6e9ba91156.png)
|:--|
| *今の場合`UnsignedBeamWidSquare`は102,938であるが、これのルートをとった320が`BeamWid`に出力されている。* |

これでビーム位置と幅の計算を終えることができ、最後にその結果をもとにインターロック発報の可否を判断する。
</details>

<details>
<summary>11. Interlock</summary>

### Interlock with Beam Postion Calculation Results

位置の計算結果が閾値の上限`UpperThreshold`と下限`LowerThreshold`の間に入っていれば安全な状態であり、どちらかを超えた時にインターロックをかけるという条件でインターロック発報を行なうことにする。この条件は閾値の上限
$P_{\mathrm{max}}$と下限
$P_{\mathrm{min}}$について位置の計算結果$P$が

- $P>P_{\mathrm{max}},\  P>P_{\mathrm{min}}\Rightarrow P_{\mathrm{max}} - P>0,\ P_{\mathrm{min}} - P>0$    (上限を超えた場合)
- $P\lt P_{\mathrm{max}},\  P\lt P_{\mathrm{min}}\Rightarrow P_{\mathrm{max}} - P\lt 0,\ P_{\mathrm{min}} - P\lt 0$    (下限を超えた場合)

を満たした時にインターロックを発報するということになり、結果として
$P_{\mathrm{max}} - P$と$P_{\mathrm{min}} - P$を計算して両方が正または負の時がインターロックを発報すべき場合ということになる。

そこでまずは幅計算のためのルート処理が終わった後に立ち上がる`EndSQRT`を見て計算結果と閾値を比較するフラグ`CompareNow`がまだ立ち上がっていなければ計算で出てきた結果を`status_BeamPos`として取り出す。その後に`CompareNow`を立ち上げ、その後に記録しておいた計算結果と閾値から
$P_{\mathrm{max}} - P$を`UpperDiffBeamPos`、$P_{\mathrm{min}} - P$を`LowerDiffBeamPos`として計算する。

```verilog
//If beam width calculation was finished, and CompareNow is not ON yet...
else if (EndSQRT & !CompareNow) begin

  //Record the calculated results
  status_BeamPos[15:0] <= BeamPosQ[15:0] + Offset[15:0];
  status_BeamWid[23:0] <= BeamWid[23:0];

  EndCal     <= 1'b1;
  CompareNow <= 1'b1;
end

//If CompareNow is already ON...
else if (CompareNow) begin
  StartInterlock <= 1'b1;
  CompareNow     <= 1'b0;

  //The difference between the result and the threshold
  UpperDiffBeamPos[15:0] <= UpperThreshold[15:0] - status_BeamPos[15:0]; //Pmax - P
  LowerDiffBeamPos[15:0] <= LowerThreshold[15:0] - status_BeamPos[15:0]; //Pmin - P

  //The difference between the beam width result and the threshold
  DiffBeamWid[23:0] <= WidthThreshold[23:0] - status_BeamWid[23:0]; //Wmin - W
end
```

計算された`UpperDiffBeamPos`と`LowerDiffBeamPos`の符号が正なのか負なのかを最上位bitから判断し、上述の通り両方とも正あるいは負の場合にビーム位置によるインターロック信号`PosInterlock`がONになる([ファームウェアの該当箇所](https://github.com/316higgs/PAPILLON_FW/blob/6787119781806ddae3bab32262212cd09f867e72/PAPILLON_v20220812/PAPILLON_v20220812.srcs/sources_1/imports/sources_1/imports/sources_1/new/ADC_INT.v#L1261-L1295))。

![Untitled 19](https://user-images.githubusercontent.com/58967550/185030140-b41206f5-8740-4699-b3de-5b35265633be.png)
|:--|
| *ルート計算が終わり`EndSQRT`がONになると計算終了を示す`EndCal`が立ち上がると同時にインターロックの判断を始めるために`CompareNow`がONになる。この段階で計算結果を`status_BeamPos`として取り出しておく。CompareNowがONになった次のクロックで`StartInterlock`がONになり、`status_BeamPos`としてとっておいた位置計算の結果と閾値を比較してインターロック状態を決定する。今の場合`UpperDiffBeamPos`が正、`LowerDiffBeamPos`が負になっているため`PosInterlock`はOFFのままになっている。* |

### Interlock with Beam Width Calculation Results

幅の計算結果が閾値の下限`WidthThreshold`を上回っていれば安全な状態であり、この下限を下回った時にインターロックをかけるという条件でインターロック発報を行なうことにする。この条件は閾値
$W_{\mathrm{min}}$について幅の計算結果$W$が

- $W\lt W_{\mathrm{min}}\Rightarrow
W_{\mathrm{min}} - W>0$

を満たした時にインターロックを発報するということになり、結果として
$W_{\mathrm{min}} - W$を計算してこれが正の時がインターロックを発報すべき場合ということになる。

位置によるインターロックと同様にまずは計算結果を`status_BeamWid`として記録し、`CompareNow`の立ち上がりを見て計算結果と閾値から
$W_{\mathrm{min}} - W$を`DiffBeamWid`として計算する。

計算された`DiffBeamWid`の符号が正なのか負なのかを最上位bitから判断し、上述の通り正の場合にビーム幅によるインターロック信号`WidInterlock`がONになる([ファームウェアの該当箇所](https://github.com/316higgs/PAPILLON_FW/blob/v2022/PAPILLON_v20220812/PAPILLON_v20220812.srcs/sources_1/imports/sources_1/imports/sources_1/new/ADC_INT.v#L1261-L1295))。

![Untitled 20](https://user-images.githubusercontent.com/58967550/185030359-804b345f-af7f-4fa3-a92a-0118ce7875fe.png)
|:--|
| *`CompareNow`がONになると計算結果`BeamWid`と閾値`WidthThreshold`を比較するが、まずは`CompareNow`が立ち上がる前に計算結果`BeamWid`を`status_BeamWid`として取り出しておく。これを閾値と比較してインターロック状態を決定する。今の場合`DiffBeamWid`が負になっているため`WidInterlock`はOFFのままになっている。* |

最終的なインターロック信号`status_Interlock`は

- ビーム位置計算による`PosInterlock`
- ビーム幅計算による`WidInterlock`
- 外部からスクリプトで入力された`RegInterlock`
- 直前のインターロック状態`status_Interlock`

のどれか1つでもONになっていたらONにするという仕様になっている。

もしそもそも今見ているビームの信号量が十分少ない(`SumQstrip` < 0)とき信号`beamintensity`がOFFになり(`[beamintensity`の計算をしている箇所](https://www.notion.so/PAPILLON-FW-Beam-Position-Width-Calculator-8051c44c0fc542b19bcf3e3a67934f88))、この時には計算による判断は行なわず、`status_Interlock`は

- 外部からスクリプトで入力された`RegInterlock`
- 直前のインターロック状態`status_Interlock`

のORで判断される。

```verilog
//If SumQstrip > 0, judge the interlock status with the calculated results
if (StartInterlock && beamintensity) begin

  //Judge whether the interlock should be ON or not
  //---from beam position---
  //  If the result exceeds the upper limit(P > Pmax, P > Pmin), Pmax - P and Pmin - P should be negative.
  //  If the result exceeds the lower limit(P < Pmax, P < Pmin), Pmax - P and Pmin - P should be positive.
  //CalInterlock <= (~UpperDiffBeamPos[15] & ~LowerDiffBeamPos[15]) | (UpperDiffBeamPos[15] & LowerDiffBeamPos[15]);
  PosInterlock <= (~UpperDiffBeamPos[15] & ~LowerDiffBeamPos[15]) | (UpperDiffBeamPos[15] & LowerDiffBeamPos[15]);
        
  //---from beam width---
  //  If the result goes down the threshold(W < Wmin), Wmin - W should be positive
  WidInterlock <= ~DiffBeamWid[23];

  //Interlock signal from register
  RegInterlock <= REG_INTERLOCK[0];

  //Determine the interlock status
  //If either signal is ON, fire interlock
  status_Interlock <= (PosInterlock | WidInterlock | RegInterlock | status_Interlock);
end

//If SumQstrip < 0, do not use the calculated results, 
//and only refer the register interlock from UDP (force firing or not)
else if (StartInterlock && (~beamintensity)) begin
  status_BeamPos[15:0] <= 16'hFFFF;
  status_BeamWid[23:0] <= 24'hFFFF;
  RegInterlock         <= REG_INTERLOCK[0];
  status_Interlock     <= (RegInterlock | status_Interlock);
end
```

これでインターロックの判定が終わり、最終的なインターロック状態とビーム位置・幅の計算結果をADC_INT moduleのoutputとして出力させる。

```verilog
//Output the results; beam position, width, interlock status
assign BEAM_POSITION[15:0] = status_BeamPos[15:0];
assign BEAM_WIDTH[23:0]    = status_BeamWid[23:0];
assign INT_INTERLOCK       = status_Interlock;
```
![Untitled 21](https://user-images.githubusercontent.com/58967550/185030668-f4bd5312-08f2-4596-b7d3-06d37b8f0281.png)
|:--|
| *`CompareNow`がONになった次のクロックで`StartInterlock`がONになり、`beamintensity`がONの場合計算結果を用いたインターロックの判定を行なう。今の場合位置によるインターロック`PosInterlock`、幅による`WidInterlock`共にOFFで外部からのインターロック`RegInterlock`と直前のインターロック`status_Interlock`も共にOFFのため最終的なインターロックはOFFになる。
またインターロック状態とビーム位置・幅の計算結果を`INT_INTERLOCK`, `BEAM_POSITION`, `BEAM_WIDTH`に出力する。* |
</details>

<details>
<summary>12. Closing ADC_INT module</summary>

ビーム幅計算まで終えると`EndCal`が立ち上がり、ADC_INT moduleを閉じる時にビーム位置・幅計算の終了のタイミングを示すパルス`INT_END`を出力させる。このパルス`INT_END`は`EndCal`とこれを1クロック遅らせた`ec_sync`を用いて作られる。

またADC_INT内での計算が終了してADC_SiTCP_RAW moduleに以降の処理をさせるために計算が終了している状態であることを示す信号`INT_TAG`も出力させる。これは`ec_sync`をそのまま繋いでいる。

```verilog
//Close ADC_INT
wire ec_sync;
FD RST_FD6 (.D(EndCal), .C(SYSCLK), .Q(ec_sync));
assign INT_END = EndCal & (~ec_sync);
assign INT_TAG = ec_sync;
```

![Untitled 22](https://user-images.githubusercontent.com/58967550/185030744-4cdb906b-03ab-4d35-bdd9-88c3363fef99.png)
|:--|
| *計算が終わると`EndCal`が終わると1クロック遅れて`ec_sync`が立ち上がる。これを用いて計算終了のタイミングを示すパルス`INT_END`と計算終了状態を示す`INT_TAG`をADC_INT moduleのoutputとして吐き出させる。* |
</details>

# **I/O**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `SYSCLK` | input | システムクロック<br>動作周波数は160 MHz = 0.625 nsec |
| `sRST` | input | システムのリセットをする信号 |
| `WRITE_ENABLE` | input | データの書き込み中を示す信号<br>ADC_SiTCP_RAW moduleの中で波形データの書き込みが始まるとONになる |
| `DATA_LENGTH[15:0]` | input | 1イベントあたりのデータ長<br>デフォルトは640 sample = 0x240 |
| `WRITE_DATA[287:0]` | input | ADC_SiTCP_RAWから書き込まれた生の波形データ<br>12 bit × 24 ch = 288 bit分の値を格納している |
| `STRIP_POSITION[15:0]` | input | SSEMのストリップ位置<br>実際に入力している値としてはmm表示した数字を100倍した数字(小数点以下は切り捨て)を16進数表示にしたものになっている。<br>e.g. -51.329 mmの場合は-5132を16進数表示した0xEBF4を入れる |
| `THRESHOLD[15:0]` | input | ビーム位置に関する閾値<br>実際に入力している値はmm表示した数字を100倍した数字を16進数表示にしたものになっている。<br>e.g. 1.5 mmの場合は150を16進数表示した0x96を入れる |
| `THRESHOLD_WIDTH[23:0]` | input | ビーム幅に関する閾値<br>単位はTHRESHOLDと同様 |
| `OFFSET[15:0]` | input | ビーム位置に対するoffset<br>単位は`STRIP_POSITION`や`BEAM_POSITION`と同様 |
| `BEAM_POSITION[15:0]` | output | ビーム位置の計算結果<br>実際に出力している値はmm表示した数字を100倍した値 |
| `BEAM_WIDTH[23:0]` | output | ビーム幅の計算結果<br>実際に出力している値はmm表示した数字を100倍した値 |
| `INT_INTERLOCK` | output | インターロック信号<br>ONになることでインターロックが発報する |
| `INT_END` | output | ビーム位置・幅計算の終了タイミングを示すパルス状の信号 |
| `INT_TAG` | output | ビーム位置・幅計算の終了状態を示す |


# **Signals**

### Initialization etc
| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `initADC_INT` | reg | ADC_INT内の各信号を初期化する |
| `intwe` | wire | WRITE_ENABLEの値(データ書き出し状況)を保持する信号 |

### Physical Important Signals

**■Pedestal Calculation**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `CountClkPed[1:0]` | reg | ペデスタル計算をする上で1, 2をカウントするカウンタ<br>波形データは2クロックおきに1サンプル分の値を保持するので、`CountClkPed==1`のタイミングで信号量を足しあげていく。 |
| `CountCalPed[16:0]` | reg | ペデスタル計算をする上で64サンプル分を数えるカウンタ |
| `RawWDXX[12:0]` | reg | 生の波形データ (XX=00-23)<br>`WRITE_DATA`から値を入れる<br>2クロックあたり1サンプル分の値をもつ |
| `SumRawWDXX[47:0]` | reg | ペデスタル計算のための積算信号量 (XX=00-23) |
| `pedestalXX[12:0]` | reg | 各chのペデスタル (XX=00-23) |

**■Accumulation of Signal Quantities $Q_{\mathrm{ch}}$**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `CountClk[1:0]` | reg | $Q_{\mathrm{ch}}$を計算をする上で1, 2をカウントするカウンタ<br>波形データは2クロックおきに1サンプル分の値を保持するので、`CountClk==1`のタイミングで信号量を足しあげていく。 |
| `CountCal[16:0]` | reg | $Q_{\mathrm{ch}}$の計算をする上で576サンプル分を数えるカウンタ |
| `WDXX[12:0]` | reg | ペデスタルを引いた波形データ (XX=00-23)<br>2クロックあたり1サンプル分の値をもつ |
| `sumQXX[47:0]` | reg | ビーム位置・幅計算のための積算信号量 (XX=00-23)<br>実際には1200より大きいchのみを計算に用いる |

**■Selection of Signal Quantities**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `ChCounter[7:0]` | reg | $Q_{\mathrm{ch}}$, $x_{\mathrm{ch}}$をとりだすためのchを数えるカウンタ |
| `Qstrip[47:0]` | reg | 各chの積算信号量 $Q_{\mathrm{ch}}$ |
| `xstrip[15:0]` | reg | 各chのストリップ位置 $x_{\mathrm{ch}}$ |

**■Get the Total Accumulated Signal Quantity $\sum Q_{\mathrm{ch}}$**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `SumQstrip[7:0]` | reg | 各chの積算信号量を足しあげたもの $\sum Q_{\mathrm{ch}}$ |

**■Get $\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}$**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `SumQstrip_1st[63:0]` | reg | $\sum Q_{\mathrm{ch}}$を1クロック分遅延させたもの<br>$Q_{\mathrm{ch}}x_{\mathrm{ch}}$の計算結果は5クロック遅延して出力されるため、これに揃えるように $\sum Q_{\mathrm{ch}}$も4クロック遅延させる |
| `SumQstrip_2nd[63:0]` | reg | $\sum Q_{\mathrm{ch}}$を2クロック分遅延させたもの |
| `SumQstrip_3rd[63:0]` | reg | $\sum Q_{\mathrm{ch}}$を3クロック分遅延させたもの |
| `SumQstrip_4th[63:0]` | reg | $\sum Q_{\mathrm{ch}}$を4クロック分遅延させたもの |
| `Qstrip_x_xstrip[63:0]` | wire | $Q_{\mathrm{ch}}x_{\mathrm{ch}}$ |
| `SumQstrip_x_xstrip[63:0]` | reg | $\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}$ |

**■Get $Q_{\mathrm{ch}}x_{\mathrm{ch}}^2$**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `xstripcopy[15:0]` | reg | $x_{\mathrm{ch}}$を1クロック分遅延させたもの<br>$Q_{\mathrm{ch}}x_{\mathrm{ch}}$の計算結果は5クロック遅延して出力されるため、これと同じchを見ている $x_{\mathrm{ch}}$を作るために`xstrip`を計5クロック遅延させる |
| `xstripcopy_1st[15:0]` | reg | $x_{\mathrm{ch}}$を2クロック分遅延させたもの |
| `xstripcopy_2nd[15:0]` | reg | $x_{\mathrm{ch}}$を3クロック分遅延させたもの |
| `xstripcopy_3rd[15:0]` | reg | $x_{\mathrm{ch}}$を4クロック分遅延させたもの |
| `xstripcopy_4th[15:0]` | reg | $x_{\mathrm{ch}}$を5クロック分遅延させたもの |
| `Delayed_Qstrip_x_xstrip[63:0]` | reg | $Q_{\mathrm{ch}}x_{\mathrm{ch}}$を1クロック分遅延させたもの |
| `Delayed_xstrip[15:0]` | reg | `xstripcopy_4th`を1クロック分遅延させたもの<br>`Delayed_Qstrip_x_xstrip`と同じchを見ている |
| `xstrip2_x_Qstrip[79:0]` | wire | $Q_{\mathrm{ch}}x_{\mathrm{ch}}^2$ |

**■Get $\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}^2$**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `Sumxstrip2_x_Qstrip[79:0]` | reg | $\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}^2$ |

**■Get $\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}^2 / \sum Q_{\mathrm{ch}}$**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `PartBeamWidQ[63:0]` | reg | $\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}^2 / \sum Q_{\mathrm{ch}}$の商 |
| `PartBeamWidR[63:0]` | reg | $\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}^2 / \sum Q_{\mathrm{ch}}$の剰余 |

**■Calculation of Beam Position $X$**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `BeamPosQ[63:0]` | reg | ビーム位置計算 $X=\sum Q_{\mathrm{ch}}x_{\mathrm{ch}} / \sum Q_{\mathrm{ch}}$の商 |
| `BeamPosR[63:0]` | reg | ビーム位置計算 $X=\sum Q_{\mathrm{ch}}x_{\mathrm{ch}} / \sum Q_{\mathrm{ch}}$の剰余 |

**■Get the Squared Beam Position $X^2$**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `DelayedBeamPosQ[63:0]` | reg | ビーム位置の計算結果 $X$を1クロック遅延させたもの |
| `BeamPosSquare[31:0]` | wire | ビーム位置の2乗 $X^2$|

**■Get the Unsigned Squared Beam Width $\sigma_{X}^2$**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `BeamWidSquare[47:0]` | wire | ビーム幅の2乗 $\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}^2/\sum Q_{\mathrm{ch}}-X^2$ |
| `UnsignedBeamWidSquare[47:0]` | reg | ビーム幅の2乗の絶対値 $\vert\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}^2/\sum Q_{\mathrm{ch}}-X^2\vert$ |

**■Get the Beam Width $\sigma_{X}$**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `BeamWid[31:0]` | wire | ビーム幅計算の結果 $\sigma_{X}=\sqrt{\vert\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}^2/\sum Q_{\mathrm{ch}}-X^2\vert}$ |

**■Interlock**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `Offset[15:0]` | reg | ビーム位置のoffset<br>`OFFSET`の値を入れる |
| `status_BeamPos[15:0]` | reg | 閾値との比較のためにビーム位置計算結果を取り出したもの |
| `status_BeamWid[23:0]` | reg | 閾値との比較のためにビーム幅計算結果を取り出したもの |
| `UpperThreshold[15:0]` | reg | ビーム位置の閾値の上限 $P_{\mathrm{max}}$<br>`THRESHOLD`の値を入れる |
| `UpperDiffBeamPos[15:0]` | reg | ビーム位置の閾値の上限と計算結果の差 $P_{\mathrm{max}} - P$ |
| `LowerThreshold[15:0]` | reg | ビーム位置の閾値の下限 $P_{\mathrm{min}}$<br>`THRESHOLD`の値を負にしたものを入れる |
| `LowerDiffBeamPos[15:0]` | reg | ビーム位置の閾値の下限と計算結果の差 $P_{\mathrm{min}} - P$ |
| `WidthThreshold[23:0]` | reg | ビーム幅の閾値 $W_{\mathrm{min}}$<br>`THRESHOLD_WIDTH`の値を入れる |
| `DiffBeamWidth[23:0]` | reg | ビーム幅の閾値と計算結果の差 $W_{\mathrm{min}} - W$ |


### Flags

**■Pedestal Calculation**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `FinPedCal` | reg | ペデスタル計算のための信号量積算の終了を示す |
| `DecidedPed` | reg | ペデスタル計算の終了を示す |

**■Accumulation of Signal Quantities $Q_{\mathrm{ch}}$**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `IntQNow` | reg | 信号量積算のスタンバイを示す<br>ここに`DecidedPed`がONになることで実際に信号量の積算が始まる |
| `StartCal` | reg | 信号量の積算を終え、ビーム位置・幅計算の開始を示す |

**■Selection of Signal Quantities**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `LongQstripNow` | reg | $Q_{\mathrm{ch}}$の選別のスタンバイを示す<br>ここに`StartCal`がONになることで実際に`ChCounter`が示すchの積算信号量が1200より大きいかどうかを判定する<br>この信号を遅延させたものを後の計算でも使うので余裕を持たせて`ChCounter`が100になったら立ち下がる |
| `UseThisQstrip` | reg | `ChCounter`が示すchの積算信号量`sumQXX`が1200より大きい場合に1、そうでない場合に0を返す |
| `QstripNow` | reg | $Q_{\mathrm{ch}}$, $x_{\mathrm{ch}}$の取得のスタンバイを示す<br>ここに`StartCal`がONになることで実際に`ChCounter`が示すchの $Q_{\mathrm{ch}}$, $x_{\mathrm{ch}}$を取り出す<br>`ChCounter`が24ch分を数えたら立ち下がる |

**■Get the Total Accumulated Signal Quantity $\sum Q_{\mathrm{ch}}$**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `SumStandby` | reg | $\sum Q_{\mathrm{ch}}$の計算のスタンバイを示す<br>ここに`StartSum`がONになることで実際に各chの積算信号量`Qstrip`を足しあげていく<br>`LongQstripNow`に1クロック遅れて同期して立ち下がる |
| `StartSum` | reg | $\sum Q_{\mathrm{ch}}$の計算開始を示す<br>`StartCal`に1クロック遅れて同期していて、`SumStandby`と合わせてONになることで $\sum Q_{\mathrm{ch}}$の計算中になる |

**■Get $\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}$**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `WeightSumStandby` | reg | $\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}$の計算のスタンバイを示す<br>ここに`StartWeightSum`がONになることで実際に各chの`Qstrip_x_xstrip`を足しあげていく
<br>`SumStandby`に1クロック遅れて同期して立ち下がる |
| `StartWeightSum` | reg | $\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}$の計算開始を示す<br>`StartSum`に1クロック遅れて同期していて、`WeightSumStandby`と合わせてONになることで $\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}$の計算中になる |

**■Get $Q_{\mathrm{ch}}x_{\mathrm{ch}}^2$**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `DelayedStandby` | reg | $Q_{\mathrm{ch}}x_{\mathrm{ch}}^2$の計算のスタンバイを示す<br>ここに`StartDelay`がONになることで実際に各chの $Q_{\mathrm{ch}}x_{\mathrm{ch}}^2$の計算を進めていく<br>`WeightSumStandby`に1クロック遅れて同期して立ち下がる |
| `StartDelay` | reg | $Q_{\mathrm{ch}}x_{\mathrm{ch}}^2$の計算開始を示す<br>`StartWeightSum`に1クロック遅れて同期していて、`DelayedStandby`と合わせてONになることで $Q_{\mathrm{ch}}x_{\mathrm{ch}}^2$の計算中になる |

**■Get $\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}^2$**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `SquareWeightStandby` | reg | $\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}^2$の計算のスタンバイを示す<br>ここに`StartSquareWeight`がONになることで実際に各chの $\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}^2$の計算を進めていく<br>`DelayedStandby`に1クロック遅れて同期して立ち下がる |
| `StartSquareWeight` | reg | $\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}^2$の計算開始を示す<br>`StartSquareWeight`に1クロック遅れて同期していて、`SquareWeightStandby`と合わせてONになることで $\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}^2$の計算中になる |

**■Get $\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}^2 / \sum Q_{\mathrm{ch}}$**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `erms` | reg | `~SquareWeightSumStandby`から1クロック遅延させたもの<br>$\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}^2 / \sum Q_{\mathrm{ch}}$の計算開始を示すパルス`StartDivider2`を作る |
| `StartDivider2` | reg | $\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}^2 / \sum Q_{\mathrm{ch}}$の計算開始を示すパルス<br>`erms`と`SquareWeightSumStandby`を組み合わせることでパルス状の信号を作る |
| `EndDivider2` | reg | $\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}^2 / \sum Q_{\mathrm{ch}}$の計算終了を示すパルス |

**■Calculation of Beam Position $X$**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `eavr` | reg | `~WeightSumStandby`から1クロック遅延させたもの<br>$X=\sum Q_{\mathrm{ch}}x_{\mathrm{ch}} / \sum Q_{\mathrm{ch}}$の計算開始を示すパルス`StartDivider`を作る |
| `StartDivider` | reg | $X=\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}$の計算開始を示すパルス<br>`eavr`と`WeightSumStandby`を組み合わせることでパルス状の信号を作る |
| `EndDivider` | reg | $X=\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}$の計算終了を示すパルス |

**■Get the Squared Beam Position $X^2$**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `DelayPosStandby` | reg | $X^2$の計算のスタンバイを示す<br>ここに`StartDelayPos`がONになることで実際に $X^2$の計算が始まる<br>ビーム位置計算が終わった後で`eavr & EndDivider`に1クロック遅れて同期して立ち下がる |
| `DelayPosStandby` | reg | $X^2$の計算開始を示す<br>ビーム位置計算中の`eavr & ~EndDivider`に1クロック遅れて同期して立ち上がり、`DelayPosStandby`と合わせてONになることで $X^2$の計算中になる |

**■Get the Beam Width $\sigma_{X}$**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `StartSQRT` | reg | ビーム幅計算(ルート計算)の開始を示す<br>ビーム幅の2乗の絶対値`UnsignedBeamWidSquare`を計算すると同時に $\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}^2 / \sum Q_{\mathrm{ch}}$の計算終了を示す`EndDivider2`を参照する |
| `EndSQRT` | reg | ビーム幅計算(ルート計算)の終了を示す |
| `EndCal` | reg | ビーム位置・幅計算の終了を示す |

**■Interlock**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `CompareNow` | reg | 計算結果と閾値の比較開始を示す |
| `StartInterlock` | reg | 計算結果と閾値を比較した結果を受けてインターロック状態の決定するタイミングを示す |
| `PosInterlock` | reg | ビーム位置によるインターロック状態 |
| `WidInterlock` | reg | ビーム幅によるインターロック状態 |
| `beamintensity` | reg | 24ch間の積算信号量 $\sum Q_{\mathrm{ch}}$が0より大きい場合に1、小さい場合に0を返す<br>これが0の場合はそもそも計算結果を使ったインターロックの判断をしない |
| `RegInterlock` | reg | 外部から入力されたインターロック状態<br>`REG_INTERLOCK`の値を入れる |
| `status_Interlock` | reg | 最終的なインターロック状態 |

**■Closing ADC_INT module**

| Signal Name | Signal Type | Description |
| --- | --- | --- |
| `ec_sync` | reg | 位置・幅計算の終了を示す<br>`EndCal`を1クロック遅らせたものになっている |


# IP

**■Multiplier**

| Instance Name | IP Source | Use DSP? | Description |
| --- | --- | --- | --- |
| `multiplier_0` | `mult_gen_0` | Yes | $Q_{\mathrm{ch}}\times x_{\mathrm{ch}}$を計算するために使用<br>パイプラインステージは5に設定 |
| `multiplier_1` | `mult_gen_1` | Yes | $Q_{\mathrm{ch}}x_{\mathrm{ch}}\times x_{\mathrm{ch}}$を計算するために使用<br>パイプラインステージは6に設定 |
| `SquareBeamPosition` | `mult_gen_2` | Yes | $X^2$を計算するために使用<br>パイプラインステージは3に設定 |

**■Divider**

| Instance Name | IP Source | Use DSP? | Description |
| --- | --- | --- | --- |
| `CalBeamPosition` | `divider` | ー | $X=\sum Q_{\mathrm{ch}}x_{\mathrm{ch}} / \sum Q_{\mathrm{ch}}$を計算するために使用 |
| `CalPartBeamWidth` | `divider` | ー | $\sum_{\mathrm{ch}}Q_{\mathrm{ch}}x_{\mathrm{ch}}^2 / \sum_{\mathrm{ch}}Q_{\mathrm{ch}}$を計算するために使用 |

**■Taking Square Root**

| Instance Name | IP Source | Use DSP? | Description |
| --- | --- | --- | --- |
| `CalBeamWidth` | `cordic_0` | ー | $\sigma_{X}=\sqrt{\vert\sum Q_{\mathrm{ch}}x_{\mathrm{ch}}^2/\sum Q_{\mathrm{ch}}-X^2\vert}$を計算するために使用 |