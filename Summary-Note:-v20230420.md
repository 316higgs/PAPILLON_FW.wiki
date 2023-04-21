## About This FW
* Commit: [f5ea0a267626cd5164568ee52594c9a1ed37a68a](https://github.com/316higgs/PAPILLON_FW/commit/f5ea0a267626cd5164568ee52594c9a1ed37a68a)
* Updated points:<br>**1.** LED0 shows the status of SiTCP trigger mode. <br>LED OFF means that the end flag(`INT_END`) is used as a SiTCP trigger(debug mode), but LED ON means that an external tag trigger from GP-IO is used(tag trigger mode). <br>**2.** A write address array `wa` is extended from 12 bit(original) up to 22 bit for preventing initialization before SiTCP transferring.<br>**3.** The behavior of `INT_TAG` for tag trigger mode is modified. Prepared a counter with 26 bit counter, and it waits a tag trigger from GP-IO.

## Interlock
The latency (timing difference b/w NIM trigger and interlock) was measured as below.
![Tek010](https://user-images.githubusercontent.com/58967550/233543175-f410699b-f66c-45d7-bd7c-a17787b6f714.png)
|:--|
| *Timing structure of trigger and interlock signals. The yellow signal is NIM trigger, the blue is J0S tag trigger from GP-IO, and the red one is the interlock signal.* |
![Tek009](https://user-images.githubusercontent.com/58967550/233543408-6804e8c8-f34a-4f59-912c-d3dd8adc9b2e.png)
| *Enclosed view of NIM trigger and interlock signals. The latency is about 131 usec.* |

## Data taking
Input 1 MHz, -90 deg shifted, 400 mVpp sin wave at ch.17.
The waveform and calculation results are shown as below.
```bash
[tohoku@dhcp199:RBCP]$ ./getPAPILLONver.sh 
>> RBCP>  00000000: 20 23 04 20

File: ./rowdata/latency.0421_20230420fw.txt loaded...

==== Header info ====
Magic           : ffff5555
Board ID        : 01012345
Length          : 00007800
Trigger Count   : 00000000
Beam position   : 00000813
Beam width      : 00000000
Interlock status: 00000001

[Ch.1] xstrip: -51.329 mm, Pedestal: 2039 Qstrip: 130 
[Ch.2] xstrip: -46.829 mm, Pedestal: 2032 Qstrip: -66 
[Ch.3] xstrip: -42.329 mm, Pedestal: 2042 Qstrip: -145 
[Ch.4] xstrip: -37.829 mm, Pedestal: 2033 Qstrip: -110 
[Ch.5] xstrip: -33.329 mm, Pedestal: 2038 Qstrip: 56 
[Ch.6] xstrip: -28.829 mm, Pedestal: 2891 Qstrip: -53 
[Ch.7] xstrip: -24.329 mm, Pedestal: 2034 Qstrip: -260 
[Ch.8] xstrip: -19.829 mm, Pedestal: 2046 Qstrip: 43 
[Ch.9] xstrip: -15.329 mm, Pedestal: 2039 Qstrip: 156 
[Ch.10] xstrip: -10.829 mm, Pedestal: 2035 Qstrip: 183 
[Ch.11] xstrip: -6.329 mm, Pedestal: 2038 Qstrip: 75 
[Ch.12] xstrip: -1.829 mm, Pedestal: 2033 Qstrip: -83 
[Ch.13] xstrip: 2.671 mm, Pedestal: 2037 Qstrip: -19 
[Ch.14] xstrip: 7.171 mm, Pedestal: 2031 Qstrip: 102 
[Ch.15] xstrip: 11.671 mm, Pedestal: 2032 Qstrip: -33 
[Ch.16] xstrip: 16.171 mm, Pedestal: 2043 Qstrip: 95 
[Ch.17] xstrip: 20.671 mm, Pedestal: 2028 Qstrip: 6639 <-- use this strip
[Ch.18] xstrip: 25.171 mm, Pedestal: 2037 Qstrip: -220 
[Ch.19] xstrip: 29.671 mm, Pedestal: 2044 Qstrip: -6 
[Ch.20] xstrip: 34.171 mm, Pedestal: 2036 Qstrip: 241 
[Ch.21] xstrip: 38.671 mm, Pedestal: 2031 Qstrip: 60 
[Ch.22] xstrip: 43.171 mm, Pedestal: 2045 Qstrip: 130 
[Ch.23] xstrip: 47.671 mm, Pedestal: 2027 Qstrip: 303 
[Ch.24] xstrip: 52.171 mm, Pedestal: 2032 Qstrip: 20 
SumQstrip           : 6639
Predicted Beam pos: 20.671 mm
Predicted Beam wid: 0 mm
```
![スクリーンショット 2023-04-21 13 29 28](https://user-images.githubusercontent.com/58967550/233544080-6efbfe42-4bb6-4445-b841-1b3f735ca849.png)
![スクリーンショット 2023-04-21 13 29 42](https://user-images.githubusercontent.com/58967550/233544012-a1d5a51e-2905-4ddb-92f6-d3cf672ca823.png)
![スクリーンショット 2023-04-21 13 29 34](https://user-images.githubusercontent.com/58967550/233544044-b1d2b99b-1110-4c23-ad9b-cb13bcd96c5f.png)
![スクリーンショット 2023-04-21 13 29 47](https://user-images.githubusercontent.com/58967550/233544125-160b7c96-bd0e-4c51-9954-150b73b2b276.png)


