Table of Contents
=================

   * [Disclaimer](#disclaimer)
   * [Process](#process)
      * [LapLink Cable](#laplink-cable)
      * [Installing the Stage 0 Loader](#installing-the-stage-0-loader)
         * [Entering the Diagnostic Menu](#entering-the-diagnostic-menu)
         * [Entering the Hex Viewer](#entering-the-hex-viewer)
         * [Entering Hex Editor Mode](#entering-hex-editor-mode)
            * [Using the Hex Editor](#using-the-hex-editor)
         * [Enabling Apps and Adding the Stage 0 Loader](#enabling-apps-and-adding-the-stage-0-loader)
            * [Method A](#method-a)
            * [Method B](#method-b)
            * [Method C](#method-c)
            * [Stage 0 Loader](#stage-0-loader)
      * [Installing the Stage 2 Loader](#installing-the-stage-2-loader)
      * [Running MS Loader and Executing Arbitrary Code](#running-ms-loader-and-executing-arbitrary-code)


# Disclaimer
While much of this has been tested and proven working; it is always possible to cause irreparable damage (or at least not easy to repair damage) to your MailStation. Use this process at your own risk. Note that as stated elsewhere, none of this applies to Mivo 350 as it uses a different processor.


# Process
This process uses a [MailStation App](https://github.com/kbembedded/mailstation/wiki/Mailstation-Apps) to enable downloading data to the MailStation. Using the `msloader` app, it is possible to download programs in to RAM and run them directly on MailStation hardware. The `msloader` app utilizes internal functions in the MailStation [codeflash](https://github.com/kbembedded/mailstation/wiki/Codeflash-Information) to transfer data via the parallel port from a host PC. This allows for easy of use and testing new applications without a large concern over bricking the device or wearing out the flash media.

Much of this was pioneered by a couple of individuals from the OG Yahoo! group. Special thanks to FyberOptic and CyranoJones.

Data can be transferred to and from the MailStation via the parallel port when connected to a host PC. A LapLink cable (also known as a "null-printer" cable) is used to link the MailStation to a host PC. Note that in most cases, a DB-25 null-modem cable **WILL NOT** be compatible. These are DB-25 serial null-modem cables and do not connect the pins needed for full parallel port connection. The LapLink cable allows for full-duplex communication with handshaking. This leaves a 3-bit data link in either direction, these are lovingly called "tribbles" of data.

The `msloader` is set up in 3 stages. Stage 0 (`LDR`) is a very small piece of code that is hand-entered in to the mailstation. It has been optimized to be as small as possible. Once loaded, it can be run as a normal application. It receives a binary blob from the `mailtransfer` utility in to RAM in slot8 and then jumps to the start of that. Stage 1 (`msloader-LDR`) and 2 (`msloader`) are appended to each other, and loaded through the parallel port via the stage 0 loader. Stage 1 is short tool that relocates stage 2 elsewhere. Stage 1 is compiled to run from slot8 at 0x8000, however we want the final loader to run from slot4 at 0x4000 like most other MailStation applications. Once the relocation is complete, it jumps to the start of stage 2. When stage 2 is launched for the first time, it can optionally write itself to the dataflash; overwriting application 0. This allows the stage 2 launcher to be directly called from the main MailStation interface as a standard application. Stage 2 is a more more full-featured launcher, including status indicators, recovery from transfer timeout/partial transfer errors, the ability to load and run application to either slot8 or slot4, and more.


## LapLink Cable
A LapLink cable can be readily found still, however ensure that it is a true LapLink or null-printer cable and not a null-modem cable. Additionally, one could be made. It requires two DB-25 male connectors. The pinout between ends can be found below.

A more difficult issue in this day, is finding a compatible parallel port on a PC. Some modern motherboards will provide pin headers for both serial and parallel ports. There also exist PCI and PCIe parallel port cards that can be used. Be weary of USB cables however. Many of these are not standard parallel ports and either use custom drivers or are specifically only able to talk to printers.

LapLink / null-printer pinout:

_(Note: It is unknown if pins 1, 15, 16, and 17 are needed on either end of the cable. Different LapLink cables pin these out differently, and the MailStation has been observed to function with these not connected. Keep this information in mind when troubleshooting issues.)_

_(Note: Be sure that the shell of the PC side of the LapLink cable is properly connected to PC ground. It has been observed that some MailStation units expect the common ground to come through the shell and not any particular pin on the parallel port which can result in unstable or nonexistent data transfer.)_

| DB-25 | DB-25 |
|-------|-------|
| 1     | 1     |
| 2     | 15    |
| 3     | 13    |
| 4     | 12    |
| 5     | 10    |
| 6     | 11    |
| 7     | NC    |
| 8     | NC    |
| 9     | NC    |
| 10    | 5     |
| 11    | 6     |
| 12    | 4     |
| 13    | 3     |
| 14    | 14    |
| 15    | 2     |
| 16    | 16    |
| 17    | 17    |
| 18    | NC    |
| 19    | NC    |
| 20    | NC    |
| 21    | NC    |
| 22    | NC    |
| 23    | NC    |
| 24    | NC    |
| 25    | 25    |


## Installing the Stage 0 Loader
The MailStation actually has a built-in hex editor. The hex viewer/editor is limited to dataflash, but that is perfect for this process.


### Entering the Diagnostic Menu
The hex editor is accessed from the diagnostic menu.

Accessing the diagnostic menu is accomplished by holding one of the following key combinations and powering on the device (the "Function" key may be labeled only as "Fn" on some units):

* `Function+Shift+t` Most common on Mivo 100s
* `Function+d` Observed on some Mivo 150 models
* `Function+Shift+Size` Observed on some Mivo 250 models
* `Function+Size+t` Unknown model use
* `Function+q+a` then type `qa781206` at the prompt

The diagnostic menu looks similar to the following:

[[images/ms-diag-menu.png]]


### Entering the Hex Viewer
Once in the diagnostic menu, press `Shift+F5` to enter the hex viewer. The F5 key is the right-most rectangular key just under the LCD. The left-most key is known as F1. Pressing the `Back` key at any time will go back to the main diagnostic menu.

The hex viewer looks similar to the following:

[[images/ms-hex-viewer.png]]

Pressing `h` will bring up a very brief help menu.


### Entering Hex Editor Mode
Normally, this is just a hex viewer, allowing one to view contents of the [dataflash](dataflash). However there is a hidden command set that allows for editing and saving the contents of dataflash.

* Press `g` to enter the "goto" command
* Type in exactly `710304x` (the 'x' character will not appear anywhere on screen)
* Press the `Back` key to back out of "goto" popup

It will appear nothing has changed, however the specific string of `710304x` will end up triggering a flag in firmware to allow editing of data. The "goto" command can be reused at any time, it will not clobber the enabling of the editor mode.


#### Using the Hex Editor
The editor can only deal with a single dataflash eraseblock page (256 B) at a time, which is conveniently how the viewer is paged as well. Once the display is set on the correct page, pressing `s` will enter edit mode (note that some units may require `Function+s` to enter edit mode.)

All bytes in the current page can be arbitrarily modified. The cursor can be moved around the page, but the page cannot be changed. Pressing the `Back` key will exit edit mode without saving any of the modifications. Pressing `s` (or `Function+s`) will exit the edit mode and save changes back to dataflash. Once out of edit mode, pages can be changed as needed.

When the editor is opened, it will look similar to the following:

[[images/ms-hex-editor.png]]


### Enabling Apps and Adding the Stage 0 Loader
Once in the hex viewer (with or without editor mode enabled), press `g` to bring up the "goto" box and enter `020000`. This address in dataflash is where information about available apps is located. If the MailStation already has apps installed, there will be data in this page of information. If no apps are installed, then it will likely all be `00`s.

Starting at 0x020000, the data structure looks like the following:

```
020000: nn xx xx xx        <-- App Record Header
020004: xx 00 xx xx xx 18  <-- 1st App Record
02000a: xx 01 xx xx xx 19  <-- 2nd App Record
020010: xx 02 xx xx xx 1a  <-- 3rd App Record
020016: xx 03 xx xx xx 1b  <-- 4th App Record
02001c: xx 04 xx xx xx 1c  <-- 5th App Record
```

Where `nn` is the number of apps, `xx` are bytes that have unknown meanings and are probably best left as 0. The first line is the app header that simply indicates the number of apps that exist. Only 5 apps maximum can be installed at the same time on the MailStation. The following 5 lines are the app records that list the dataflash page number as the second byte, and then the MailStation OS application number as the 6th byte of each line. See the [MailStation Apps](https://github.com/kbembedded/mailstation/wiki/Mailstation-Apps) page for more information on how the MailStation OS uses all of these numbers.

All that matters is that the first dataflash application starts at 0x000000, the second at 0x004000, the third at 0x008000, and so on; and are referenced as application 0x18, 0x19, 0x1a, and so on.

There are three methods to adding the stage 0 `LDR` app to the dataflash:

* [Method A](#method-a) When there are no Apps installed and a new one needs to be added (most common).
* [Method B](#method-b) If there are exiting Apps installed and a new one can be added.
* [Method C](#method-c) If there are existing Apps installed but one must be overwritten, e.g. there are already 5 apps.


#### Method A
If there are no existing apps, then the data starting at 0x020000 is likely completely blank. For this, we will enable only 1 app that will be installed to dataflash address 0x000000.

If not already, [enter the hex editor mode](#entering-the-diagnostic-menu), then "goto" address 0x020000. Press `s` to enter edit mode, and set the following bytes:
```
020000: 01 00 00 00 00 00 00 00  00 18
```
Press `Function+s` to save this data to dataflash. After this, "goto" address 0x000000 and write the [stage 0 loader](#stage-0-loader) to that location.


#### Method B
If there are existing apps, but less than 5 total, it is possible to add another app record and install the stage 0 loader to this location. This method can be tricky, and there is a possibility of data loss if the stage 0 loader is written to the wrong location.

First, "goto" address 0x020000 and take a look at the byte there. If this number is already `05` then you are out of luck and need to use [Method C](#method-c) and replace an app. If this number is less than `05`, then add 1 to it and save this value. Additionally, a new app record may need to be added. See the block below for how new app records should be added and what they should look like. If existing app records have non-zero values in the bytes marked as `xx` below, it is recommended to leave them alone. When adding a new app record, set the `xx` bytes to `00`.
```
020004: xx 00 xx xx xx 18  <-- 1st App Record
02000a: xx 01 xx xx xx 19  <-- 2nd App Record
020010: xx 02 xx xx xx 1a  <-- 3rd App Record
020016: xx 03 xx xx xx 1b  <-- 4th App Record
02001c: xx 04 xx xx xx 1c  <-- 5th App Record
```

If not already, [enter the hex editor mode](#entering-the-diagnostic-menu), then "goto" address 0x020000. Press `s` to enter edit mode, update the byte at 0x020000 to reflect the new app count (add one to the existing value), and add a new app record as shown above as needed. Press `Function+s` to save this data back to dataflash.

For example, the following image shows 2 apps installed. The first byte of `02` would be changed to `03` and then the 3rd app record would need to be added starting at address 0x020010:

[[images/ms-two-apps.png]]

The location to write the new app depends on the app number. The second byte of the app record indicates the dataflash page (16 KiB pages) where the app starts. For example, if the byte at 0x020000 was incremented to `03`, the new app added will use the previously unused 3rd app record. The second byte of the 3rd app record is `02`. Multiply this value by 0x4000 (16 KiB in hex) to get a value of 0x008000. This means the new app needs to be written to 0x008000 in dataflash.

"Goto" this calculated location and write the [stage 0 loader](#stage-0-loader) starting there.


#### Method C
If there are 5 existing MailStation apps (or you just feel like overwriting one) then one of them needs to be overwritten with the stage 0 `LDR` app. If there is no preference as to which app is overwritten, then the 1st app is the easiest. The 1st app location starts at 0x000000. If there is a specific preference, then read through [Method B](#method-b) to calculate where to write the new app. Note that the apps are displayed in the MailStation OS in order of their app records. So when attempting to open an app, the second app from the left matches up with app record 2.

Once the location to write to has been calculated, "goto" this location and write the [stage 0 loader](#stage-0-loader) starting there.


#### Stage 0 Loader
By this point, the app record header and app records would have either been modified or verified to allow a new app to be installed. Also, the hex viewer should have its cursor set to the starting location of the new app. If either one of these have not been done, go back to the [Enabling Apps](#enabling-apps-and-adding-the-loader-app) section and follow one of the three methods listed there.

If not already done, [enter the hex editor mode](#entering-the-diagnostic-menu), and enter the following bytes exactly as listed:
```
0xx000: c3 21 40 12 40 09 40 09  40 01 00 03 00 06 00 4c
0xx010: 44 52 d5 af d3 08 3c d3  07 cd 27 80 b7 28 fa d1
0xx020: c9 cd 12 40 4d cd 12 40  45 11 00 80 cd 12 40 e5
0xx030: af ed 62 39 3c d3 08 ed  a0 e1 ea 2c 40 c3 00 80
```
Press `Function+s` to save this data to dataflash.

When entered as the 1st app for example, the hex viewer should show this data at 0x000000:

[[images/ms-loader-app0.png]]

The above is the binary of the compiled stage 0 loader. At this point, the diagnostic menu can be exited and the Mailstation restarted. Be sure to select "No Clear" when prompted as the unit starts up again. A new app named "LDR" should appear in the menu, either under the "Yahoo!" section, or under "Extras." When run at this point, it will basically lock up the MailStation; removing power or pressing the reset button on the rear is the only way to recover from this. 

When run, the stage 0 loader is expecting data to be sent from a host PC. It receives this data on the parallel port, loads it in to RAM, and begins execution. See some other section of the wiki for more information on the MailStation address space, how apps are run, etc.


## Installing the Stage 2 Loader
With the [stage 0 loader](#stage-0-loader) installed, it is now possible to run programs compiled for the MailStation and uploaded from a host PC. However, the stage 2 loader offers greater flexibility, so lets load that first.

The `mailtransfer` utility will be used for this process. It is available as a binary in `src/host/mailtransfer/mailtransfer.exe` of the mailstation.git repo. It is a 32-bit Windows binary and requires the "inpout32.dll" located in the same directory. `mailtransfer` expects to connect to the Mailstation on lpt0, or rather port 0x378, from Windows.

Note that the port address can be passed as an argument to `mailtransfer`, either `-p` or `--port`. It has been shown that `mailtransfer` will work with PCIe parallel port adapters, these usually lie at a much higher address (0xC010 for example), and passing this address will allow sending data to the MailStation.

Run `make` in the `src/tools/msloader/` folder of mailstation.git. This will produce `msloader-LDR.bin` (among other binaries). The stage 1 binary actually has the stage 2 binary appended to it. This process is necessary since the stage 0 loader loads and executes code from 0x8000, while stage 2 is compiled to run from 0x4000. The reason being that applications compiled to run from 0x4000 follow the MailStation paradigm, and can themselves be loaded to dataflash and run as standard MailStation applications.

* Connect both sides of the [LapLink cable](#laplink-cable) to the host PC and the Mailstation
* Power on the Mailstation
* Open a terminal and run `mailtransfer.exe msload-LDR.bin`
* Run the `LDR` app on the Mailstation
* Press "Enter" in the PC terminal to begin download

The terminal will print the amount of bytes sent as well as the total amount of bytes to be sent. Once the download is complete the MailStation will jump to the start of the program in RAM.

[[images/ms-loader-stage2-menu.png]]

The stage 2 loaded uses `h`, `j`, `k`, and `l` to navigate the menu system. `h` is to jump to the start of the application, `j` will move the cursor down, `k` will move it up, and `l` will execute the option under the cursor.

When first run, it detects it is being run from RAM and offers to self write to dataflash App 0. **Note!** The app that is currently in App 0 will be clobbered! If this is just the stage 0 loader, then this is desired behavior. Future roadmap of the stage 2 loader will allow self-writing to an arbitrary App number. If this process is done, the screen will show a message of success or failure, and will power off when completed. The new application will be labeled `MS Loader` in the MailStation.

The stage 2 loader has a few options, most useful is its ability to load and run. When selected from the main menu, the submenu has options to load and run from 0x8000 and 0x4000. This allows legacy applications (like FyOS, see below) to run from 0x8000, but also be able to load and run compatible binaries from 0x4000. The 0x4000 address is the expected execution location for `mslib` libraries. Loading with the stage 2 loader will also provide an on-screen progress indicator.


## Running MS Loader and Executing Arbitrary Code
This assumes that in the above step, the stage 2 loader was written to App 0 using the self-write feature.

For this example, we will be using FyOS v0.02 to download and run on the MailStation. Run `make` in the `src/demos/FyOS/v0.02/` folder of mailstation.git, this will produce `FyOS-002.bin`. FyOS was written and designed to be executed from 0x8000.

* Connect both sides of the [LapLink cable](#laplink-cable) to the host PC and the Mailstation
* Power on the Mailstation
* Open a terminal and run `mailtransfer.exe FyOS-002.bin`
* Run the `MS Loader` app on the Mailstation
* Navigate to "Load binary and execute..."
* Select "Load to RAM and execute from 0x8000 [...]" (See image below)
* Press "Enter" in the PC terminal to begin download
* The LCD will display a count of expected bytes, and then print a period character every 100 bytes received through the parallel port.

[[images/ms-loader-stage2-loadrun.png]]

The terminal will print the amount of bytes sent as well as the total amount of bytes to be sent. Once the download is complete the MailStation will jump to the start of the program in RAM.