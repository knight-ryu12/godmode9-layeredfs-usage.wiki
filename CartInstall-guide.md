# How to install a 3DS cartridge directly with CartInstall
> by Glazed_Belmont 

**In this guide, you will be shown how to install your 3DS cartridge directly to your SD card without having to dump it and install it with FBI**


***
Brief informative moment
  
__What is CartInstall?__

CartInstall is a gm9 fork and, as the name implies, 
is a method to install a 3DS cartridge directly to your SD card.

__Why should I use this instead of the regular method?__

This method doesn't require you to have twice the size to install the .cia and is 50% faster than the manual method.

## What you will need
* A modded 3DS running LumaCFW
* [CartInstall](https://github.com/aspargas2/CartInstall/releases/latest/)
* A 3DS game cartridge 

***

# Section I: Installing
1. Place ``CartInstall.firm`` in ``luma/payloads``

2. Power on your console while holding the Start button.

3. Select ``CartInstall`` and press A.

4. Decide if you want to read the readme.

5. Unlock the SysNAND write permissions.

6. Wait until the process finishes.

7. Say Yes or No if you want to install another cartridge, saying No will make you reboot.

8. Your game is now installed.

# Acknowledgements

I'd like to thank [Aspargas2](https://github.com/aspargas2) for his hard work at making this tool possible, I am not the creator of CartInstall, I'm just one of the testers.

Everyone who contributed in any way to [d0k3](https://github.com/d0k3/)'s [GodMode9](https://github.com/d0k3/GodMode9), as this is just a fork of it

[3DBrew](https://www.3dbrew.org/wiki/Main_Page) and all its editors, for being an essential resource in making this tool

[@BpyH64](https://github.com/BpyH64) for figuring out the CMACs on the .cmd files, without which this tool would not be possible

[@wwylele](https://github.com/wwylele) for reverse engineering and documenting the internal format of the 3DS's .db files, and for creating a tool that is able to modify those files, which was the inspiration for this tool's ability to modify those files from the arm9

Everyone in crc on the [Nintendo Homebrew Discord server](https://discord.gg/C29hYvh) who helped test this