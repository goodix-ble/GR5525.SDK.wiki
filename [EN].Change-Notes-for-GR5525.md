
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

***


## [v1.0.1](https://github.com/goodix-ble/GR5525.SDK/releases/tag/v1.0.1)

> GR5525 Official SDK v1.0.1, Released By Goodix

* 优化platform_flash_enable_quad接口
* 优化hal_qspi_command_transmit偶发超时异常问题
* 增加获取系统复位原因的接口 sys_device_reset_reason
* 优化 UART mux 配置异常问题
* 解决UART polling模式接口重入引起的hardfault
* 优化nvds初始化失败的阻塞逻辑
* 优化GCC 编译的固件大小
* 优化 MAC地址去重算法

### [v1.0.1_patch_1](https://github.com/goodix-ble/GR5525.SDK/releases/tag/v1.0.1_patch_1)

- change(s) based on v1.0.1:

|   NO.   |  Desc    |  Attr    |  Ref    |
| ---- | ---- | ---- | ---- |
|   1   |   优化i2c_wait_on_flag_until_timeout超时异常   |   Bug   |   [fix timeout overflow issue for i2c_wait_on_flag_until_timeout](https://github.com/goodix-ble/GR5525.SDK/issues/2)   |
|   2   |   支持ITM打印   |   Bug   |   [ITM printing does not work](https://github.com/goodix-ble/GR5525.SDK/issues/3)   |
|   3   |   解决pwr_mgmt_ultra_sleep计时异常   |   Bug   |   [fix pwr_mgmt_ultra_sleep time conversion overflow issue](https://github.com/goodix-ble/GR5525.SDK/issues/4)   |
|   4   |   优化digldo配置   |   Bug   |   [resolve invalid bypass for digldo](https://github.com/goodix-ble/GR5525.SDK/issues/5)   |
|   5   |   增加PSD & FLS 360p watch demo支持   |   Feat  |   [make 5525-SK to support PSD & FLS QSPI-360 on watch demo project](https://github.com/goodix-ble/GR5525.SDK/issues/6)   |


***


## [v1.0.0](https://github.com/goodix-ble/GR5525.SDK/releases/tag/v1.0.0)

> GR5525 Official SDK v1.0.0, Released By Goodix

### [v1.0.0_patch_1](https://github.com/goodix-ble/GR5525.SDK/releases/tag/v1.0.0_patch_1)

- change(s) based on v1.0.0:

|   NO.   |  Desc    |  Attr    |  Ref    |
| ---- | ---- | ---- | ---- |
|   1   |   更新下载算法文件   |   Bug   |   [Download algorithm file for keil in SDK v1.0.0 can not work well](https://github.com/goodix-ble/GR5525.SDK/issues/1)   |
