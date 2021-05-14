This page has the status for driver bringup for 3DS Linux and is a good place to start with for people who want to contribute. The priority is determined as follows: high - required for a usable environment, med - required to be livable on it, low - not needed but would be nice to have, extra - not needed at all but bonus points for anyone who gets it working.

# Platform
| Name      | Status | Priority | Links | Notes
| :---      | :---:  |  :---:   | :---  | :---
| MPCore    | 100%   | High     | [TRM](https://developer.arm.com/documentation/ddi0360/f) | Supported by Linux
| GIC       | 100%   | High     |       | Supported by Linux
| SMP       | 100%   | High     | [Description](https://github.com/linux-3ds/linux/issues/2#issuecomment-810645850) | Supports all CPUs, dual core on old3DS and quad core on new3DS models
| Extra FCRAM | 100% | High     |  | Only for new3DS
| CPU reclocking | 0% | High    | [Issue](https://github.com/linux-3ds/linux/issues/2) | Only for new3DS
| Power management | ~5% | Med  | [Registers](https://3dbrew.org/wiki/PDN_Registers) | Some drivers support power management already but most don't, and we need platform-specific sleep modes
| ARM9      | 50%    | High     | [arm9linuxfw](https://github.com/linux-3ds/arm9linuxfw) | Fully supported from Linux through VirtIO, it just needs a better firmware on the ARM9 side
| PL-330    | 90%    | High     |       | Supported by Linux, needs more support on new3DS

# Devices
| Name      | Status | Priority | Links | Notes
| :---      | :---:  |  :---:   | :---  | :---
| SPI       | 100%   | High     | [Registers](https://3dbrew.org/wiki/SPI_Registers) | Doesn't support the autopolled modes since Linux has no concept of such thing
| I2C       | 100%   | High     | [Registers](https://3dbrew.org/wiki/I2C_Registers) |
| GPIO      | 100%   | High     | [Registers](https://problemkaputt.de/gbatek.htm#3dsgpioregisters) | Needs very special handling for interrupts
| SDHC      | ~80%   | Med      | [Reference](https://problemkaputt.de/gbatek-dsi-sd-mmc-protocol-and-i-o-ports.htm) | There's a basic implementation but it doesn't support the 32bit FIFO
| Wireless  | 0%     | Med      | [Wifiboot](https://problemkaputt.de/wifiboot.htm) | Needs more research into the AR6002 and how it can be brought back into the mainline kernel (it was removed when the ath6kl driver was moved off staging?)
| GPU       | 0%     | Med      | [Baremetal implementation](https://github.com/profi200/open_agb_firm/blob/kernel_experiments/source/arm11/hardware/gfx.c) | Includes the display controller, command processor and DMA transfer unit
| Backlight | 0%     | Med      | [Registers](https://3dbrew.org/wiki/LCD_Registers) |
| CSND      | 0%     | Med      | [Baremetal implementation](https://github.com/profi200/open_agb_firm/blob/kernel_experiments/source/arm11/hardware/csnd.c) | Needs codec first, and this is only a simple multichannel output pipe
| DSP       | 0%     | Extra    | [Info](https://problemkaputt.de/gbatek.htm#3dssoundandmicrophone) [Registers](https://problemkaputt.de/gbatek.htm#dsixpertteakdsp) | Same as the DSP in the DSi, there hasn't been much RE done on it yet?
| Camera    | 0%     | Extra    |       | Not much info out there
| Y2R       | 0%     | Extra    |       | Color conversion hardware? Used by the camera
| MVD       | 0%     | Extra    |       | H264 hardware acceleration chip, only on new3DS
| MIC       | 0%     | Low      | [Registers](http://3dbrew.org/wiki/MIC_Registers) | Microphone capture

### SPI subdevices:
| Name      | Status | Priority | Links | Notes
| :---      | :---:  |  :---:   | :---  | :---
| spi-nor   | 75%    | Low      |       | It's a regular chip that should be supported by the spi-nor driver but it has a custom ID that's not recognized
| touch     | 100%   | Med      |       | Touschreen/circlepad controller in CODEC
| codec     | 0%     | Med      | [Baremetal implementation](https://github.com/profi200/open_agb_firm/blob/kernel_experiments/source/arm11/hardware/codec.c) | Sound controller in CODEC

### I2C subdevices:
| Name      | Status | Priority | Links | Notes
| :---      | :---:  |  :---:   | :---  | :---
| IRQ Chip  | 100%   | High     | [Info](https://problemkaputt.de/gbatek.htm#3dsi2cmcu10h1fhinterruptflags) |
| Fuel gauge| 100%   | Med      | [Info](https://problemkaputt.de/gbatek.htm#3dsi2cmcu02h0fhstatus) | Supports retrieving the battery voltage, temperature, capacity and the status of the AC charger (connected or not)
| RTC       | 100%   | Med      | [Info](https://problemkaputt.de/gbatek.htm#3dsi2cmcu30h3fhrealtimeclockrtc) | Supports both reading and writing the raw time
| Accelerometer | 100%  | Low   | [Info](https://problemkaputt.de/gbatek.htm#3dsi2cmcu40h51haccelerometerpedometer) | The LIS331DLH is already supported in Linux but the 3DS exposes a different interface to it
| Gyroscope | 50%    | Low      | [ITG-3200](https://problemkaputt.de/gbatek.htm#3dsi2cgyroscopeoldversion) [ITG-1010](https://problemkaputt.de/gbatek.htm#3dsi2cgyroscopenewversion) | The kernel fully supports the ITG-3200, but it needs a new driver for the ITG-1010
| Infrared  | 90%    | Low      | [Info](https://problemkaputt.de/gbatek.htm#3dsi2cinfraredreceivertransmitterirda) | The SC16IS750 is already supported and seems to work in Linux, but the IR LED itself is never lit up when transferring data, needs more research
| LEDs      | 90%    | Low      | [Info](https://problemkaputt.de/gbatek.htm#3dsi2cmcu28h2ehledcontrol) | Only supports controlling the notification LED, the rest are not that important?
| Regulators| 95%    | High     | [Info](https://problemkaputt.de/gbatek.htm#3dsi2cmcu20h24hpowercontrol) | Supports toggling regulators on and off but it waits for a fixed amount of time rather than for an interrupt


# Roadmap

???

("inspired" by https://wiki.henkaku.xyz/vita/Linux_Driver_Status)