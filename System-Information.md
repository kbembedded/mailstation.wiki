# Mailstation
Blah blah info about the device, its features, its purpose, its ports, whatever.

## DET1
The DET1 or Mivo 100 models come in a black or white color pattern. They are rectangular and blocky.

**Note: This information has not yet been verified. It has been brought in and reformatted from existing community documentation.**

**Note: This information may not be valid on other Mailstation models. Other models have not been checked and verified.**

### Whole device information
RAM, codeflash, MODEM, LCD, keyboard, etc.

#### Power
Unsorted notes on power input paths. The MIVO-250 schematic (available on the web, not yet on this wiki but it will be at some point) looks to be pretty much the same in terms of the power input pathing on the DET-1. Presumably its the same on every unit.

Units can either be battery powered or powered via DC input adapter.

##### DC input path
The barrel jack is a 2.1/5.5 mm jack, wired for center pin negative, with 9 VDC nominal input. Since this voltage goes through a linear regulator, it is best not to exceed 12 VDC to reduce thermal issues.

If any voltage is present on the barrel jack that exceeds roughly 6 VDC (this might change between different models, number based on MIVO-250 schematic) the battery input is cutoff. DC input goes through a linear regulator to about 6 VDC which goes through a silicon diode. This point, ~5.2 VDC) powers the wake circuit and once the soft power on is asserted, allows this voltage to be fed through the main regulator. The main regulator is a DC/DC step-up/down regulator rated at 500 mA output with its output set to 5 VDC. Thus, the whole system runs on this main 5 V rail.

This regulator also contains low-battery detection hardware that is used on this platform to indicated dead/not present batteries as well as a separate circuit to trip the low voltage indicator.

##### Battery input path
If no DC input on barrel jack, then the battery is connected through a diode via a MOSFET to the point of the circuit which powers the wake circuit. If running on battery and then plugging in, the wake circuit stays powered the entire time so the whole unit will either remain asleep or remain operational when switching from DC to battery or vice versa. The DET-1 uses 3 AA cells in series, so roughly 4.5 VDC (MIVO-250 and potentially others use 4 AA cells). This puts roughly 3.8 VDC in to the main step-up regulator to power the remainder of the system.

###### Battery cutoff
From testing on a DET-1, low battery warning is around 3.7 VDC, whereas critical is around 3.1 VDC. When the battery is critical, the mailstation will automatically power off as well as refuse to fully boot. Both with a message indicating critical battery power. This could be used for re-chargeable batteries potentially.

### Memory Map
The Z80 CPU in the Mailstation has 64 kbyte of address space. This space is divided in to 4x 16 kbyte "slots." Two of the four slots can be assigned to access any of the available device peripherals. These are RAM, Codeflash, Dataflash, LCD, and MODEM. Once a device is set, a "page" of the device can be selected to appear in that slot. This means that any 16 kbyte page of any of the devices can be mapped to these two slots.

* Slot0000 is hardwired to be Codeflash Page 0. This page in the codeflash contains a large amount of low level routines as well as bank switching code.
* Slot4000 can be set to any device peripheral page.
* Slot8000 can be set to any device peripheral page.
* SlotC000 is hardwired to be RAM Page 0. This page contains the stack.

Through observations of the default Mailstation behavior, it appears Slot8000 is normally used for RAM, never Slot4000. Slot4000 sees peripherals swapped in and out as needed.

One of the goals of this project is to run a common Z80 OS, CP/M, on the Mailstation. In order to accomplish this however, the first 16 kbytes of the address space must be RAM as per the CP/M requirements. Slot0000 is hardwired to always be Codeflash Page 0 as this is the startup code and other low-level routines. At some point this must be overcome with a hardware modification to be able to switch Slot0000 to be any arbitrary location.

#### Peripherals
* Userflash
* Codeflash (Most codeflash pages are swapped in to Slot4000, a small few are set up for Slot8000)
* LCD, Left and Right
* MODEM

### CPU Port Definitions
The Z80 CPU has a number of ports which are used for interfacing with I/O or accessing internal features of the CPU.
**Note: Any description that is** _italicized_ **is speculation at this time.**

| Port      | Description                                       |
|-----------|-------------
| 1h        | [Keyboard](#port-1h-keyboard)
| 2h        | [Keyboard, LCD, MODEM, LED](#port-2h-misc)
| 3h        | [ISR Source and Masking](#port-3h-isr)
| 5h        | [Slot4000 Page](#slot-devicepage-select)
| 6h        | [Slot4000 Device](#slot-devicepage-select)
| 7h        | [Slot8000 Page](#slot-devicepage-select)
| 8h        | [Slot8000 Device](#slot-devicepage-select)
| 9h        | [Power & Parallel Port Control](#power--parallel-port-control)
| Ah        | [Power & Parallel Control Direction](#power--parallel-port-control)
| Bh        | [_Unknown_](#port-bh)
| Dh        | [CPU Clock Speed](#port-dh-clock-speed)
| 10h - 1Fh | [RTC](#port-10h-rtc)
| 21h       | [Parallel Port Status](#port-21h-parallel-port-status)
| 26h       | [_MODEM_](#port-26h-modem)
| 28h       | [Caller ID, RAM Mod, Other](#port-28h-misc)
| 29h       | [_Port 28h Direction (May also be MODEM related)_](#port-28h-misc)
| 2Ch       | [Parallel Port Data Direction](#port-2dh-parallel-port-data)
| 2Dh       | [Parallel Port Data](#port-2dh-parallel-port-data)
| 2Fh       | [_RTC Clock Rate Control_](#port-2fh-rtc)

#### Port 1h Keyboard
The keyboard is set up as a scanning matrix with rows and columns. When written with the `out` mnemonic, [keyboard row pins](#pinout) are set according to the table below. When read with the `in` mnemonic, [keyboard column pin](#pinout) values are returned.

Note that rows 8 and 9 appear in [Port 2](#port-2h-misc).

See the [keyboard information](Keyboard-Information) page for detailed hardware information about the keyboard as well as the scancode table.

| Port bit | In                   | Out              |
|----------|----------------------|------------------|
| P1.7     | Column 7 input value | Row 7 output set |
| P1.6     | Column 6 input value | Row 6 output set |
| P1.5     | Column 5 input value | Row 5 output set |
| P1.4     | Column 4 input value | Row 4 output set |
| P1.3     | Column 3 input value | Row 3 output set |
| P1.2     | Column 2 input value | Row 2 output set |
| P1.1     | Column 1 input value | Row 1 output set |
| P1.0     | Column 0 input value | Row 0 output set |

#### Port 2h Misc
Port 2h is multi-purpose. Two bits are always an input, the other six are always output. All the output only bits have their inputs marked with "Undefined." The read behavior of these bits was never actually documented, but likely will just read back the value of the output.

| Port bit | In                   | Out              |
|----------|----------------------|------------------|
| P2.7     | _Unknown_            | LCD Enable       |
| P2.6     | Caller ID Data       | _Undefined_      |
| P2.5     | _Undefined_          | MODEM Power#     |
| P2.4     | _Undefined_          | "New Mail" LED   |
| P2.3     | _Undefined_          | LCD CAS          |
| P2.2     | Caller ID Data Ready | _Undefined_      |
| P2.1     | _Undefined_          | Row 9 output set |
| P2.0     | _Undefined_          | Row 8 output set |

#### Port 3h ISR
_When written (out), the specific bits set mask (unmask?) INT sources. When read (in), returns if the specific INT has been raised_

Bits are out of order below, they are in order of most to least priority. If multiple INTs are raised, they are handled in the order listed.

| Port bit | INT Source |
|----------|------------|
| P3.7     | Caller ID  |
| P3.5     | _RTC_      |
| P3.6     | MODEM      |
| P3.4     | time16     |
| P3.3     | _Undefined_|
| P3.0     | _Undefined_|
| P3.1     | Keyboard   |
| P3.2     | _Undefined_|

#### Slot Device/Page Select
Port 5h and 7h select the 16 KiB page accessed inside the Slot4000 and Slot8000 ranges respectively.

Port 6h and port 8h select the device accessed inside the Slot4000 and Slot8000 ranges respectively.

Device numbers are:
| Num | Device   | Pages |
|-----|----------|-------|
| 0   | Codeflash| 64    |
| 1   | RAM      | 8     |
| 2   | Left LCD | 1     |
| 3   | Dataflash| 32    |
| 4   | Right LCD| 1     |
| 5   | MODEM    | 1     |

#### Power & Parallel Port Control
This port combines parallel port control lines as well as power information for the system. Additionally, the power button state is read from this port.

This port's direction register is Ah. **Note that bits [7:4] should only ever be set as input!**

| Port bit | In                                             | Out              |
|----------|------------------------------------------------|------------------|
| P9.7     | 6 VDC Reg. Output Good (from adapter)          | _Undefined_      |
| P8.6     | 5 VDC Good (from battery)                      | _Undefined_      |
| P9.5     | DC-DC Converter Good (from battery OR adapter) | _Undefined_      |
| P9.4     | Power Button                                   | _Undefined_      |
| P9.3     | SELECT_PRINTER# (pin 17)                       | SELECT_PRINTER# (pin 17) |
| P9.2     | RESET (pin 16)                                 | RESET (pin 16)   |
| P9.1     | AUTOF# (pin 14)                                | AUTO F# (pin 14) |
| P9.0     | STROBE# (pin 1)                                | STROBE# (pin 1)  |

#### Port Bh
This port is unknown but is speculated to be the direction register for port 2h. This is established by the fact that bit 7 of this register causes the LCD to turn off. The DISPOF# signal to the LCD is active low and pulled down. If PB.7 is the direction bit for P2.7, then setting this pin to an input would cause the DISPOF# signal to assert.

However, it has also been observed that bits 3:0 somehow affect LCD display columns (how though?). Since bit P2.3 is LCD CAS, it would be also possible to assume that setting this pin to an input, of which it has no pull resistor, could cause odd column behavior. 

This needs further testing.

#### Port Dh Clock Speed
#### Port 10h RTC
#### Port 21h Parallel Port Status
This port is likely an output only. The only uses seen are inputs to the MailStation CPU. The few calls of OUT to port 21h are all in the middle of binary data streams and not executable code.

| Port bit  | In                 |
|-----------|--------------------|
| P21.7     | BUSY# (pin 11)     |
| P21.6     | ACK (pin 10)       |
| P21.5     | PAPER_OUT (pin 12) |
| P21.4     | SELECT (pin 13)    |
| P21.3     | ERROR (pin 15)     |
| P21.2     | NC                 |
| P21.1     | NC                 |
| P21.0     | NC                 |

#### Port 26h MODEM
#### Port 28h Misc
#### Port 2Dh Parallel Port Data
Port 2Ch is the direction register for the parallel port data pins.

| Port bit | In            | Out           |
|----------|---------------|---------------|
| P2D.7    | DATA7 (pin 9) | DATA7 (pin 9) |
| P2D.6    | DATA6 (pin 8) | DATA6 (pin 8) |
| P2D.5    | DATA5 (pin 7) | DATA5 (pin 7) |
| P2D.4    | DATA4 (pin 6) | DATA4 (pin 6) |
| P2D.3    | DATA3 (pin 5) | DATA3 (pin 5) |
| P2D.2    | DATA2 (pin 4) | DATA2 (pin 4) |
| P2D.1    | DATA1 (pin 3) | DATA1 (pin 3) |
| P2D.0    | DATA0 (pin 2) | DATA0 (pin 2) |

### Pinout
| Pin | Function |
|-----|----------
| 1   | GND
| 2   | RESET#
| 3   | NC (A22)
| 4   | A0
| 5   | A1
| 6   | A2
| 7   | A3
| 8   | A4
| 9   | A5
| 10  | A6
| 11  | A7
| 12  | A8
| 13  | A18
| 14  | A19
| 15  | NC (A21)
| 16  | NC (A20)
| 17  | A9
| 18  | A10
| 19  | A11
| 20  | A12
| 21  | A13
| 22  | A14
| 23  | A15
| 24  | A16
| 25  | A17
| 26  | NC (Dev6 Select#)
| 27  | Dev5 Select# (MODEM)
| 28  | Dev4 Select# (LCD Right)
| 29  | Dev3 Select# (Dataflash)
| 30  | Dev2 Select# (LCD Left)
| 31  | Dev1 Select# (RAM)
| 32  | Dev0 Select# (Codeflash)
|     |
| 33  | 5 V
| 34  | D0
| 35  | D1
| 36  | D2
| 37  | D3
| 38  | D4
| 39  | D5
| 40  | D6
| 41  | D7
| 42  | P1.0 (input) Keyboard Column 0
| 43  | P1.1 (input) Keyboard Column 1
| 44  | P1.2 (input) Keyboard Column 2
| 45  | P1.3 (input) Keyboard Column 3
| 46  | P1.4 (input) Keyboard Column 4
| 47  | P1.5 (input) Keyboard Column 5
| 48  | P1.6 (input) Keyboard Column 6
| 49  | P1.7 (input) Keyboard Column 7
| 50  | P1.0 (output) Keyboard Row 0
| 51  | P1.1 (output) Keyboard Row 1
| 52  | P1.2 (output) Keyboard Row 2
| 53  | P1.3 (output) Keyboard Row 3
| 54  | P1.4 (output) Keyboard Row 4
| 55  | P1.5 (output) Keyboard Row 5
| 56  | P1.6 (output) Keyboard Row 6
| 57  | P1.7 (output) Keyboard Row 7
| 58  | P2.0 (output) Keyboard Row 8
| 59  | P2.1 (output) Keyboard Row 9
| 60  | P2.2 (input) Caller ID FSK Data Ready
| 61  | P2.3 (output) LCD CAS#
| 62  | XTAL CPU Clock
| 63  | XTAL CPU Clock
| 64  | GND
|     |
| 65  | 5 V
| 66  | NC (VOSC, TP on bottom of PCB)
| 67  | NC (TSPCE)
| 68  | NC (TSPWR)
| 69  | P21.7 (input) Printer Status Busy
| 70  | P21.6 (input) Printer Status ACK
| 71  | P21.5 (input) Printer Status Paper End
| 72  | P21.4 (input) Printer Status Select
| 73  | P21.3 (input) Printer Status Error
| 74  | P21.2
| 75  | NC (P21.1)
| 76  | NC (P21.0)
| 77  | P28.0 (output) MODEM reset#
| 78  | P28.1 (output) Force power circuit off
| 79  | P28.2 (outout) Caller ID Data Clock (originally thought to be P28.1) NC on some
| 80  | P28.3 (output) Caller ID Rleep/Reset ? (originally thought to be P28.2) NC on some
| 81  | P28.4 (output) Caller ID FSK/DTMF (originally thought to be P28.3) NC to TP on bottom of PCB
| 82  | P2.4 (output) New Mail LED
| 83  | P2.5 U606 (4 terminal device, 2 connection to phone line, may be ring detect)
| 84  | P2.6 (input) Caller ID Data NC on some
| 85  | P2.7 (output) LCD Enable
| 86  | TEST (GND)
| 87  | NC (D11?)
| 88  | NC (D12?)
| 89  | NC (D13?)
| 90  | NC (D14?)
| 91  | NC (FP?)
| 92  | NC (LP?)
| 93  | NC (FR?)
| 94  | NC (SCP?)
| 95  | RC OSC (Unknown function)
| 96  | RC OSC (Unknown function)
|     |
| 97  | GND
| 98  | NC (IRCLK)
| 99  | NC (BZCLK)
| 100 | NC (RX)
| 101 | NC (TX)
| 102 | P2D.0 Printer Data 0
| 103 | P2D.1 Printer Data 1
| 104 | P2D.2 Printer Data 2
| 105 | P2D.3 Printer Data 3
| 106 | P2D.4 Printer Data 4
| 107 | P2D.5 Printer Data 5
| 108 | P2D.6 Printer Data 6
| 109 | P2D.7 Printer Data 7
| 110 | P9.0 Printer Control Strobe
| 111 | P9.1 Printer Control Autofeed
| 112 | P9.2 Printer Control Init
| 113 | P9.3 Printer Control Select
| 114 | P9.4 Power Button
| 115 | P9.5 Low Battery (Below 1.22 V)
| 116 | P9.6 Battery Above 3.3 V
| 117 | P9.7 External Power Supply Connected
| 118 | NC (IOSC)
| 119 | VOUT (Looks like POR controller?)
| 120 | MODEM IRQ# (K5INT)
| 121 | RTCRQ (RTC interrupt wake?)
| 122 | Caller ID IRQ# NC on some (INT1)
| 123 | CNMI (Connected to VDD)
| 124 | Write Strobe#
| 125 | Read Strobe#
| 126 | XTAL RTC
| 127 | XTAL RTC
| 128 | 5 V

TODO:
* Add "Initial state" for IO ports where useful (e.g. Speed control)