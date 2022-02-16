# Internal Rechargeable Battery
**Note! This is still a work in progress**

This mod is intended to add an internal LiPo battery, that can be recharged via the MailStation's 9 VDC input jack. This mod is easily reversible, unobtrusive, and fairly simple to perform. If you are not already familiar with the power input paths of the MailStation, the [System Information](System-Information#power) page for more details.

This was tested with a single LiPo cell nominally 3.7 VDC. Using multiple cells or different voltages may require some tweaking. A LiPo 3.7 V cell works well because this voltage can be fed in to the normal AA battery input (just don't also try to wire this in parallel to rechargeable cells) through the boost regulator and most LiPo battery discharge curves end at around 3.0 V while the MailStation will refuse to operate below 3.1 VDC. Using the 9 VDC input jack on the MailStation has the drawback of reducing the maximum charge current (details below). In the case of not wanting to use the usual wall-wart to plug in to the MailStation, this could also be modified to add an externally accessible USB receptacle for power input. The theory of operation for this would still be the same, 3.7 V nominal cell voltage directly in to the MailStation battery input.

Blah blah, details here

used https://www.adafruit.com/product/2465 because I had it laying around. This has built-in boost regulator that is not needed or used for this. Can likely get more cost effective board without regulator. Low voltage cutoff would be a nice safety to have. However, the MailStation does a good job of this already.

and https://www.adafruit.com/product/261 NOTE! The polarity of this connector is reversed frm what the MailStation uses for the battery compartment. I just reversed the pins in the socket. If you can make a 2 pin JST cable or have another one lying around, it should likely fit.

Using the 9 VDC input jack.
D310 Cathode provides ~5.2 VDC which is safe input for most lithium cell charger circuits. The 9 VDC input jack runs through a linear regulator at 6 VDC output and then through a silicon diode. The linear regulator is rated for 1 A, but I strongly recommend limiting charge current of the cell from this to 250 mA. The power input path was designed for bursts of ~300 mA draw while the MODEM is in operation. Derating this to 250 mA continuous for LiPo charging is a safe number in my observations and testing. The linear regulator gets a bit warm, but still passes the finger test (can hold a finger on it for 5 seconds). Ground I just tacked on to the end of the barrel jack (which is very weirdly center pin negative).

LiPo cell connects to charger, and then JST connector from charger to MailStation battery input. Note polarity of this connector! It is reverse from most LiPo cells and either needs to be wired backward or pull out and swap the pins in the plug.

Some future ideas might be to pick up a lithium rechargeable cell in a 14500 size @ 3.7 V nominal, and two AA battery pass through cells, and then run the JST connector from the battery compartment through a lithium cell charge controller and then in to the MailStation battery input connector. Again, be sure to watch polarity of the JST connectors when doing this as the MailStation JST connectors are reverse polarity from most LiPo cells!