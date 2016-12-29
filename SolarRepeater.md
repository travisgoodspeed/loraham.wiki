# Solar Repeater Tutorial

This is a quick tutorial to teach you how to build a solar powered
repeater, known in LoRaHam terminology as a Gateway, for extending the
mesh network to your region.  In a typical network, you will place one
of these with a 70cm antenna on your roof to bridge devices inside of
your home to those of your neighborhood.  If a tower exists in your
region, you might aim a 70cm yagi at it to bridge your home to the
wider city.

[[images/repeaters/kk4vcz-15-side.jpg]]

## Bill of Materials

### Adafruit LoRa Modules, Adapters

We strongly recommend that you begin with the [Adafruit Feather M0
RFM69 LoRa Radio 433MHz](https://www.adafruit.com/products/3179)
hardware from Adafruit.  While other RFM69 devices are available, our
project has standardized on this hardware to minimize hassle.

Because this will be the repeater of your network, you will want to
use an external antenna rather than a wire whip.  For this you will
need two more Adafruit products.  Get plenty of the [uFL SMT Antenna
Connector](https://www.adafruit.com/products/1661) because they are
cheap and easy to lose, as well as a [SMA to uFL/u.FL/IPX/IPEX RF
Adapter Cable](https://www.adafruit.com/products/851) for converting
from the tiny uFL connector to a more accessible SMA connector.  Do
*NOT* buy the RP-SMA adapter, which looks similar but is not
appropriate for this project.

### The Antenna

You can use any 70cm antenna for this project, but a few
considerations are in order.  You will want an omni-directional or
ground-plane antenna for general connectivity, but a directional yagi
antenna might be handy if you need to connect to a weak station in a
known direction.

You can choose either a commercial antenna or one of your own.  KK4VCZ
has had great luck with the Harvest Wireless X30, while KC3BVL prefers
to build his own ground plane antennas out of stiff wire and PVC pipe.

For antennas with UHF or PL-259 connectors, you will also need to buy
an appropriate adapter from the SMA connector that will sit at the
edge of your box.

[[images/repeaters/kc3bvl-12.jpg]]

### The Solar Box

You will need a project box and a solar panel, as well as a solar
charging circuit for your repeater.  A nifty way to get both of these
at once is to buy a motion-activated outdoor solar light, which can be
found from any hardware store and many websites.

When buying your solar boxes, pay special attention to the battery
capacity.  Your repeater won't be of any use to you when the battery
is dead, so we strongly recommend getting the largest that you can
find.

[[images/solarlight.jpg]]

## Compiling and Flashing the Firmware

TODO

## Wiring the Feather Board and Antenna

[[images/repeaters/kc3bvl-12-assembly.jpg]]

## Things to Watch For

[[images/repeaters/kk4vcz-15-tall.jpg]]