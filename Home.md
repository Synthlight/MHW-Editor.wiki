This editor works by allowing you to open files found in the MHW chunk and make changes to them.

**You can download the editor from [Github](https://github.com/Synthlight/MHW-Editor/releases) or [Nexus](https://www.nexusmods.com/monsterhunterworld/mods/2068).**

**[Microsoft. NET Framework 4.7.2](https://dotnet.microsoft.com/download/dotnet-framework/net472) is required to run the editor.** 

Supported formats:
* Weapons (.wp_dat/_g)
* [[Armor (.am_dat)|Armor Data]]
* Gems (.sgpa)
* Items (.itm)
* Coatings (.bbtbl)
* Sharpness (.kire)
* Skill Data (.skl_dat)
* Shell Table (.shl_tbl)
* Augment Material Costs (.new_lbr)
* Augment Slot & Research Cost (.new_lb)
* .wep_wsd/wep_wsl/wep_glan/wep_saxe
* .skl_pt_dat
* .arm_up (Mostly Unknown)
* Mantles (.ask)
* Crafting Material Costs (.eq_crt)
* Upgrade Paths & Costs (.eq_cus)
* Plant Item (.plit)
* Plant Fertilizer (.plfe)
* [[Palico Armors (.oam_dat)|Armor Data]]
* Palico Weapons (.owp_dat)
* Decoration Lottery (.diot)
* Decoration Grade Lottery (.dglt)
* HH Music Skills/Notes (.msk)
* Melder Exchange (.mkex)
* Melder Item (.mkit)
* Kinsect (.rod_inse)
* Augment Custom Parts (.cus_pa, .cus_par)
* Reload Mod Table (.gun_rd)
* Recoil Mod Table (.gun_sd)
* Item Crafting Table (.imk)
* Default (New Game) Item Lists (.itlist)
* .swer, .swpc, .swpi, .swpn, .trdr, & .trsr support. (Mostly unknown)
* Quest Rewards (.rem)
* Bounties (.odr)
* Monster carve/cap/kill/shiny drops/etc (.itlot)

To edit a file, you must first locate your chunk files and unchunk it. You can do so with [JodoZT's MHW Nochunk tool](https://www.nexusmods.com/monsterhunterworld/mods/411). This will give you access to the specific file types noted above. You can then run the editor and open the file. After you have made changes, you either need to create or copy the file path and place it in your NativePC folder. The altered file will not function if not placed in the correct file path(case-sensitive).

**There are some simple things to note when attempting to edit files.**
1. All alterations you make **requires** the latest version of [Stracker's Loader](https://www.nexusmods.com/monsterhunterworld/mods/1982) installed to function. 
2. Back up your save file. Period. Making changes you don't fully understand can result in permanent changes to your save file, rendering it useless or permanently preventing you from having access to ingame features. It's best to do so before making changes and before every single MHW update.
3. Making changes can cause certain features to stop functioning or functioning correctly. If this happens you can either revert your changes or delete your altered file and start over. I suggest you keep an unaltered copy of the unchunked file around, just in case.
4. Using older files after a MHW update can and will cause issues with your game. They need to be replaced whenever a new version is added to the chunks.
5. Use common sense when altering files. Consider how your changes might effect other players. If you're doing something that might ruin their experience, **DO NOT** use these changes in multiplayer. A majority of players do not want to see you one shot a monster.

## Roadmap
This is more of a personal wishlist of things I may or may not add in the future.  
This is not set in stone.

- Support for all param files in `common/pl`.