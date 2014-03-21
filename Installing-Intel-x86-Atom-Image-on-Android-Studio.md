# Install Procedure
***
1. Go into Android Studio
1. 1.  Tools --> Android --> SDK Manager
1.   Under Android x.x.x (API xx) check Intel x86 Atom System Image
1.      Repeat for any Android version
1.      When ready click Install packages... button
1. Download <a href="http://software.intel.com/en-us/android/articles/intel-hardware-accelerated-execution-manager-end-user-license-agreement">Intel Hardware Execution Manager</a> and unzip the file
1.   Run IntelHaxm.exe using defaults
1. In Android Studio
1.   Tools --> Android -- AVD Manager
1.   Create a new virtual device - the following settings work for me:
1.       Device: Nexus 5 
1.       Target: Android 4.4.2 - API Level 19
1.       CPU/ABI: Intel Atom (x86)
1.       Keyboard: I check Hardware Keyboard Present if not you have to do everything with virtual keyboard
1.       Skin: No skin
1.       Memory Options: 768     
1.       Use Host GPU - Checked
1.       Rest of the options I use default
1.   Click OK button
1.   Highlight your new virtual device and click Start
1.   Should start the emulator within a minute
      
 