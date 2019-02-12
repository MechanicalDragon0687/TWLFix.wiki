## Lets Fix TWL:
### If the system is not currently up to date, update it. This may resolve the issue without having to follow these steps.

1. The first step is to get the movable.sed.  This can be done using [bruteforcemovable](http://bruteforcemovable.com).
1. Once you have the movable.sed, you need to get a DSiWare application. This is needed as a donor dsiware and will not be affected by this method. Use one of the following methods to do this:
   * Use [DSInternet Dumper](https://github.com/MechanicalDragon0687/DSInternet-Dumper/releases) to dump DS Internet app (requires homebrew access)
     * The DSiWare bin will be in `SD:/` (SD root)
   * Install any DSiWare from eShop (to include any you previously purchased).
     >* USA and JPN have free DSiWare.
     * Open `Settings->Data Management->DSiWare`
     * Click the DSiWare Application
     * Click Copy
        * The DSiWare bin will be in `SD:/Nintendo 3DS/ID0/ID1/Nintendo DSiWare/`
          >* ID0 and ID1 are random looking named folders. They have 32 letters/numbers as names.
1. Download the release from this Repo, put the movable.sed and dsiware.bin into the folder with the exe.
1. Drag the dsiware onto the exe.
    * This will create a bunch of broken dsiwares
    * This tool creates both o3ds and n3ds TWL Firm, only copy `00000102.bin` (o3ds) or `20000102.bin` (n3ds) but not both.
1. Copy the DSiWares to `SD:/Nintendo 3ds/ID0/ID1/Nintendo DSiWare/`
          >* ID0 and ID1 are random looking named folders. They have 32 letters/numbers as names.
1. With the SD in the system:
    * Open `Settings->Data Management->DSiWare`
    * Click `SD` at the top
    * Click each of the DSiWare Applications and click Copy
      * These will all fail to install
1. Make sure the internet is connected on the system.
1. Set the time 1 day forward.
  * Open `Settings->Other Settings->Date & Time->Todays Date`
  * Increase the date by 1 day.
1. Reboot the system.
1. Put the system to sleep and wait 5 minutes. 
1. When the notification light is blue, wake the system and accept the update.
    * if the notification indicator does not turn blue, change the date/time to 1 day in the future and try again
