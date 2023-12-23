
The following parameters(or files) are loaded from top to bottom in a script `papillon_setup_x.zsh`.

## ADC-related ([ADC data sheet](https://www.analog.com/media/en/technical-documentation/data-sheets/AD9637.pdf))
There are several parameters what we should initialize; chip operation mode, output data format and output clock phase etc.
| File Name | Description | Memory Address<br>(See Table.17 of data sheet) | Default | Example |
| :---: | :--- | :---: | :---: |:---: |
| `./setup/setup_adc1.txt` | Select ADC chip | 0x10 | 0(ADC1), 1(ADC2), 2(ADC3) | `wrb 0x10 0x0` |
| | Specify SPI port configuration | 0x100 | 0x18 | `wrb 0x100 0x3C` |
| | Reset chip | 0x108 | 0x0 | `wrb 0x108 0x3` |
| `./setup/setup_adc2.txt` | Select ADC chip | 0x10 | 0(ADC1), 1(ADC2), 2(ADC3) | `wrb 0x10 0x0` |
| | Set run mode | 0x108 | 0x0 | `wrb 0x108 0x0` |
| `./setup/setup_adc3.txt` | Select ADC chip | 0x10 | 0(ADC1), 1(ADC2), 2(ADC3) | `wrb 0x10 0x0` |
| | Specify output data format | 0x114 | 0x1 | `wrb 0x114 0x0` |
| `./setup/setup_adcclk.txt` | Select ADC chip | 0x10 | 0(ADC1), 1(ADC2), 2(ADC3) | `wrb 0x10 0x0` |
| | Adjust output clock phase | 0x116 | 0x3 | `wrb 0x116 0x0` |

## Register-related
| File Name | Description | Memory Address | Default | Example |
| :---: | :--- | :---: | :---: |:---: |
| `./setup/setup_register.txt` | Thinning ADC data | 0x0D | 0x1 | `wrb 0x0d 0x1` |
| | Number of samples per an event | 0x06 | 0x280 (640 samples) | `wrb 0x06 0x280` |
| | Threshold of beam position | 0x7E | 0x96 (150->1.5 mm) | `wrb 0x7E 0x96` |
| | ADC1-3 interface enable and reset | 0x71 | 0x0 | `wrb 0x71 0x0` |
| | FPGA project version | 0x00 | e.g.) date | `wrb 0x0 0x134B0AA` |

## SSEM strip position
It should be noted that input values are multiplied by 100 and endian is inverted.
<br>e.g.) 0xF4EB for 0x40(ch.0)
<br>0xF4EB → 0xEBF4(corrected endian) = 0d60404 = 0d65535 - 0d5131 = 0d(-1) - 0d5131 = 0d(-5132) → -51.32 mm
| File Name | Description | Memory Address | Default | Example |
| :---: | :--- | :---: | :---: |:---: |
| `./setup/strip_pos_19_x.txt` | SSEM19 strip position | 0x40-6E | 0x1 | `wrs 0x40 0xF4EB` |

## Attenuator-related
| File Name | Description | Memory Address | Default | Example |
| :---: | :--- | :---: | :---: |:---: |
| `./setup/mux_8.txt` | Set attenuator level | 0x38-3D | 0x0(1/1) | `wrb 0x38 0x55` |


***


## Address Map
| Memory Address | Register Name | Bit Assign | Description | Default | Example |
| :---: | :---: | :---: | :--- | :---: |:---: |
| 0x38-3D | `REG_ATT_MUX[47:0]` | `{x3D_Reg[7:0]..x38_Reg[7:0]}` | Attenuator level | 0x55 (1/8) | `wrb 0x38 0x55` |
| 0x7E-7F | `REG_THRESHOLD[15:0]` | `{x7E_Reg[7:0],7F_Reg[7:0]}` | Threshold of beam position | 0d150 (1.5 mm) | `wrs 0x7E 0x96` |
| 0x20-22 | `REG_THRESHOLD_WIDTH[23:0]` | `{x20_Reg[7:0]..x22_Reg[7:0]}` | Threshold of beam width | ??? | `wrs 0x21 0x12C` |
| 0x40-6F | `REG_STRIP_POSITION[383:0]` | `{x6F_Reg[7:0]..x40_Reg[7:0]}` | Strip position | see below | `wrs 0x40 0xF4EB` |
| 0x70 | `REG_INTERLOCK[1:0]` | `x70_Reg[1:0]` | Manual interlock | 0 | `wrb 0x70 0x0` |
| 0x06-07 | `REG_WINDOW[15:0]` | `{x06_Reg[7:0],x07_Reg[7:0]}` | Number of samples | 640 | `wrs 0x06 0x280` |
| - | `REG_LEN[15:0]` | `{x06_Reg[7:0],x07_Reg[7:0],1b0}-1'b1` | Length of sent data #samples*2-1 | 1279 | hard-coded |
| 0x08-09 | `REG_DELAY[15:0]` | `{x08_Reg[7:0],x09_Reg[7:0]}` | Delay of data sending | 0 | `wrs 0x08 0x0` |
