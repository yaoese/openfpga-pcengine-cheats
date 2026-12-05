# openfpga-pcengine — Cheats mod / 金手指修改版

> **This is NOT the original core.** It is a modified version of
> [openfpga-pcengine](https://github.com/agg23/openfpga-pcengine) by **agg23**, with MiSTer-style cheat code support added.
> All credit for the core itself goes to the original author(s) and the MiSTer project.
> I (yaoese) only added the cheat feature. License: GPL-2.0 (same as the original).
>
> **这不是原版核心。** 这是 **agg23** 的 [openfpga-pcengine](https://github.com/agg23/openfpga-pcengine) 的修改版，只加了类似 MiSTer 的金手指功能。
> 核心本身的功劳全部属于原作者和 MiSTer 项目，我（yaoese）只是做了金手指的修改。协议：GPL-2.0（与原版相同）。

## What was added / 新增内容

- Cheat codes in MiSTer `.gg` format, matched to each game by CRC by an offline PC tool.
  使用 MiSTer `.gg` 格式金手指，由离线 PC 工具按 CRC 自动匹配游戏。
- Per-game menu on the Pocket with a master switch and up to 14 per-cheat on/off switches.
  Pocket 上每个游戏一个菜单：一个总开关 + 最多 14 个逐条开关。
- Codes live in a block-RAM table (`cheat_lookup.sv`, a replacement for Kitrinx's `CODES`
  module that uses far less logic) and are fed by `cheat_manager.sv`.
  金手指表放在块 RAM 里（`cheat_lookup.sv`，替代 Kitrinx 的 `CODES` 模块，省大量逻辑），由 `cheat_manager.sv` 管理。
- The cheat file is a nonvolatile, read-only data slot (id 12, bridge address `0x50000000`)
  loaded from `Saves/pce/common/<game>.gg`. Master switch register `0x300`
  (bit0 on, bit1 use per-cheat switches), per-cheat switches `0x400`–`0x43C`.
  金手指文件是只读的 nonvolatile 数据槽（id 12，地址 `0x50000000`），从 `Saves/pce/common/<游戏名>.gg` 自动加载。

The core is installed as a separate core (`agg23.PCEngineCheats`) and can live next to the original.
新核心名为 `agg23.PCEngineCheats`，可以和原版核心同时安装。

## Usage / 使用

Download the release zip, copy `Cores/` to the SD card, then run `sync_cheats.bat` from the
sync tool in [`tools/pocket-cheats`](tools/pocket-cheats) (the release zip includes it with the
cheat database, so it works fully offline)
with the SD card in your PC. Open the game on the Pocket and turn on **Cheats** in the menu.

下载 Release 里的 zip，把 `Cores/` 拷到 SD 卡；SD 卡插电脑运行同步工具 `sync_cheats.bat`（在 `tools/pocket-cheats` 里，Release 里的版本自带金手指库，完全离线）；
回到 Pocket 打开游戏，在菜单里打开 **Cheats** 总开关，再勾选想要的金手指。

## Credits / 致谢

- **agg23** — original openFPGA core / 原版 openFPGA 核心
- **MiSTer project and core authors** — the emulation core this is based on / 移植来源
- **Kitrinx** — original MiSTer `CODES` cheat engine design / MiSTer 金手指模块原设计
- **MiSTer-devel/Cheats_MiSTer** and **GameHacking.org** contributors — cheat database / 金手指库
- yaoese — cheat mod only / 仅金手指修改

---

*Original README follows / 以下是原版 README：*

# PC Engine for Analogue Pocket

Ported from the core originally developed by [Gregory Estrade](https://github.com/Torlus/FPGAPCE) and heavily modified by [@srg320](https://github.com/srg320) and [@greyrogue](https://github.com/greyrogue). Core icon based on TG-16 icon by [spiritualized1997](https://github.com/spiritualized1997). Latest upstream available at https://github.com/MiSTer-devel/TurboGrafx16_MiSTer

Please report any issues encountered to this repo. Most likely any problems are a result of my port, not the original core. Issues will be upstreamed as necessary.

## Installation

### Easy mode

I highly recommend the updater tools by [@mattpannella](https://github.com/mattpannella) and [@RetroDriven](https://github.com/RetroDriven). If you're running Windows, use [the RetroDriven GUI](https://github.com/RetroDriven/Pocket_Updater), or if you prefer the CLI, use [the mattpannella tool](https://github.com/mattpannella/pocket_core_autoupdate_net). Either of these will allow you to automatically download and install openFPGA cores onto your Analogue Pocket. Go donate to them if you can

### Manual mode
Download the core by clicking Releases on the right side of this page, then download the `agg23.*.zip` file from the latest release.

To install the core, copy the `Assets`, `Cores`, and `Platform` folders over to the root of your SD card. Please note that Finder on macOS automatically _replaces_ folders, rather than merging them like Windows does, so you have to manually merge the folders.

## Usage

ROMs should be placed in `/Assets/pce/common`

SuperGrafix games **_MUST_** have the `.sgx` extension, as otherwise there's no way for the core to tell that it uses the SuperGrafx hardware.

Please note that CD games are not currently supported. Support will be added in a future update.

## Features

### Dock Support

Core supports four players/controllers via the Analogue Dock. To enable four player mode, turn on `Use Turbo Tap` setting.

### 6 button controller

Some games support a 6 button controller. For those games, enable the `Use 6 Button Ctrl` option in `Core Settings`. Please note that this option can break games that don't support the 6 button controller, so turn it off if you're not using it.

### Controller Turbo

Like the original PC Engine controllers, this core supports multiple turbo modes. Adjust the `I` and `II` button turbo modes, and use the `X` and `Y` buttons (by default) as your turbo buttons. Note that the original PCE controllers had the turbo on the `I` and `II` buttons directly, rather than having separate buttons, but since the Pocket has more than just two, we use them for the turbo.

### Video Modes

The PC Engine is unique in that it can arbitrarily decide what resolution to display at. The Pocket is more limited, requiring fixed resolutions at all times. I've tried to compromise and cover the most common resolutions output by the PCE, but some are better supported than others. You should see the video centered on the screen with surrounding black bars on some resolutions, but the aspect ratios should be correct.

### Video Options

* `Extra Sprites` - Allows extra sprites to be displayed on each line. Will decrease flickering in some games
* `Raw RGB Color` - Use the raw RGB color palette output by the HUC6260. If disabled, will use the composite color palette

### Audio Options

The core can be quiet in some games, so there are options to boost the master audio (`Master Audio Boost`) and ADPCM channels (`PCM Audio Boost`).

### Memory Cards

Instead of sharing a memory card (as you would in real life), each game gets its own save file and therefore memory card. Some games don't have the ability to initialize a memory card, so each newly created save file is pre-initialized for use.

## Licensing

All source included in this project from me or the [MiSTer project](https://github.com/MiSTer-devel/TurboGrafx16_MiSTer) is licensed as GPLv2, unless otherwise noted. The original source for [FPGAPCE](https://github.com/Torlus/FPGAPCE), the project this core is based off of, is [public domain](https://twitter.com/Torlus/status/1582663978068893696). The contents of the public domain tweet are reproduced here:

> Indeed. The main reason why I haven't provided a license is that I didn't know how to deal with the different licenses attached to parts of the cores.
Anyway, consider *my own* source code as public domain, i.e do what you want with it, for any use you want. (1/2)

[Additionally, he wrote](https://twitter.com/Torlus/status/1582664299973341184):

> If stated otherwise in the comments at the beginning of a given source file, the license attached prevails. That applies to my FPGAPCE project (https://github.com/Torlus/FPGAPCE).