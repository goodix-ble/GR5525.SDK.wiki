
## [v1.0.2](https://github.com/goodix-ble/GR5525.SDK/releases/tag/v1.0.2)

> GR5525 Official SDK v1.0.2, Released By Goodix

* 重新优化 pwr_mgmt_ultra_sleep 的实现方式
* 解决app_bootloader 示例工程 wdt 未生效的异常
* 解决UART0无法使用 DMA1的异常
* 优化系统的慢速时钟校准策略
* 优化Boot程序概率性跳转异常的问题
* 优化I2C超时参数不准确的问题
* 优化扩展广播场景下内存使用异常
* 优化蓝牙 2M Phy 进行参数更新导致的断链问题
* 优化 ITM功能打印无效问题
* 优化SDK 下载算法下载时 超时异常问题
* 解决函数符号表引用异常导致的hardfault问题
* 升级IAR IDE环境, IAR开发环境要求IDE 版本不低于 9.40.1

### [v1.0.2_patch_1](https://github.com/goodix-ble/GR5525.SDK/releases/tag/v1.0.2_patch_1)

- change(s) based on v1.0.2:

|   NO.   |  Desc    |  Attr    |  Ref    |
| ---- | ---- | ---- | ---- |
|   1   |   DFU场景下app跳转到bootloader后, 不能正常升级   |   Bug   |  https://github.com/goodix-ble/GR5525.SDK/issues/7 |
|   2   |   基于GR5525 SK 更新QSPI0 Flash 的IO配置   |   Bug   |  https://github.com/goodix-ble/GR5525.SDK/issues/8   |
|   3   |   解决加密验签模式下DFU升级异常问题  |   Bug   |   https://github.com/goodix-ble/GR5525.SDK/issues/9   |
|   4   |   优化SRAM Retention休眠电压策略,避免SRAM休眠恢复后数据异常   |   Bug   | https://github.com/goodix-ble/GR5525.SDK/issues/10   |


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
