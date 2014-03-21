# Install Procedure
***
1. Go into Android Studio
   a. Tools --> Android --> SDK Manager
   b. Under Android x.x.x (API xx) check Intel x86 Atom System Image
        i. Repeat for any Android version
       ii. When ready click Install packages... button
   c. Download <a href="http://software.intel.com/en-us/android/articles/intel-hardware-accelerated-execution-manager-end-user-license-agreement">Intel Hardware Execution Manager</a> and unzip the file
   a. Run IntelHaxm.exe using defaults
2. In Android Studio
   a. Tools --> Android -- AVD Manager
   b. Create a new virtual device - the following settings work for me:
         Device: Nexus 5 
         Target: Android 4.4.2 - API Level 19
         CPU/ABI: Intel Atom (x86)
         Keyboard: I check Hardware Keyboard Present if not you have to do everything with virtual keyboard
         Skin: No skin
         Memory Options: 768     
         Use Host GPU - Checked
         Rest of the options I use default
   c. Click OK button
   d. Highlight your new virtual device and click Start
   e. Should start the emulator within a minute
      
 