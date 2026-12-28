# Skyrim Synthesis Patchers

Find a patcher for your Skyrim Special Edition load order. Each project has its own repository with supported mod versions, author links, setup instructions and known limits.

[Browse all 15 projects on GitHub](https://github.com/stars/ShadowPandah/lists/skyrim-synthesis-patchers) · [Download Synthesis](https://github.com/Mutagen-Modding/Synthesis/releases) · [Synthesis documentation](https://mutagen-modding.github.io/Synthesis/)

## Start here

1. Find the conflict you have below. Open the linked project and check its requirements before adding it.
2. In Synthesis, select **Skyrim Special Edition** and search for the patcher by name. If you cannot find it, add a Git patcher using the individual repository URL and select the project named in its README.
3. Follow the project's placement instructions. Back up your current output, build on a test profile and inspect the result in SSEEdit before loading a save.

**Choose only the tools you need.** This page is a directory. The tables do not prescribe a load order.

## Characters and daily routines

| Project | When to use it | Check first |
| --- | --- | --- |
| [Bijin Continuity](https://github.com/ShadowPandah/BijinContinuity) | Keep Bijin AIO faces when AI or equipment changes win. | The matching FaceGen files must win too. |
| [Mind and Manner](https://github.com/ShadowPandah/MindAndManner) | Recover AI Overhaul routines lost to appearance or equipment edits. | Competing schedules and scripts are left alone. |
| [Ancano’s Mantle](https://github.com/ShadowPandah/AncanosMantle) | Keep Ancano’s cloak alongside his Immersive College routines, spells and perks. | Load Immersive College before Cloaks and Capes. |
| [Veren’s Visage](https://github.com/ShadowPandah/VerensVisage) | Restore Veren Duleri’s corrected face while keeping his Immersive Weapons gear. | Requires the supported USSEP 4.3.6c plugin and matching FaceGen. |

## Places and quests

| Project | When to use it | Check first |
| --- | --- | --- |
| [Hearthlight](https://github.com/ShadowPandah/Hearthlight) | Recover Lux lighting in JK’s Sleeping Giant Inn. | The whole interior cell header is copied. Review ownership and water settings. |
| [Stone and Soil](https://github.com/ShadowPandah/StoneAndSoil) | Give Northern Roads paving near Whiterun its own texture. | Supply the loose DDS texture described in the guide. |
| [Hillgrund Accord](https://github.com/ShadowPandah/HillgrundAccord) | Combine Agna’s Hillgrund Survivor dialogue with USSEP conditions and Lux lighting and water. | Requires the listed source files. Competing dialogue changes stop the build. |

## Magic and perks

| Project | When to use it | Check first |
|---|---|---|
| [Courage and Care](https://github.com/ShadowPandah/CourageAndCare) | Repair seven healing effects and six Courage checks in Vokriinator Black. | Requires both the Odin and Apocalypse integrations, Path of Sorcery and the compatibility files in the guide. |

## Crafting and generated records

| Project | When to use it | Check first |
| --- | --- | --- |
| [Mortar and Pestle](https://github.com/ShadowPandah/MortarAndPestle) | Merge Complete Alchemy and Cooking Overhaul changes using panthuncia’s patcher logic. | All 17 categories start enabled. Check for overlap with hand-made patches. |
| [Staffwright](https://github.com/ShadowPandah/Staffwright) | Generate staves and recipes from spell books using mrudat’s generator. | Use one staff generator. Load order can affect generated IDs. |
| [FormAnchor](https://github.com/ShadowPandah/FormAnchor) | Keep supported generated FormIDs stable across rebuilds. | Advanced use. Keep a separate baseline plugin and registry for each output. Removed records can return. |

## Historical projects and read-only checks

These four projects are intentionally excluded from the Synthesis browser.

- [Echoes of Apocrypha](https://github.com/ShadowPandah/EchoesOfApocrypha) removes one Apocrypha weather sound while keeping its visuals. Historical fix.
- [Arniel’s Seat](https://github.com/ShadowPandah/ArnielsSeat) restores a single drink marker from the specified College compatibility patch. Historical fix.
- [Winterhold Portraits](https://github.com/ShadowPandah/WinterholdPortraits) checks four College NPCs and can compare face meshes and tints. It generates no FaceGen files.
- [Class in Session](https://github.com/ShadowPandah/ClassInSession) checks College schedules and AI packages. It writes no plugin.

## Credits

[ShadowPandah](https://github.com/ShadowPandah) maintains these projects. [OpenAI Codex](https://github.com/codex) contributed AI-generated code, documentation and checks. See the individual repositories for upstream authors, permissions and attribution.
