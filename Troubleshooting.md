<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Unable to connect to DropBot from MicroDrop](#unable-to-connect-to-dropbot-from-microdrop)
  - [What should I do if I encounter a DropBot connection error?](#what-should-i-do-if-i-encounter-a-dropbot-connection-error)
  - [Potential causes of DropBot connection failure](#potential-causes-of-dropbot-connection-failure)
    - [12V power supply not connected or not functioning (i.e., `NoPower` error)](#12v-power-supply-not-connected-or-not-functioning-ie-nopower-error)
    - [Mismatch between MicroDrop plugin version and DropBot firmware](#mismatch-between-microdrop-plugin-version-and-dropbot-firmware)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Unable to connect to DropBot from MicroDrop

When launching MicroDrop, a warning dialog is displayed if a connection to the DropBot cannot be established.

For example:  
![DropBot connect error](https://user-images.githubusercontent.com/823355/31638548-3b1c48fe-b2a2-11e7-95d2-8b54b6c2c2e6.png)

## What should I do if I encounter a DropBot connection error?

Before launching MicroDrop:

 - Verify USB cable is connected between host computer and DropBot.
 - Upon connection of USB cable, verify at least one serial device is listed in Windows [Device Manager][dm]:  
   ![Device Manager - USB serial device](https://user-images.githubusercontent.com/823355/31637869-b9761f6c-b29e-11e7-8eec-33053f2dbac1.png)
 - Verify 12V power supply cable is connected to DropBot.

If difficulty connecting to the DropBot from MicroDrop persists after verifying all of the above items, see for potential issues.

## Potential causes of DropBot connection failure
 
### 12V power supply not connected or not functioning (i.e., `NoPower` error)

If the 12V power supply is not connected or not functioning, MicroDrop will encounter a `NoPower` exception and will display a `"Warning"` dialog with the message `"Could not connect to control board on port ..."` and a second warning dialog will display the following message (as of DropBot firmware version 1.34.1):

![Check 12V warning](https://user-images.githubusercontent.com/823355/31780051-a6078922-b4c2-11e7-9000-c87d7be030f2.png)

The `NoPower` exception is logged to the MicroDrop console window, e.g.:  
    ![image](https://user-images.githubusercontent.com/823355/31638432-921deab4-b2a1-11e7-81b5-5d121b0fbbd2.png)

**Solution:**

 1. Connect 12V power supply to DropBot.
 2. Ensure power "brick" LED is on.

### Mismatch between MicroDrop plugin version and DropBot firmware

MicroDrop *may* fail to connect to a DropBot if the `dropbot_plugin` version does not match the DropBot firmware version.

To correct this:

 1. Manually update the DropBot MicroDrop plugin to the latest version:  
     ![Manual plugin update](https://user-images.githubusercontent.com/823355/31638075-a4fb50ec-b29f-11e7-8446-dc33942f751e.png)
 2. Manually flash DropBot firmware from the Windows Start menu:  
     ![Manually flash DropBot firmware](https://user-images.githubusercontent.com/823355/31642809-041dd5e8-b2bb-11e7-8ef2-183558eed341.png)


[dm]: https://support.microsoft.com/en-us/help/4026149/windows-open-device-manager