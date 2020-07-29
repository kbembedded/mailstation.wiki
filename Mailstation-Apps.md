All objects in Mailstation are considered Apps. User downloadable ones (via connected services) are called "Channels" in the Mailstation nomenclature. All apps are referenced as a number (tested with 2.54 Firmware):

| App. Number | Object/Tool/Utility/Whatever |
|-------------|------------------------------|
| 0x0         | Home Menu?                   |
| 0x1         | Inbox                        |
| 0x2         | Outbox                       |
| 0x3         | New Email                    |
| 0x4         | Address Book                 |
| 0x5         | Extras?                      |
| 0x6         | Calculator                   |
| 0x7         | Calendar                     |
| 0x8         | Users                        |
| 0x9         | Settings                     |
| 0xA         | Sent Mail                    |
| 0xB         | New User                     |
| 0xC         | Display Startup Logo? (doesn't appear to be a reset, might be screensaver?) |
| 0xD         | Get Email                    |
| 0xE         | Scan Memory Data - Reset System Data |
| 0xF         | Calendar/Set Time            |
| 0x10        | Yahoo! (Dedicated Channels App) (Seems to work on non-"Y" firmware in at least 2.54) |
| 0x11-0x17   | Hang?                        |
| 0x18        | Channel 0                    |
| 0x19        | Channel 1                    |
| 0x1A        | Channel 2                    |
| 0x1B        | Channel 3                    |
| 0x1C        | Channel 4                    |
| 0x1D        | Hang?                        |

## Trivia

Since pretty much everything in the firmware is an app, these can be copied to dataflash as a Channel. e.g. The "Calculator" app, starts on CFp19 (0x4C000). If the DF is set up to have Channel 0 set up, and the first page of DF has the whole 16kbytes from CF copied to it, the calculator can be launched as a Channel. It functions just the same, including the quirk of it writing SOMETHING to DF on every button press. HOWEVER! The app name and icon are not rendered properly. This means that the CF firmware stores the icon and text in a different format than Channels do.