<div align="center">

# H3XEK

**Halo 3 Xenon Editing Kit**

**A work-in-progress set of Halo 3 Xenon modding tools, by [Lehvak](https://github.com/Lehvak)**

*codenamed “Butkus”*

![Status: work in progress](https://img.shields.io/badge/status-work%20in%20progress-FF9800)
[![Build: beta](https://img.shields.io/badge/build-beta-0EA5E9)](../../releases)
[![License: all rights reserved](https://img.shields.io/badge/license-all%20rights%20reserved-999999)](LICENSE)
[![Discord](https://img.shields.io/badge/Discord-5865F2?logo=discord&logoColor=white)](https://discord.gg/PaUCh9eGU)

</div>

> [!IMPORTANT]
> **H3XEK is a work in progress.** The builds here are early betas: features are missing, things will change between builds, and things will break.
>
> H3XEK a set of modding tools for Halo 3's Third Generation Blam engine, targeting the Xenon, or Xbox 360 retail build(s):
>
> - `11855.07.08.20.2317.halo3_ship`
> - `12065.08.08.26.0819.halo3_ship` "Mythic"
>
> This repository distributes **pre-built builds only**. The source will be made available in the near future.

![SapienXenon: the hierarchy view, game window and properties palette](docs/sapien-xenon.png)

## About

H3XEK has been my passion project for a long time. I've worked on the research and development off and on for years.

Only recently have I used AI assistance to speed development up, to prepare for the perceived demand for custom content for all the decompiled Halo 3 Xbox 360 projects. AI helped with bulk changes and testing, faster than I can do myself. Nor do I plan on continuing using AI for significant development. 

Custom content authoring to be done using MCC mods tools, such as making the source files, like `.ass` into a `.scenario_structure_bsp` . This project will eventually incorporate direct content authoring.

## Included tools

- **BLAMcon** - Xbox 360 DLC container maker, diet XLAST
- **ButkusConvert** - Halo 3 MCC -> Xbox 360 tag converter
- **GuerillaXenon** - Guerilla but for Xenon tags
- **Insurgent** - Xbox 360 Halo 3 cache map decompiler, obtain your base tags.
- **Olifant** - mapinfo and blf maker
- **SapienXenon** - Sapien but for Xenon
- **ToolXenon_CLI** - Tool CLI but for Xenon
- **ToolXenon_GUI** - Tool GUI for Xenon

## Requirements

- Xbox 360 SDK installed, 21256.17 is the latest.
- You will also need the Xbox 360 SDK version 6132.0 for the fxc.exe file.
  - this file is to be placed in `<installed location>\bin\fxc\<make folder named 6132>\<fcx.exe here>`
- Windows x64.
  - no plans for other platform support.
- Modified xex with RSA checks removed. 

Using the custom map DLC files on your Xbox 360 will require **[Sunrise3](https://github.com/Blam-Network/sunrise_plugin/releases/tag/3.2.2)**

## Reporting issues

Found a bug? Please [open an issue](../../issues) and include:

- the build you were using (version or release date, I.e P_Beta_Legacy1226c),
- what you expected to happen and what happened instead,
- the steps to reproduce it,
- a screenshot, report log, if you have one.

Please **don't** attach game files, maps, or tags to issues.

## Known issues

- SapeinXenon - AI pathfinding generation, squads placement and firing positions still not fully done
- Shader template conversion issues. Especially with custom shader templates, like PBR.
- Sound conversion still under development.
- Decompiled tags not fully tooling-level..
- Fully converted `.scenario` fail to open in SapienXenon
    -  I recommend renaming the converted  `.scenario` and using ToolXenon to generate a fresh `.scenario` from the converted `.scenario_structure_bsp` and `.scenario_lightmap`
    -  Then use GuerillaXenon to copy blocks over from the mcc converted `.scenario` into Toolxenon's generated one.

## Acknowledgments

H3XEK would not exist without the Halo modding community. Special thanks to:

- **[ReXGlue SDK](https://github.com/rexglue/rexglue-sdk)** — Xbox 360 recompilation runtime and toolkit.
- **Blamite** — for its modding tools and Blam engine research.
- **[XboxChaos](https://github.com/XboxChaos)** — the community behind Assembly and years of Blam engine research.
- **[Lord Zedd](https://github.com/Lord-Zedd)** — for his tools, research, and help!
- **[CraftyCodie](https://github.com/craftycodie)** — for his help and research!
- **[grimdoomer](https://github.com/grimdoomer)** — for [Prometheus](https://github.com/grimdoomer/Prometheus-Alpha), inspiration for this project. 
- **Everyone in the Halo modding community** — the people who document file formats, write tools, answer questions, and test built maps. Thank you.

## Discord

[<img alt="Discord" src="https://cdn.simpleicons.org/discord/5865F2" height="32">](https://discord.gg/PaUCh9eGU)

Join the project Discord! [discord.gg/PaUCh9eGU](https://discord.gg/PaUCh9eGU)

## Legal

H3XEK is an independent, fan-made project. It is not affiliated with or endorsed by Microsoft, Xbox, Bungie, or 343 Industries. Halo and all related trademarks and game assets belong to their respective owners. No copyrighted game data is included.

You are responsible for owning a copy of any game you use with these tools.
