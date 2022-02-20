**Note!** Perform these mods at your own risk! I've tried to document them as best as possible but I've not seen every hardware iteration nor can I do anything to prevent errors during installation.

Please reach out to me on the [MailStation groups.io page](https://groups.io/g/mailstation) if you have any questions or to let me know if you've done these or any other mods!

# Internal Rechargeable Battery
This mod is intended to add an internal LiPo battery that can be recharged via the MailStation's 9 VDC input jack. This mod is easily reversible, unobtrusive, and fairly simple to perform. If you are not already familiar with the power input paths of the MailStation, see the [System Information](System-Information#power) page for more details.

This was tested with a single LiPo cell that was nominally 3.7 VDC. Using multiple cells or different voltages may require some tweaking. A LiPo 3.7 V cell works well because this voltage can be fed in to the normal MailStation battery input through the boost regulator. Don't attempt to wire this mod in parallel to any other non-rechargeable cells. Most LiPo battery discharge curves end at around 3.0 V while the MailStation will refuse to operate below 3.1 VDC. Using the 9 VDC input jack on the MailStation for charging has the drawback of reducing the maximum charge current, but keeps the installation clean and fully self-contained.

## Parts List
The parts used here were chosen because I had them on-hand.

* https://www.adafruit.com/product/2465 This has built-in boost regulator that is not needed or used for this mod. Can likely get more cost effective charge circuit without a boost regulator. Low voltage cutoff would be a nice safety to have, however, the MailStation does a good job of this already. This specific board needed a modification to reduce the maximum charge current of the LiPo cell to 250 mA. The following resistor can be changed to modify the charge current:

    [[[/images/Adafruit-LiPo-charger-mod.jpg|width=400px]]](https://raw.githubusercontent.com/wiki/kbembedded/mailstation/images/Adafruit-LiPo-charger-mod.jpg)

    _(Image Copyright Adafruit)_

    It was replaced with a 4k75 ohm resistor for slightly under 250 mA charging. The maximum charge current of this charge controller is determined by the value of the resistor:
    ```
    1000 / R ohms = Imax mA
    ```

    The resistor on this PCB is an 0805 package, though an 0603 package resistor will work in a pinch.

* https://www.adafruit.com/product/261 To connect the charger output to the MailStation battery input. NOTE! The polarity of this connector is reversed from what the MailStation uses for the battery compartment. I just reversed the pins in the socket. If you can make a 2 pin JST cable or have another one lying around, it should likely fit. Also note that the wires here are stranded 26 ga. and are real easy to over-flex and break. I would suggest soldering the wires and then securing them down with electrical tape. I would also recommend larger gauge wires if you have them.

* I'm unsure the source of the LiPo cell used, but it is a small flat pouch rated for 2000 mAH @ 3.7 VDC nominal. Estimated on-time with this battery is about 60 hours at full clock speed and closer to 100 hours at lower clock speeds. This is roughly the same on-time as 3x AA alkaline cells normally.

## Installation
Ground can be connected to the end of the barrel jack (which is center pin negative). I ran this around the edge of the case to avoid the battery compartment since I found wires can interfere with it.

Power input to charger is soldered to the cathode of D310 which can provide ~5.2 VDC @ 500 mA (see notes below). This wire was then run around the edge of the case to avoid the battery compartment.

[[[/images/ms-mod-battery-input0.JPG|width=400px]]](https://raw.githubusercontent.com/wiki/kbembedded/mailstation/images/ms-mod-battery-input0.JPG) [[[/images/ms-mod-battery-input1.JPG|width=400px]]](https://raw.githubusercontent.com/wiki/kbembedded/mailstation/images/ms-mod-battery-input1.JPG)

Solder the JST connector leads to the charger. This JST connector is going to plug in to where the batteries normally do in the MailStation. Because of this, be sure to check polarity and either swap pins or solder the leads to the charger for the correct polarity. Getting this backward may damage the MailStation! On the charger used here, ground is soldered to `G` or `GND` while power is soldered to `Vs` (written as `Vsh` on the bottom of the PCB). Specifically, this is the "shared output" of this charger, meaning when on battery power only, `Vs` outputs battery voltage. However if external input is provided to the charger, then the charger voltage is output here (see notes below).

Solder power and ground input to the charger. Ground would be soldered to `G` or `GND` (whichever the output power above was not wired to), and power input would be soldered to the `USB` connection. Do not connect to the `5V` pin as this is boosted 5 VDC out from the charger!

[[[/images/ms-mod-battery-charger.JPG|width=400px]]](https://raw.githubusercontent.com/wiki/kbembedded/mailstation/images/ms-mod-battery-charger.JPG)

I recommend desoldering the `PWR` LED. This would be always on so long as the battery is connected or external power input is connected. Removing this saves a 5 mA constant draw on the battery.

At this point, I would recommend putting electrical tape on the bottom of the charger PCB to reduce the risk of shorts. Be sure to cut any wires sticking out to reduce the chances of the leads piercing the tape. I placed the charger PCB at the very bottom of the unit near the keyboard ribbon cable snaking the output JST connector under the keyboard ribbon and connecting it to the MailStation battery input. The battery itself was tucked in the corner behind the speaker (the speaker was previously removed on my unit) and the connector also snaked under the keyboard ribbon cable. While not necessary, I would suggest securing the charger PCB and battery in place.

The charger PCB location and orientation were chosen based on available room and visibility of the status indicator LEDs through the battery compartment.

[[[/images/ms-mod-battery-whole.JPG|width=400px]]](https://raw.githubusercontent.com/wiki/kbembedded/mailstation/images/ms-mod-battery-whole.JPG)

### Installation Notes
* D310, as far as I can tell, should be correct in every design. If you are unsure, or somehow do not have a D310 component, checking this with a voltmeter is the way to go. You need to trace the 9 VDC power input path, through its regulator, and hopefully to a large diode immediately after it. D310 in this use case has been observed in a DET-1, but also the Mivo250 schematic appears to use the same part designations and components. Because of this, it is likely that from the first production units, at least through the Mivo250 model, have this diode and can be tapped in to for this purpose.

* D310 Cathode provides ~5.2 VDC which is safe input for most lithium cell charger circuits. The 9 VDC input jack runs through a linear regulator at 6 VDC output and then through a silicon diode. The linear regulator is rated for 1 A output, but I strongly recommend limiting charge current of the cell to 250 mA. The power input path was designed for bursts of ~300 mA draw while the MODEM is in operation. Derating this to 250 mA continuous for LiPo charging is a safe number in my observations and testing. The linear regulator gets a bit warm, but still passes the finger test (i.e. can hold a finger on it for 5 seconds). 

* In theory, using `Vs` for the charger output to the MailStation battery is preferred over using a direct battery connection. `Vs` is the battery charger circuit output. A direct battery connection may cause unwanted inductance and capacitance on the line that would interfere with battery charging. The MCP73871 datasheet specifically calls out using the charger output rather than battery direct connection as a way to reduce charge/discharge cycles and to allow for proper charge termination. Use direct battery output at your own risk. The higher voltage output when external power input is connected is not an issue for the MailStation. One, the battery power path on the MailStation is disabled if the 9 VDC input is connected. And two, this voltage would be slightly less than ~5.2 VDC which is a safe and valid input to the main buck/boost regulator since that same ~5.2 VDC from 9 VDC input would be fed in to that same regulator.

## Further Ideas/Remixes
* There is plenty of room in the case and it would likely be possible to install a panel mount USB C receptacle that could be connected to the charger as opposed to using the 9 VDC input. This would allow for faster charging, as well as compatibility with modern chargers. The installation of this likely would not preclude using the 9 VDC input either. It is NOT recommended to connect the 9 VDC input to the charger circuit if also using USB in this manner as this will very likely cause issues.

* Should be able to use a lithium rechargeable cell in a 14500 size @ 3.7 V nominal with two AA battery pass-through cells. Run the JST connector from the battery compartment through a lithium cell charge controller and then into the MailStation battery input connector. This would remove the requirement of trying to stash a cell inside the body of the MailStation. Again, be sure to watch polarity of the JST connectors when doing this as the MailStation JST connectors are reverse polarity from most LiPo cells! Also, be sure to not put non-rechargeable cells in the battery compartment if this mod is done.


# Parallel Port Power Injection
**This is still in theory/testing phase**

Need to find max output on boost regulator.

WiFiStation's ESP8266 should not draw more than 170 mA peak during wifi stuff, so this should be plenty safe at 5 V input.