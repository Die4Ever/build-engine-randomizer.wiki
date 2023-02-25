# How to use?

Download build-engine-randomizer.exe from [the Assets section on the Releases page](https://github.com/Die4Ever/build-engine-randomizer/releases). Run it, point it to the game's GRP file, choose your settings, and click Randomize! Make sure you have a backup of your game files first just in case. Put eduke32.exe/nblood.exe/etc into the game's folder. In eDuke32/etc you choose the Randomizer folder for "Custom game content directory", and then you can just play the game as normal, choose which episode and which difficulty, and it will automatically use the new map files. You do NOT select "USER MAP" in the game menus.

# Where can I get the games needed for the Randomizer?

## Duke Nukem 3D

I recommend getting the [Atomic Edition from Zoom](https://www.zoom-platform.com/product/duke-nukem-3d-atomic-edition)

You can also get World Tour from [Steam](https://store.steampowered.com/app/434050/Duke_Nukem_3D_20th_Anniversary_World_Tour/), [Humble Bundle](https://www.humblebundle.com/store/duke-nukem-3d-20th-anniversary-world-tour), or check [IsThereAnyDeal](https://isthereanydeal.com/game/dukenukemiiidii0thanniversaryworldtour/info/).

You can also get the [free Duke Nukem 3D demo here](https://dukeworld.duke4.net/2001-current/rtcm/duke3d-shareware/3dduke13SW.zip).

For Duke Nukem 3D, I suggest using [EDuke32](https://dukeworld.com/eduke32/eduke32_current.zip) to run it. EDuke32 has an option for "Custom game content directory", in this dropdown select "Randomizer".

## Ion Fury

You can buy Ion Fury from [Steam](https://store.steampowered.com/app/562860/Ion_Fury/), [GOG](https://www.gog.com/game/ion_fury), [Humble Bundle](https://www.humblebundle.com/store/ion-fury), or check [IsThereAnyDeal](https://isthereanydeal.com/game/ionfury/info/).

For Ion Fury you can also use [EDuke32](https://dukeworld.com/eduke32/eduke32_current.zip), which allows you to enable the "Use Randomizer Folder" option inside the Randomizer window, and then in EDuke32 set "Custom game content directory" to "Randomizer".

## Shadow Warrior

You can get Shadow Warrior for free on [Steam](https://store.steampowered.com/app/238070/Shadow_Warrior_Classic_1997/) or [GOG](https://www.gog.com/game/shadow_warrior_complete). You can also get the Redux edition from [Steam](https://store.steampowered.com/app/225160/Shadow_Warrior_Classic_Redux/), [GOG](https://www.gog.com/game/shadow_warrior_classic_redux), or check [IsThereAnyDeal](https://isthereanydeal.com/game/shadowwarriorclassicredux/info/). (I don't know any advantage to buying this instead of using the free version along with voidsw).

For Shadow Warrior, use [`voidsw.exe` from that same download as EDuke32](https://dukeworld.com/eduke32/eduke32_current.zip) (it's in the zip file). 

## Blood

You can buy Blood from [Steam](https://store.steampowered.com/app/1010750/Blood_Fresh_Supply/), [GOG](https://www.gog.com/game/blood_fresh_supply), [Humble Bundle](https://www.humblebundle.com/store/blood-fresh-supply), or check [IsThereAnyDeal](https://isthereanydeal.com/game/bloodfreshsupply/info/).

For Blood, I suggest using [NBlood](https://lerppu.net/wannabethesis/nblood/20220613-13229/nblood_win64_20220613-13229.zip) to run it. NBlood has an option for "Custom game content directory", in this dropdown select "Randomizer".

## PowerSlave / Exhumed

For PowerSlave, you need the old Build Engine version of the game, not the newer rerelease. You can buy it from [Steam](https://store.steampowered.com/app/1260020/PowerSlave_DOS_Classic_Edition/) or [GOG](https://www.gog.com/game/powerslave). You can also get [the shareware demo here](https://dukeworld.com/2001-current/rtcm/powerslave-shareware/pwrslavesw.zip).

For PowerSlave (aka Exhumed) I suggest [PCExhumed](https://lerppu.net/wannabethesis/pcexhumed/20220613-13229/pcexhumed_win64_20220613-13229.zip) to run it. PCExhumed has an option for "Custom game content directory", in this dropdown select "Randomizer". This will not work with the Night Dive Studios 2022 release titled "PowerSlave Exhumed", as that is not based on the Build Engine.

## A.W.O.L.

[A.W.O.L. is free on Steam!](https://store.steampowered.com/app/1740150/AWOL/) However the Randomizer only has very basic support for it so it's not really playable right now. If you want to help make this Randomization playable [you can help out by filling in sprite ID numbers and CON file info here](https://github.com/Die4Ever/build-engine-randomizer/blob/main/BuildGames/OtherGames.py), you can [use Duke 3D as an example](https://github.com/Die4Ever/build-engine-randomizer/blob/main/BuildGames/Duke3d.py).

# How can I contribute?

The best way to help out would be to improve the game definitions, or even add more games. Check out the [BuildGames folder](https://github.com/Die4Ever/build-engine-randomizer/tree/main/BuildGames) for examples.

# Where can I chat about this project?

Join our Discord! https://discord.gg/QwjnYWhKsY