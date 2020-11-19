   * [Mailstation LCD](#mailstation-lcd)
      * [DET1](#det1)
         * [LCD Information](#lcd-information)
         * [LCD Cable Pinout](#lcd-cable-pinout)
         * [LCD Operation](#lcd-operation)
         * [Trivia](#trivia)

# Mailstation LCD

## DET1

**Note: The following information has not yet been verified. It has been brought in and reformatted from existing community documentation.**

**Note: This information may not be valid on other Mailstation models. Other models have not been checked and verified.**

### LCD Information

The DET1 or Mivo 100 models come in a black or white color pattern. They are rectangular and blocky.

The LCD is a 320x128 monochrome display with analog contrast adjustment via a dial potentiometer on the side of the unit. Internally, the LCD actually consists of 2 160x128 pixel panels that are pressed together. Each half is selected by one of the pins of the interface cable.

Each half is comprised of 20 columns, 0x0 through 0x13, with column 0x0 being the rightmost column. Each column is 8 pixels wide by 128 pixels tall. 

In a column, each 8 pixel wide row is represented by a single byte; the least-significant bit being the leftmost pixel in the row. Rows in a column are addressed from top to bottom starting at address 0x38, through 0xB7 for a toal of 128 bytes per column.

### LCD Cable Pinout

A7:A0 are used for row addressing. They are "Don't Care" when selecting column.

D7:D0 are used for pixel data when accessing a row. They are column address when selecting a column.

| Pin | Signal Name  | MS Interface |
|:---:|--------------|--------------|
| 1   | GND          |              |
| 2   | Contrast     |              |
| 3   | 5.2 V        |              |
| 4   | 5 V          |              |
| 5   | 5 V          |              |
| 6   | Disp_Enable  | [Out P2.7](System-Information#port-2h-misc)     |
| 7   | Left_Sel#    | [Device 0x2](System-Information#slot-devicepage-select)   |
| 8   | Col_Add_Sel# | [Out P2.4](System-Information#port-2h-misc)     |
| 9   | Write#       |              |
| 10  | Right_Sel#   | [Device 0x4](System-Information#slot-devicepage-select)   |
| 11  | A0           |              |
| 12  | A1           |              |
| 13  | A2           |              |
| 14  | A3           |              |
| 15  | A4           |              |
| 16  | A5           |              |
| 17  | A6           |              |
| 18  | A7           |              |
| 19  | D0           |              |
| 20  | D1           |              |
| 21  | D2           |              |
| 22  | D3           |              |
| 23  | D4           |              |
| 24  | D5           |              |
| 25  | D6           |              |
| 26  | D7           |              |
| 27  | GND          |              |
| 28  | GND          |              |

### LCD Operation

**TODO: Create a waveform diagram to make this easier to understand**

Data is written to LCD RAM a column at a time. A column is selected by asserting the left or right half select, writing the column address with the column register select asserted, and then deassert the register select. Any arbitrary row in a column can be written to by setting the row address and row data. In order to write data in a different column the column select process must occur again.

### Trivia

During normal firmware operation, the LCD is buffered in RAM starting at RAMp00+0x10 though RAMp00+0x140F. Since RAMp00 is always mapped to SlotC000, the LCD buffer is located at 0xC010 through 0xD40f. This has been only verified in firmware 2.54 but is likely valid across most firmware versions. The RAM buffer is in the order of columns arranged left to right. As the LCD is arranged in columns with each byte being 8 px of data, column 0 is bytes 0x10-0x8F, column 1 is 0x90-0x10F, etc. 

During normal firmware operation, the LCD seems to be fully refreshed from its RAM buffer once every interrupt cycle. However the RAM buffer is only updated as needed. For example, on the home screen, the battery status, time, and date are updated in the RAM buffer once every cycle (or maybe every few cycles, not sure yet). When using the arrow keys to change selected icon, this only inverts the colors in the respective square. Corrupting the buffer data and then navigating the home menu just inverts or un-inverts the corruption. The buffer is not redrawn until the home menu is re-entered.

The LCD halves appear as two separate LCD panels, there are no acknowledge lines from the LCD, and the left and right select signals are separate and not an inversion of each other. This means it could be possible to write to both halves at the same time, writing copies of the same thing to each side. However, the left and right sides are separate "devices" in the Mailstation meaning they are placed in the slot4000 and slot8000 devices. This creates a limition where only a single half can be written at a time. Shame, since this could be used with some clever application to speed up table/frame drawing.

While the row addressing is 0x38 through 0xB7, it appears that 0x00 through 0xEF are fully readable and writable. The non-visible rows could be used as volatile RAM, adding another 4480 bytes across 112 non-visible rows through all 40 columns.
