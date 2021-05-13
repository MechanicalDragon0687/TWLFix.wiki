## Lets Fix TWL:
### - If the system is not currently up to date, update it. This may resolve the issue without having to follow these steps.
### - If you already have CFW, see [TWLFix-CFW](https://github.com/MechanicalDragon0687/TWLFix-CFW/releases) instead
### - If you do not have CFW but want to install CFW, fixing this is easier with CFW following the method above. [Install CFW](http://3ds.hacks.guide/)
1. The first step is to get the movable.sed.  This can be done using [seedminer](https://github.com/zoogie/seedminer/releases).
1. Once you have the movable.sed, you need to get a DSiWare application. This is needed as a donor dsiware and will not be affected by this method. Use one of the following methods to do this:
   * Use [DSiWare Dumper](https://github.com/MechanicalDragon0687/DSiWare_Dumper/releases) to dump a system DSiWare app (requires homebrew access)
     * The DSiWare bin will be in `SD:/` (SD root)
   * Install any DSiWare from eShop (to include any previously purchased DSiWare).
     >* USA and JPN have free DSiWare.
     * Open `Settings->Data Management->DSiWare`
     * Click the DSiWare Application
     * Click Copy
        * The DSiWare bin will be in `SD:/Nintendo 3DS/ID0/ID1/Nintendo DSiWare/`
          >* ID0 and ID1 are random looking named folders. They have 32 letters/numbers as names.
1. go to [TWLFix Tool Online](https://3ds.hobbyist.dev/3dstools/twlfix.php)
1. upload the dsiware and movable.sed
    * This will create a bunch of broken dsiwares
    * This tool creates both o3ds and n3ds TWL Firm, only copy `00000102.bin` (o3ds) or `20000102.bin` (n3ds) but not both.
1. Copy the DSiWares to `SD:/Nintendo 3ds/ID0/ID1/Nintendo DSiWare/`
   >* ID0 and ID1 are random looking named folders. They have 32 letters/numbers as names.
1. With the SD in the system:
    * Open `Settings->Data Management->DSiWare`
    * Click `SD` at the top
    * Click each of the DSiWare Applications and click Copy
      * These will all fail to install
1. Reboot the system.
1. Make sure the internet is connected on the system.
1. Open Settings->More Settings->Update System
    * This will reinstall all those TWL apps.
1. After updating, the system will need to be restarted.
