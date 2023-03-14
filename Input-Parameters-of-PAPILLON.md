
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