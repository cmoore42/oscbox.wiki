
# Hardware
I decided to go with the "Pi" family of single board computers rather than the Arduino family.
I find the Pis to be easy to powerful, easy to program, and not much more expensive that Arduinos.
I used an Orange Pi Zero.
I liked the fact that it had Ethernet as well as WiFi built in.  Plus, it was cheap (like me).
You could probably also build this project with a Raspberry Pi Zero W, or a Raspberry Pi Zero, or even a full Raspberry Pi 3.
Really what you need are:
* A card that can run some flavor of Linux
* GPIO pins in the standard 2x13 format of the Raspberry Pi
* A USB port

There are two main pieces that the processor has to talk to - the display and the encoders.
The display is a 3.5 inch touchscreen that plugs straight onto the GPIO pins of the Pi.
The encoders use a GPIO expander board from Adafruit which connects to a custom PC board with the encoders mounted to it.

## Parts list
* [Orange Pi Zero from Aliexpress](https://www.aliexpress.com/item/32761500374.html)
* [3.5 inch TFT touchscreen LCD module](https://www.aliexpress.com/item/32707058182.html)
* [Knob caps](https://www.aliexpress.com/item/32861064570.html)
* [Extra tall stacking header](https://www.adafruit.com/product/1112)
* [Adafruit GPIO Expander Bonnet](https://www.adafruit.com/product/4132)
* [Four rotary encoders](https://www.digikey.com/product-detail/en/bourns-inc/PEC11R-4220F-S0012/PEC11R-4220F-S0012-ND/4499661)
* PC board for encoders - see details below.
* [Two 16 pin headers](https://www.digikey.com/product-detail/en/adam-tech/BHR-16-VUA/2057-BHR-16-VUA-ND/9832329)
* Encoder cable assembly
  * [16 conductor ribbon cable](https://www.digikey.com/product-detail/en/3m/3365-16-300/3M157816-5-ND/9478305)
  * [Two 16 pin IDC sockets](https://www.digikey.com/product-detail/en/adam-tech/FCS-16-SG/2057-FCS-16-SG-ND/9832299)
* [Extension cable for display](https://www.ebay.com/itm/26-Pin-2x13-2-54mm-Pitch-Male-Female-26-wire-IDC-Flat-Ribbon-Extension/272698894047)
* Jumper wire for interrupt on the GPIO card
* 3D printed front panel - see [the Enclosure page](https://github.com/cmoore42/oscbox/wiki/Enclosure)
* Enclosure - see [the Enclosure page](https://github.com/cmoore42/oscbox/wiki/Enclosure)
* [USB extension cable](https://www.amazon.com/gp/product/B072FG6R66)

# Encoder PC board
The [encoder board design](https://github.com/cmoore42/oscbox/tree/master/hardware/EncoderBoard) was done in Autodesk Eagle.  The design was sent to (JLCPCB)[http://jlcpcb.com] for manufacture and I had 5 boards back in less than a week.  Cost was $6.80 for the boards plus $16.81 to ship them.

The board serves two purposes - physical support for the encoders, and headers for ribbon cable connections.
There are two connectors on the board - one for the rotary encoders and one for the push button connections for "clicking" the encoders.  I didn't use the second one, but it's there in case I want to use it in the future.

Note:  If you've read this far you may realize that I had to order 5 PC boards for my encoders, but I only used one, so I have four left.  As a reward for reading this far, if you're one of the first 4 people to ask I'll send you one of my blank boards.  Free of charge in the US, outside the US you may have to help cover shipping costs.

# Assembly
** TODO:  Add assembly instructions and pictures **