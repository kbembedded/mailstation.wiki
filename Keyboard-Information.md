Table of Contents
=================

   * [Mailstation Keyboard Information](#mailstation-keyboard-information)
      * [DET1](#det1)
         * [DET1 Keyboard Matrix](#det1-keyboard-matrix)
         * [DET1 Keyboard Cable Pinout](#det1-keyboard-cable-pinout)
         * [DET1 Keyboard Input](#det1-keyboard-input)
            * [DET1 Keyboard Scancodes](#det1-keyboard-scancodes)
            * [DET1 Key State](#det1-key-state)
            
# Mailstation Keyboard Information

This readme contains documentation on the Mailstation keyboard. The matrix layout, pinouts, and scancodes can be found below for specific models of Mailstation.

## DET1
The DET1 or Mivo 100 models come in a black or white color pattern. They are rectangular and blocky.

The keyboard is a 74-key American English QWERTY keyboard that is scaled to just under the size of a common Netbook style laptop. It has a tight layout and some non-standard key locations for control keys. It also features a number of special keys such as "Get E-Mail", Power, "Check Spelling", a dedicated "@" key in addition to shift+2, "Back", and "Main Menu". A "Fn" or "Function" key (the text varies on DET1 units) is also present, but it only has an effect with 4 keys. A valid keystate is generated for Fn+\<any other key\>. There are also five context sensitive hardware buttons directly under the LCD screen. These are commonly refered to as F1 though F5. While the "Get E-Mail" key is not within the keyboard envelope, it is still a part of the keyboard matrix. The Power button is a special case, it is wired directly to an IO port. Some firmware magic is used to generate a scancode outside of the normal keyboard matrix.
  
The keys are a membrane style that tab-lock in to place. The keys on the white DET1 units seem to be tapered like a modern desktop keyboard, whereas the black models have a flat top that more resembles Chiclet style keys. Both are pretty tough to type on due to the space, however the tapered keys of the white models reduce incorrect key touches.
  
It has also been observed that there exists white DET1 units with off-white keyboards that are of a similar Chiclet style rather than tapered keys.
  
---
### DET1 Keyboard Matrix
**Note: This information has not yet been verified. It has been brought in and reformatted from existing community documentation.**

**Note: This matrix table may not be valid on other Mailstation models. Other models have not been checked and verified.**

The ["\<Key\>"] notation below lists the alternate key function when "Fn" is held when the key is pressed.

|           | Col 7               | Col 6        | Col 5                | Col 4  | Col 3 | Col 2   | Col 1  | Col 0         |
|:---------:|:-------------------:|:------------:|:--------------------:|:------:|:-----:|:-------:|:------:|:-------------:|
| **Row 0** | F5                  | F4           | F3                   | F2     | F1    | "Print" | "Back" | "Main Menu"   |
| **Row 1** | "PgUp" ["Prev"]     | "Get E-Mail" | "Check Spelling"     | "Size" | @     |         |        |               |
| **Row 2** | 7                   | 6            | 5                    | 4      | 3     | 2       | 1      | \` (Backtick) |
| **Row 3** | "PgDn" ["Next"]     | \            | "Delete" (Backspace) | =      | -     | 0       | 9      | 8             |
| **Row 4** | u                   | y            | t                    | r      | e     | w       | q      | "Tab"         |
| **Row 5** | "Enter"             | '            | ;                    | ]      | \[    | p       | o      | i             |
| **Row 6** | j                   | h            | g                    | f      | d     | s       | a      | "Caps Lock"   |
| **Row 7** | Right Arrow ["End"] | Down Arrow   | Up Arrow             | /      | .     | ,       | l      | k             |
| **Row 8** | m                   | n            | b                    | v      | c     | x       | z      | Left Shift    |
| **Row 9** | Left Arrow ["Home"] | Right Shift  |                      |        | Space |         |        | Fn / Function |


---
### DET1 Keyboard Cable Pinout
**Note: This information has not yet been verified. It has been brought in and reformatted from existing community documentation.**

**Note: This pinout may not be valid on other Mailstation models. Other models have not been checked and verified.**

| Pin | Signal |
|:---:|:------:|
| 1   | Row 0  |
| 2   | Row 2  |
| 3   | Col 1  |
| 4   | Row 4  |
| 5   | Col 2  |
| 6   | Row 6  |
| 7   | Col 3  |
| 8   | Row 8  |
| 9   | Col 4  |
| 10  | Row 1  |
| 11  | Row 9  |
| 12  | Col 5  |
| 13  | Row 3  |
| 14  | Col 6  |
| 15  | Row 5  |
| 16  | Col 7  |
| 17  | Row 7  |
| 18  | Col 0  |

---
### DET1 Keyboard Input
There are two 8-bit values used to determine exactly how a key event should be interpreted. The gathering these two bytes is handled by the Mailstation firmware routines; see Firmware documentation for more information.

#### DET1 Keyboard Scancodes
The first 8-bit value is the scancode, it identifies a specific key that has changed state. Below is the recorded scancodes generated by each keyboard key. For ease of lookup, the columns are sorted by keyboard keys, left-to-right, top-to-bottom on the actual keyboard. Power and "Get E-Mail" being bastards, they are simply listed first. Split in to two columns to try and take up less page space.

| Key                  | Scancode |   | Key                  | Scancode |
|----------------------|:--------:|---|----------------------|:--------:|
| Power                | 0x0F     |   | o                    | 0x51     |
| "Get E-Mail"         | 0x16     |   | p                    | 0x52     |
| "Main Menu"          | 0x00     |   | \[                   | 0x53     |
| "Back"               | 0x01     |   | \]                   | 0x54     |
| "Print"              | 0x02     |   | \\                   | 0x36     |
| F1                   | 0x03     |   | "PgDn"               | 0x37     |
| F2                   | 0x04     |   | "Caps Lock"          | 0x60     |
| F3                   | 0x05     |   | a                    | 0x61     |
| F4                   | 0x06     |   | s                    | 0x62     |
| F5                   | 0x07     |   | d                    | 0x63     |
| @                    | 0x13     |   | f                    | 0x64     |
| "Size"               | 0x14     |   | g                    | 0x65     |
| "Check Spelling"     | 0x15     |   | h                    | 0x66     |
| \` (Backtick)        | 0x20     |   | j                    | 0x67     |
| 1                    | 0x21     |   | k                    | 0x70     |
| 2                    | 0x22     |   | l                    | 0x71     |
| 3                    | 0x23     |   | \;                   | 0x55     |
| 4                    | 0x24     |   | \'                   | 0x56     |
| 5                    | 0x25     |   | "Enter"              | 0x57     |
| 6                    | 0x26     |   | Left Shift           | 0x80     |
| 7                    | 0x27     |   | z                    | 0x81     |
| 8                    | 0x30     |   | x                    | 0x82     |
| 9                    | 0x31     |   | c                    | 0x83     |
| 0                    | 0x32     |   | v                    | 0x84     |
| -                    | 0x33     |   | b                    | 0x85     |
| =                    | 0x34     |   | n                    | 0x86     |
| "Delete" (Backspace) | 0x35     |   | m                    | 0x87     |
| "PgUp"               | 0x17     |   | ,                    | 0x72     |
| "Tab"                | 0x40     |   | .                    | 0x73     |
| q                    | 0x41     |   | \/                   | 0x74     |
| w                    | 0x42     |   | Right Shift          | 0x96     |
| e                    | 0x43     |   | Up Arrow             | 0x75     |
| r                    | 0x44     |   | Fn / Function        | 0x90     |
| t                    | 0x45     |   | Space                | 0x93     |
| y                    | 0x46     |   | Left Arrow           | 0x97     |
| u                    | 0x47     |   | Right Arrow          | 0x77     |
| i                    | 0x50     |   | Down Arrow           | 0x76     |

#### DET1 Key State
The secont 8-bit value is the key state, it represents if a key was pushed or released, as well as any modifier keys that are in effect.

| Bit | Meaning                                            |
|:---:|----------------------------------------------------|
| 7   | Set if Fn/Function was held when key was toggled.  |
| 6   | Set if either Shift was held when key was toggled. |
| 5   | Set if Caps Lock was enabled when key was toggled. |
| 4   | N/A                                                |
| 3   | N/A                                                |
| 2   | N/A                                                |
| 1   | N/A                                                |
| 0   | Set if key was pressed, clear if key was released. |
