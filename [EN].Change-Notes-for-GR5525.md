
## [v1.0.2]
> GR5525 Official SDK v1.0.2, Released By Goodix

* Resolved DFU failure in multi-connection scenarios. 
* Fixed an issue where the APP bootloader failed to read the plaintext data of the APP firmware. 
* Resolved DFU firmware verification failure in DFU dual-bank mode. 
* Fixed an issue where the DFU master could not upgrade the DFU slave via Bluetooth OTA. 
* Optimized the functionalities of the APP bootloader and DFU master modules. 
* Fixed an issue where dfu_fw_image_info_get() could not retrieve the image info of the signed firmware. 
* Added a solution to identify devices via advertising data during reconnection to the small firmware, in the DFU mode where a small firmware upgrades a large firmware. 
* Optimized user_get_img_info() of the DFU master to perform self-check only through image_info. 
* Fixed the SRAM retention strategy to prevent abnormal memory data after waking up from sleep. 
* Fixed an issue where the contents in the EM might change after waking up from sleep. 
* Optimized the RAM retention level settings to ensure correct configuration under all scenarios. 
* Changed WFI to WFE to avoid potential loss of wake-up sources. 
* Optimized CPLL unlock detection: disabled during Bluetooth LE startup and enabled after Bluetooth LE shutdown. 
* Resolved a hardfault issue that could occur due to FPB patch failure during warm boot. 
* Resolved a hardfault issue caused by the FPB module when using memcpy for byte copying. 
* Adjusted the implementation of hal_nvic_system_reset() to reset via AON_WDT. 
* Fixed an issue where an incomplete NVIC RESET domain could cause abnormal baseband state. 
* Fixed an issue where some RAM_CODE functions were not properly inlined. 
* Supported multiple listeners for the low-speed clock compensation mechanism. 
* Supported AES128_CMAC and AES128_GCM algorithms for the app_crypto component. 
* Unified the wchar_t type and compiler configuration between the app_crypto library and the ble_sdk.a library to prevent bit-width inconsistencies. 
* Optimized the CRC32 algorithm used for generating static Bluetooth addresses based on the chip UID, reducing code size by 1 KB. 
* The SDK no longer proactively disables the WDT during startup; WDT control is now managed by the application layer through the WDT_RUN_ENABLE configuration. 
* Fixed an issue where the WDT period could be abnormal when WDT_RUN_ENABLE was enabled. 
* Updated Board_sk.h to support GR5525 SK Rev_B. 
* Resolved the exception in the app_timer window mechanism in edge cases. 
* Optimized the dynamic operations (such as insertion and deletion) of the app_timer time list and the Trigger_Window list. After optimization, the time error of app_timer increases by 100 μs–200 μs. 
* Added the io_pin_monitor component for detecting I/O leakage (to verify consistency between the I/O  configuration and the PCB). 
* Removed BT-related contents from GR5525 SDK. 
* Added interrupt protection to the NVDS/Flash operation interfaces. 
* Fixed an issue where the logic for determining whether data was the same malfunctioned when the length of data stored in NVDS exceeded 256 bytes. 
* Fixed an issue where, if a reset occurred during an NVDS write operation, subsequent calls to nvds_put() could fail after a system reboot. 
* Added the J-Link download algorithm to download firmware using the J-Link Commander tool. 
* The GCC Makefile supports generating disassembly files, displaying code size, and adding a note about the use of the compilation option (-u_printf_float). 
* In the GCC build environment, the nano library is now used by default to minimize code size. 
* Fixed an issue where ASSERT information from ble_sdk.lib could not be printed in the GCC/IAR build environment. 
* Removed the limitation on RAM_CODE size for Keil. 
* In IAR, the __FILE__ macro now retains only the filename part to reduce code size. 
* Added a MAC file for debugging with IAR. 
* Resolved an issue where the ARM Timer and ARM Dual Timer could not enter sleep mode after initialization. 
* Resolved an issue where the app_qspi project could not access Flash on the GR5525 SK Board. 
* Resolved an issue where, in sleep mode, starting the App Timer could cause lpcycles configuration failure with high probability. 
* Fixed an issue in the APP_SPI driver where, after software CS control was enabled, the CS pin could still be controlled by the driver if it was not disabled. 
* Fixed an issue in UART DMA mode where app_uart_abort() might fail in certain edge cases. 
* Fixed an issue where interrupt flags were not cleared during deinitialization of the ARM Timer. 
* Resolved an issue where interrupts could be lost when multiple AON_GPIOs were triggered consecutively in a specific timing. 
* Resolved an issue where static current increased in ultra deep sleep mode after the ADC module was enabled 
* (increased by 0.5 μA in deep sleep mode). 
* Resolved an issue where, when the PWM stop level was configured as low, the level was incorrectly pulled high after wake-up. 
* Optimized interrupt protection during ADC sampling. 
* Optimized the logic for enabling FLASH QE. 
* Optimized hal_aon_wdt_refresh() by removing unnecessary interrupt disabling operations. 
* Fixed an issue where modifying the fstoplvl parameter by calling app_pwm_config_channel() of the PWM module did not take effect. 
* Fixed an out-of-memory issue that occurred during update of advertising data. 
* Fixed an issue where a 2.18 GHz spurious signal appeared in sleep mode. 
* Resolved a connection failure on some SS chips caused by abnormal RX windowing. 
* Resolved an issue where upper-layer service blocking Bluetooth LE SDK interrupts caused parameter and event desynchronization, resulting in errors and ASSERTs. 
* Resolved an issue where initiating a connection would return 0xCB and block advertising when bandwidth was insufficient. 
* Resolved an issue where the GATT Client could not distinguish between service discovery failure and successful service discovery completion. 
* Fixed an issue where ble_gap_rpa_list_get() could cause a hardfault due to out-of-bounds memory access in certain scenarios. 
* Fixed an issue where a dead loop could occur during scanning in certain scenarios. 
* Resolved the pairing failure when multiple devices initiated SC pairing simultaneously. 
* Resolved an issue where updating advertising data conflicted with other Bluetooth LE services. 
* Resolved an issue where SMP requests initiated by the slave were not correctly handled after a timeout (30s timeout was not triggered). 
* Updated the default MTU configuration to 247, with a maximum of 517. 
* Added ble_slave_open_wide_sync_win_set() to support configuring a wide synchronization window. 
* Fixed the issue of insufficient time margin for Bluetooth LE frame transmission. 
* Fixed an issue where packets could not be synchronized for an extended period during scanning. 
* Resolved an issue where rejecting a connection parameter update would trigger an abnormal event at the application layer. 
* Resolved the issue where rf_end_callback() could not be triggered in connected state. 
* Fixed a memory leak issue for the Bluetooth LE advertising buffer. 
* Resolved an issue where, in cases of frequent interrupt toggling, Bluetooth LE events could not be handled according to priority. 
* Resolved an issue where the master connection information could be overwritten by a new slave connection event, resulting in duplicate connection events being received by the application. 
* Fixed abnormal default Bluetooth LE data length settings. 
* Fixed a memory leak issue of the Bluetooth LE RX buffer. 
* Fixed an issue where memory allocated by malloc was not properly released after calling ble_gatts_prf_database_cleanup(). 
* Fixed an issue where low duty cycle mode did not take effect during FCC certification tests. 
* Added ble_sec_ltk_set(). 
* Added a debug interface for DIAG signals. 
* Enhanced SDK robustness by resolving assert issues caused by interrupt latency during parameter updates. 
* Added ble_sec_send_pair_req(), allowing the master to initiate pairing again regardless of whether the peer device is already bonded. 
* Supported sending standard advertising packets at the 2481 MHz private frequency. 
* Added ble_gap_signal_carrier_wave_send() and ble_gap_signal_carrier_wave_stop(), supporting transmitting and stopping single carrier waves. 
* Optimized update of the RAL LIST to occur during baseband idle periods, to avoid warnings. 
* Unified Bluetooth LE events to use a single event handler with support for multiple state machines. 
* Updated the TX power table and improved the description of ble_gap_tx_power_set() and ble_gap_tx_power_get() to cover all supported levels. 
* The advertising buffer will be automatically released when advertising stops. 
* Enabled default Bluetooth LE pairing support for example projects. 

### [v1.0.3_patch_2](https://github.com/goodix-ble/GR5525.SDK/releases/tag/v1.0.3_patch_2)
* Fixed NVDS gc sector can not be erased when set mutil nvds sectors.
* Fixed the bug in uart overrun error irq handler, which can easily lead to hardfault in DMA mode.
* Update LPD parameter stratege, optimize BLE connection stability in sleep mode.
* Fixed bug in ble_sec_params_set API, which can lead system irq disable.
* Update RTC OSC parameter to optimize system stability.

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
|   3   |  Fixed insufficient memory reported due to memory leak when using adv data update  |   Bug   |   https://github.com/goodix-ble/GR5525.SDK/issues/13   |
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
