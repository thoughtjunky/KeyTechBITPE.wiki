Welcome to the KeyTechBITPE wiki!

![](https://github.com/thoughtjunky/KeyTechBITPE/blob/master/mount/Windows/System32/winpe.jpg?raw=true)
![](https://github.com/thoughtjunky/KeyTechBITPE/blob/master/mount/G6%20Flowchart.png?raw=true)
Note: G6, G6_DD, G6_Selftest, and G6_SelftestDD are Custom BurnInTest configurations that all do more or less the same thing, just adapted to our two hardware configurations in two scenarios.

# Detailed Description
This project is the reason I created a GitHub account. I'm just looking for a place to organize my work. I don't have much scripting or programming experience to speak of, and notepad/wordpad isn't cutting it. I'm also trying to integrate Notepad++ into my use of GitHub. I intend to work on it alone, as it is designed for specific hardware and doesn't need to be applicable to anything else. I will not be uploading all aspecs of the project, just the my scripts and batches that work with startnet.cmd 

# Known Issues
1. WinPE 4.0 is not supported by iFlash 10 or 11 which means I may not be able to update Gen4 BIOS from WinPE, but I'll see if I can find a way to overcome the error with ipmi enumeration.
2. Since USB drives are mapped ahead of Firewire drives on Gen 5 but not 4, my method for keeping drive assignment consistent is getting complicated and potentially unreliable. I wonder if there's a way to pull drive or physical connection info and use that to discern appropriate drive assignment more reliably... =/
3. Before Gen 5, I was pulling the flash drive as soon as WinPE was booted so I could plug in the USB loopback plug, but the drive assignment thing is going to make that an issue, so it looks like I'll have to make sure to keep it in until the Serial Number input step. Fortunately, this won't be an issue for our vender since they keep the flash drive plugged in for the test and are not logging tests over a network. (Update: I now have a variable set if F:\ exists at the beginning, so I can still pull the flash drive right away if I want)