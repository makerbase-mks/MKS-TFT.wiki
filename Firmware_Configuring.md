# Download Firmware
There are two ways to get the newest firmware of MKS TFT.
- You can directly configure and download from [MKS TOOL](https://baizhongyun.cn/home/mkstoolview)
  - We suggest this way because you can configure firmware by browser at the same time,convenient and visual.
  - This way don't support Laser and CNC now.
  
- You can download from [makerbase Github](https://github.com/makerbase-mks/MKS-TFT)
  - 3DPrinter firmware for [MKS TFT24](https://github.com/makerbase-mks/MKS-TFT/tree/master/MKS-TFT2.4)
  - 3DPrinter firmware for [MKS TFT35](https://github.com/makerbase-mks/MKS-TFT/tree/master/MKS-TFT3.5)
  - 3DPrinter firmware for [MKS TFT70](https://github.com/makerbase-mks/MKS-TFT/tree/master/MKS-TFT7.0)
  - 3DPrinter firmware for [MKS TFT28 and MKS TFT32](https://github.com/makerbase-mks/MKS-TFT/tree/master/MKS-TFT2.8-3.2)
  - Laser firmware for  [MKS TFT24 and MKS TFT35](https://github.com/makerbase-mks/MKS-TFT/tree/master/MKS-TFT-laser),MKS TFT70 doesn't support it
  - CNC firmware for  [MKS TFT24 and MKS TFT35](https://github.com/makerbase-mks/MKS-TFT/tree/master/MKS_TFT_CNC),MKS TFT70 doesn't support it

# Configuring
- IF you download from  [MKS TOOL](https://baizhongyun.cn/home/mkstoolview),you have configure with MKS TOOL and no need to modify the configuration

- IF you download from [makerbase Github](https://github.com/makerbase-mks/MKS-TFT).
  - Change the parameters by editing the file  **mks_config.txt**
  - If you don't know how to configure it,we suggest you use  [MKS TOOL](https://baizhongyun.cn/home/mkstoolview) again

# Update
- Update firmware need files:
  - **mks_font** folder:
  - **mks_pic** folder:
  - **mks_config.txt**:
  - bin file,:
    - MKS TFT24: **mkstft24.bin**
    - MKS TFT35: **mkstft24.bin**
    - MKS TFT70: **mkstft24.bin**
    - MKS TFT28 MKS TFT32: **mkstft24.bin**

- After compile marlin firmware,copy "**firmware.bin**" file to root directory of TF card [from: Marlin -> .pio - > build -> LPC1769]

- Reset or repower on update firmware