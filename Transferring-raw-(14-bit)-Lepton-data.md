This requires a custom firmware build based on the development branch of code:

```
git clone https://github.com/groupgets/purethermal1-firmware
cd purethermal1-firmware
git checkoutout development
```

Then, change to the following settings in Inc/project_config.h:

```
// #define ENABLE_LEPTON_AGC
#define Y16
```

Finally, build the firmware and flash it onto the PT1 board following the instructions in the project readme.

This will allow you to download data using the Y16 UVC data type, which will contain raw 14-bit lepton data.

Finally, you will also need to explicitly set the frame format for capture on the host. Many programs default to using a YUV format (or Y8/GRAY), and those will be auto-scaled. Only the Y16 format will contain raw lepton data.