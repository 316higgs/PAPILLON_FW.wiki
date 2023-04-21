(*) shows the latest main version of PAPILLON FW.

| Version<br>(written at 0x0) | Description |
|:---------------------------:|:------------|
| **PAPILLON_v20220812**      | Implemented automatic pedestal calculation and width condition. <br>Device test for check of position&width calculations with dummy signal was performed in Aug.12, 2022. |
| **PAPILLON_v20230314**      | Prepared memory address for width threshold. <br>Latency was 56.8 us. |
| **PAPILLON_v20230315**      | **(branch of v20230314)** <br>Implemented density calculation. <br>Prepared memory address for nominal width. |
| **PAPILLON_v20230411**      | Modified a memory map for mandatory interlock firing (access 0x70) |
| **PAPILLON_v20230412**   | Modified behavior of mandatory interlock firing <br>The value of 0x70 is immediately committed to the interlock status. |
| **PAPILLON_v2023041３**   | Debugged tag trigger mode. <br>Wave form from SiTCP may shifted due to counting for tag trigger coming.<br>Added 24 bit counter for waiting for tag trigger.<br>Extended wa to 20 bit for preventing early initialization. |
| **(*)[PAPILLON_v20230420](https://github.com/316higgs/PAPILLON_FW/wiki/Summary-Note:-v20230420)**   | Confirmed the behavior at TS. <br>Counter for waiting for tag trigger and wa are 2 bit extended. |