NOTE: Everything tried here was on a M1 Mac (ARM cpu)

---

1. Install Android Studio Bumblebee | 2021.1.1 Patch 3  from this link here:

   a. [https://developer.android.com/studio/archive](https://www.google.com/url?q=https://www.google.com/url?q%3Dhttps://developer.android.com/studio/archive%26amp;sa%3DD%26amp;source%3Deditors%26amp;ust%3D1695104106725274%26amp;usg%3DAOvVaw2EQ77JUEQqAVvPCSe0DFJ9&sa=D&source=docs&ust=1695104106730457&usg=AOvVaw0hhwDCdHO4XF8SGd-GILa5)

   b. This is bc this is the latest version that is said to be supported by the Pepper SDK: [https://plugins.jetbrains.com/plugin/8354-pepper-sdk](https://www.google.com/url?q=https://www.google.com/url?q%3Dhttps://plugins.jetbrains.com/plugin/8354-pepper-sdk%26amp;sa%3DD%26amp;source%3Deditors%26amp;ust%3D1695104106725488%26amp;usg%3DAOvVaw0zECVsuxTr_F7OshwQNMNX&sa=D&source=docs&ust=1695104106730676&usg=AOvVaw1RZNZcrYd31s8JaMMQn5sg)

2. Follow the setup instructions for Android Studio found here:

   a. [https://qisdk.softbankrobotics.com/sdk/doc/pepper-sdk/ch1_gettingstarted/installation.html](https://www.google.com/url?q=https://www.google.com/url?q%3Dhttps://qisdk.softbankrobotics.com/sdk/doc/pepper-sdk/ch1_gettingstarted/installation.html%26amp;sa%3DD%26amp;source%3Deditors%26amp;ust%3D1695104106725722%26amp;usg%3DAOvVaw17yNKMK8QAqgmOgt2F7Y4Q&sa=D&source=docs&ust=1695104106730854&usg=AOvVaw3aefVD0R5GXclsyinxeTUs)

3. Follow the instructions to create a new project here:

   a. [https://qisdk.softbankrobotics.com/sdk/doc/pepper-sdk/ch1_gettingstarted/starting_project.html](https://www.google.com/url?q=https://www.google.com/url?q%3Dhttps://qisdk.softbankrobotics.com/sdk/doc/pepper-sdk/ch1_gettingstarted/starting_project.html%26amp;sa%3DD%26amp;source%3Deditors%26amp;ust%3D1695104106725917%26amp;usg%3DAOvVaw3ZHfUgxRKpJh02rlvx9STd&sa=D&source=docs&ust=1695104106731013&usg=AOvVaw1SqLzlNiF2xOyYcl5anndX)

4. Attempt to run the Pepper Emulator:

   a. This is where it broke. The emulator would fail citing that it could not find the qemu-i368 file in the emulator/qemu directory.

   b. Looking into this issue it seems like the ARM versions of the emulator do not contain this file. This seems to tell me that the Pepper SDK Emulator is not meant to support an ARM emulator. 🙁

   c. You can see the difference between the ARM version of the emulator and the x86 version of the emulator by downloading both from this link and then opening the qemu file. One contains qemi-i368 and the other does not.

   i. [https://developer.android.com/studio/emulator_archive](https://www.google.com/url?q=https://www.google.com/url?q%3Dhttps://developer.android.com/studio/emulator_archive%26amp;sa%3DD%26amp;source%3Deditors%26amp;ust%3D1695104106726264%26amp;usg%3DAOvVaw29-Xx_4DeSpVogphQjPopx&sa=D&source=docs&ust=1695104106731319&usg=AOvVaw16D1kdzGwVeiNijXPtrxaL)

5. Conclusion: I don’t think the Pepper SDK supports M1 chips. I will now be trying to install the environment on a personal Windows computer.
























