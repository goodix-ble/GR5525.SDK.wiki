
## [v1.0.2](https://github.com/goodix-ble/GR5525.SDK/releases/tag/v1.0.2)

> GR5525 Official SDK v1.0.2, Released By Goodix

* Optimize the implementation of API pwr_mgmt_ultra_sleep
* Resolve the exception where the wdt of the app_bootloader example project did not take effect
* Resolve the exception where UART0 cannot use DMA1
* Optimize the slow clock calibration strategy of the system
* Optimize the issue of probabilistic jump exceptions in Boot programs
* Resolve Inaccurate issue of I2C timeout parameters
* Optimize the memory leak exception in BLE Advertising Extensions
* Optimize the issue of broken links caused by parameter updates under Bluetooth 2M Phy conditions
* Resolve the issue of abnormal printing in ITM
* Optimize SDK download algorithm timeout exception issue during download
* Upgrade IAR IDE environment, IAR development environment requires IDE version not less than 9.40.1
﻿
### [v1.0.2_patch_1](https://github.com/goodix-ble/GR5525.SDK/releases/tag/v1.0.2_patch_1)

- change(s) based on v1.0.2:

|   NO.   |  Desc    |  Attr    |  Ref    |
| ---- | ---- | ---- | ---- |
|   1   |   in DFU scene, when app firewarm jumps to bootloader, cannot enter upgrade state   |   Bug   |  https://github.com/goodix-ble/GR5525.SDK/issues/7 |
|   2   |  The project app_qspi fails to access flash with GR5525 SK   |   Bug   |  https://github.com/goodix-ble/GR5525.SDK/issues/8   |
|   3   |   DFU Update fail when Enable Encryption and signature verification mode  |   Bug   |   https://github.com/goodix-ble/GR5525.SDK/issues/9   |
|   4   |   Optimize SRAM Retention policy to avoid memory error after sleeping   |   Bug   | https://github.com/goodix-ble/GR5525.SDK/issues/10   |


### [v1.0.2_patch_2](https://github.com/goodix-ble/GR5525.SDK/releases/tag/v1.0.2_patch_2)

- change(s) based on v1.0.2:

|   NO.   |  Desc    |  Attr    |  Ref    |
| ---- | ---- | ---- | ---- |
|   1   |  Fixed DFU Master Demo can not ota DFU Slave by ble   |   Bug   |  https://github.com/goodix-ble/GR5525.SDK/issues/11 |
|   2   |  Fixed ram code can not convert to inline function    |   Bug   |  https://github.com/goodix-ble/GR5525.SDK/issues/12   |
|   3   |  Fixed insufficient memory reported due to memory leak when using adv data update
  |   Bug   |   https://github.com/goodix-ble/GR5525.SDK/issues/13   |
|   4   |  Fixed system can not goto sleep after init timer and dual timer driver   |   Bug   | https://github.com/goodix-ble/GR5525.SDK/issues/14   |
|   5   |  Add ble_sec_ltk_set API   |   Feat   | https://github.com/goodix-ble/GR5525.SDK/issues/15   |
|   6   |  Fixed 2.18G Stray issue in sleep state   |   Bug   | https://github.com/goodix-ble/GR5525.SDK/issues/16   |
|   7   |  Fixed abnormal rx windows opening in certain SS chip causes connection failures    |   Bug   | https://github.com/goodix-ble/GR5525.SDK/issues/17   |
|   8   |  Fixed sram data error when system wakeup in certain chip   |   Bug   | https://github.com/goodix-ble/GR5525.SDK/issues/18   |

***


## [v1.0.1](https://github.com/goodix-ble/GR5525.SDK/releases/tag/v1.0.1)

> GR5525 Official SDK v1.0.1, Released By Goodix

* Optimize API platform_flash_enable_quad implement
* Optimize the issue of occasional timeout exceptions in API hal_qspi_command_transmit
* Add an interface sys_device_deset_deason to obtain the reason for system reset
* Optimize UART mux configuration exception issue
* Resolve the hardfault caused by re-entry call UART polling API 
* Optimize the blocking logic of nvds initialization failure
* Optimize the firmware size for GCC compilation
* Optimize MAC address deduplication algorithm

### [v1.0.1_patch_1](https://github.com/goodix-ble/GR5525.SDK/releases/tag/v1.0.1_patch_1)

- change(s) based on v1.0.1:

|   NO.   |  Desc    |  Attr    |  Ref    |
| ---- | ---- | ---- | ---- |
|   1   |   Fix timeout overflow issue for i2c_wait_on_flag_until_timeout   |   Bug   |   [fix timeout overflow issue for i2c_wait_on_flag_until_timeout](https://github.com/goodix-ble/GR5525.SDK/issues/2)   |
|   2   |   Support ITM printing   |   Bug   |   [ITM printing does not work](https://github.com/goodix-ble/GR5525.SDK/issues/3)   |
|   3   |   Fix pwr_mgmt_ultra_sleep time conversion overflow issue   |   Bug   |   [fix pwr_mgmt_ultra_sleep time conversion overflow issue](https://github.com/goodix-ble/GR5525.SDK/issues/4)   |
|   4   |   Optimize digldo configuration   |   Bug   |   [resolve invalid bypass for digldo](https://github.com/goodix-ble/GR5525.SDK/issues/5)   |
|   5   |   Add PSD & FLS 360p watch-demo project   |   Feat  |   [make 5525-SK to support PSD & FLS QSPI-360 on watch demo project](https://github.com/goodix-ble/GR5525.SDK/issues/6)   |


***


## [v1.0.0](https://github.com/goodix-ble/GR5525.SDK/releases/tag/v1.0.0)

> GR5525 Official SDK v1.0.0, Released By Goodix

### [v1.0.0_patch_1](https://github.com/goodix-ble/GR5525.SDK/releases/tag/v1.0.0_patch_1)

- change(s) based on v1.0.0:

|   NO.   |  Desc    |  Attr    |  Ref    |
| ---- | ---- | ---- | ---- |
|   1   |   Update flash download algorithm file for KEIL v5  |   Bug   |   [Download algorithm file for keil in SDK v1.0.0 can not work well](https://github.com/goodix-ble/GR5525.SDK/issues/1)   |
