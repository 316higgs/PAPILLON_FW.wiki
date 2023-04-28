## **0. Write Firmware to the External Memory**
We should input the `.bin` file of the firmware to the external memory in advance at the actual run. If a `.bin` file is already existed in the memory, FPGA will download the firmware from this automatically when a PAPILLON board lunches. You can input a `.bin` file into the external memory by the following procedures:
1. Open hardware manager
2. Find a FPGA by "Open target" -> "Auto Connect"
3. Find "xc7a100t_0" and click "Add Configuration Memory Device"
4. You need to specify a configuration memory part.<br>
   Manufactuary: Spansion<br>
   Density: 128<br>
   Configuration memory part: `s25fl128sxxxxx0-spi-x1_x2_x4`
5. Select `.bin` file what you want to input.
6. Reboot PAPILLON, and check the version if it is what you expect.

## **1. Initialization of PAPILLON board**
Initialization of parameters in registers of PAPILLON board is operated by a script named `papillon_setup.zsh`.
There are several items what we have to initialize, and this zsh script calls each configuration file and a python script named `rbcpshell_v2.py` for each initialization (So, you need to have `rbcpshell_v2.py` and other directories just as `./setup` etc). The format of each initialization is given as below:
```bash
echo 'load ./setup/setup_XXXX.txt\n quit' | python rbcpshell_v2.py ${ip} 4660
```
XXXX means each element what we should initialize(e.g. adc1, adc2, adc3...). [This page](https://github.com/316higgs/PAPILLON_FW/wiki/Input-Parameters-of-PAPILLON) gives the list of input parameters of PAPILLON. 
You can simply run this zsh script like this:

```bash
tohoku@SedinoMacBook-Pro:~/PAPILLON_DAQ/papillon/RBCP$ ./papillon_setup_x.zsh 
===== setup_adc1.txt =====
RBCP>- Write 0 to 0x10 (ID=0)
RBCP>  Succeed in reading. (ID=1)
RBCP>  00000010: 00
- Write 60 to 0x100 (ID=2)
RBCP>  Succeed in reading. (ID=3)
RBCP>  00000100: 18
- Write 3 to 0x108 (ID=4)
RBCP>  Succeed in reading. (ID=5)
...
===== mux_8.txt =====
RBCP>- Write 85 to 0x38 (ID=0)
RBCP>  Succeed in reading. (ID=1)
RBCP>  00000030:                         55
- Write 85 to 0x39 (ID=2)
RBCP>  Succeed in reading. (ID=3)
RBCP>  00000030:                            55
- Write 85 to 0x3a (ID=4)
RBCP>  Succeed in reading. (ID=5)
RBCP>  00000030:                               55
- Write 85 to 0x3b (ID=6)
RBCP>  Succeed in reading. (ID=7)
RBCP>  00000030:                                  55
- Write 85 to 0x3c (ID=8)
RBCP>  Succeed in reading. (ID=9)
RBCP>  00000030:                                     55
- Write 85 to 0x3d (ID=10)
RBCP>  Succeed in reading. (ID=11)
RBCP>  00000030:                                        55
RBCP>
Bye
```

## **2. Check connection**
Once you complete initialization, you can check the connection between PC and PAPILLON board. The IP address of PAPILLON board is `192.168.10.16` and `192.168.11.16` for X-side and Y-side respectively. You can check the connection by the following command:
```bash
tohoku@SedinoMacBook-Pro:~/PAPILLON_DAQ/papillon/RBCP$ ping 192.168.10.16
```

## **3. Check FW version**
You can check the version of PAPILLON firmware by the following script:
```bash
tohoku@SedinoMacBook-Pro:~/PAPILLON_DAQ/papillon/RBCP$ ./getPAPILLONver.sh
>> RBCP>  00000000: 20 23 03 17
```
In this example, we can see that the firmware version is 2023.03.17.

## **4. Data Taking**
If you want take waveform which is sampled by PAPILLON ADC, you can use `./mini`. You can take data with the specified number of events as below:
```bash
tohoku@SedinoMacBook-Pro:~/Downloads/PAPILLON_Display$ ./mini -n 10 -o rowdata/ADCINTdevelop.0812.800mVpp.3MHz.12_to_13ch.bin
[### do_daq() ###]
now we start read data
magic = ffff5555, id = 01012345, length = 00007800, trig cnt = 00000000, bpos = 000001ed, bwid = 000000e1, ilk = 00000001
Fri Aug 12 22:13:06 2022
 : magic = ffff5555, id = 01012345, length = 00007800, trig cnt = 00000000, bpos = 000001ed, bwid = 000000e1, ilk = 00000001
magic = ffff5555, id = 01012345, length = 00007800, trig cnt = 00000000, bpos = 000001f7, bwid = 000000e2, ilk = 00000001
Fri Aug 12 22:13:07 2022
 : magic = ffff5555, id = 01012345, length = 00007800, trig cnt = 00000000, bpos = 000001f7, bwid = 000000e2, ilk = 00000001
magic = ffff5555, id = 01012345, length = 00007800, trig cnt = 00000000, bpos = 000001ed, bwid = 000000e2, ilk = 00000001
...
```

## **Bonus: ADC test mode**
If you want to confirm ADC chips on PAPILLON and its SiTCP connection, you can perform ADC test that ADC chips output simply 0aaa and 0555 for 24 channels alternately. In order to do this, you need to edit configuration files of ADC initialization; `setup/setup_adc1.txt`. Since PAPILLON has three ADC chips(8 channels x 3 chips = 24 channels), you need to set ADC test mode to each ADC chip. You can do this by inputing `0x4` into a memory map of `0x0D` (See [this data sheet](https://www.analog.com/media/en/technical-documentation/data-sheets/AD9637.pdf)). But it should be noted that you should write like the following instead of simply "0x0D":
```bash
wrb 0x10 0x0     ### 1st chip
rd 0x10 1
wrb 0x10D 0x4    ### Set ADC test mode
rd 0x0D 1

wrb 0x10 0x1     ### 2nd chip
rd 0x10 1
wrb 0x10D 0x4    ### Set ADC test mode
rd 0x0D 1

wrb 0x10 0x2     ### 3rd chip
rd 0x10 1
wrb 0x10D 0x4    ### Set ADC test mode
rd 0x0D 1
```
After that, you should rerun `papillon_setup_x.zsh` again. Once you initialize PAPILLON, if you do `nc` command to check data from PAPILLON, you can obtain data as below:
```bash
tohoku@vpn28-64:~/Downloads/PAPILLON_Display$ nc -v 192.168.10.16 24 | od -t x4
Connection to 192.168.10.16 port 24 [tcp/*] succeeded!
magic = ffff5555, id = 01012345, length = 00000060, trig cnt = 00000000, bpos = 00000000, bwid = 00000000, ilk = 00000000
0000000          5555ffff        45230101        00780000        00000000
0000020          97ff0000        b70c0000        00000000        aa0aaa0a
0000040          aa0aaa0a        aa0aaa0a        aa0aaa0a        aa0aaa0a
...
```
You can also check the same thing via `./test_pa`:
```bash
tohoku@vpn28-64:~/Downloads/PAPILLON_Display$ ./test_pa
=============papillon_event.show()=======================
magic = ffff5555, id = 01012345, length = 00007800, trig cnt = 00000000, bpos = 0000ff9c, bwid = 00000ab6, ilk = 00000001
0000 0aaa0aaa 0aaa0aaa 0aaa0aaa 0aaa0aaa 0aaa0aaa 0aaa0aaa 0aaa0aaa 0aaa0aaa 0aaa0aaa 0aaa0aaa 0aaa0aaa 0aaa0aaa
0030 05550555 05550555 05550555 05550555 05550555 05550555 05550555 05550555 05550555 05550555 05550555 05550555
...
```