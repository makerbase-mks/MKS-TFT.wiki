# Download Firmware
There are two ways to get the newest firmware of MKS TFT.

- You can download from here [makerbase-mks/MKS-TFT](https://github.com/makerbase-mks/MKS-TFT)
  - 3DPrinter firmware for [MKS TFT24](https://github.com/makerbase-mks/MKS-TFT/tree/master/MKS-TFT2.4)
  - 3DPrinter firmware for [MKS TFT35](https://github.com/makerbase-mks/MKS-TFT/tree/master/MKS-TFT3.5)
  - 3DPrinter firmware for [MKS TFT70](https://github.com/makerbase-mks/MKS-TFT/tree/master/MKS-TFT7.0)
  - 3DPrinter firmware for [MKS TFT28 and MKS TFT32](https://github.com/makerbase-mks/MKS-TFT/tree/master/MKS-TFT2.8-3.2)
  - Laser firmware for  [MKS TFT24 and MKS TFT35](https://github.com/makerbase-mks/MKS-TFT/tree/master/MKS-TFT-laser),MKS TFT70 doesn't support it
  - CNC firmware for  [MKS TFT24 and MKS TFT35](https://github.com/makerbase-mks/MKS-TFT/tree/master/MKS_TFT_CNC),MKS TFT70 doesn't support it

- You can directly configure and download from [MKS TOOL](https://baizhongyun.cn/home/mkstoolview)
  - We suggest this way because you can configure firmware by browser at the same time,convenient and visual.
  - This way don't support Laser and CNC now.
  

# Configuring
- IF you download official marlin,you need change parameters suitable for MKS SGEN_L V2.0 board:
    - platformio.ini："default_envs = **LPC1769**"
    - configuration.h:"#define MOTHERBOARD **BOARD_MKS_SGEN_L_V2**"
    - configuration.h:"#define SERIAL_PORT **-1**" // for communication with MKS TFT series
    - configuration.h:"#define SERIAL_PORT_2 **0**" // for communication with MKS TFT series

- IF you download the version of MKS,the configure is ok,you don't need to change it.

- You can configure the firmware with the desired parameters, [Reference documents](https://marlinfw.org/docs/configuration/configuration.html),

# Update marlin firmware
- After compile marlin firmware,copy "**firmware.bin**" file to root directory of TF card [from: Marlin -> .pio - > build -> LPC1769]

- Reset or repower on update firmware