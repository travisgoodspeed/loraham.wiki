# LoRaHam Protocol

A simple description of the protocol is available in the README of the
main project, but here are some more details that might be handy.

Behaviors described here as optional might not yet be implemented in
our reference designs, or in your own code, but that is generally okay
so long as compatibility is maintained.  The bare minimum to
participate in the network is the ability to transmit a simple beacon
frame as one line of ASCII text.

## Basics of the Protocol

A Beacon is just a transmitter, and nothing else.  It doesn't receive
packets, but one every five or more minutes, it will transmit a quick
burst with a voltage, a sequence number, and maybe another sensor
reading.  A beacon's packet is addressed to the callsign "BEACON" from
its own callsign, which is followed by a suffix.  Comments can come
later.  For example, this is my solar powered beacon that won't
transmit on low voltage.

```
BEACON KK4VCZ-16 VCC=3.718945 count=437 Solar. No TX on low voltage.
```

These messages are then repeated by Gateways, which you might also
call a Digipeater.  Gateways are optionally connected to the Internet,
in order to share their packets with the wider world.  When a gateway
transmits a packet, it appends a second line addressed to `RT`
(retransmit) from its own callsign and optional observations of the
received signal strength.  In this example, `KK4VCZ-16` is the Beacon
and `KM4BBD-10` is the Gateway.

```
BEACON KK4VCZ-16 VCC=3.718945 count=437 Solar. No TX on low voltage.
RT KM4BBD-10 rssi=-46
```

Finally, you might want to use a LoRaHam network for your own personal
messages on an interactive Terminal.  In this case, you will send the
initial packet in the form of ``DESTINATION SOURCE Text``.  So when
`KK4VCZ` sends a message to `KC3BVL`, it'll look like this.

```
KC3BVL KK4VCZ Hey Jim, it's Travis.  Care for a beer?
```

The packet might be retransmitted by a gateway or two, so when Jim
(`KC3BVL`) receives the packet, it might look like the following if
repeated by `KM4BBD-10` and `AB3XL-13`.  Note that the first line is
unchanged, and also that you can graph the path that the packet took
by looking at the later lines.

```
KC3BVL KK4VCZ Hey Jim, it's Travis.  Care for a beer?
RT KM4BBD-10 rssi=-46
RT AB3XL-13 rssi=-80 VCC=3.89
```

The extra lines are added in order, so the packet went from `KK4VCZ`
to `KM4BBD-10` to `AB3XL-13` to `KC3BVL`.  Just like on the first
line, the destination is always listed first and the source listed
second.


## Physical Layer

TODO


## Postel's Robustness Principle

The code examples provided in this project are just examples, but they
illustrate enough that you ought to be able to build your own
repeaters, beacons, and similar stations.  When implementing your own
devices, you should strive at all times to be liberal in the packets
that you accept and conservative in the complexity of the packets that
you send.

## Packet Types and Priorities

There will be times when a repeater cannot carry all the traffic that
is sent to it, and in these cases it might prioritize the packets so
that the less important ones are dropped.  In general, packets
should be prioritized in roughly this fashion:

The highest priority packets are text messages between human
operators, whose callsigns have no suffixes.  Never automate the
sending of packets like this, as it might be confused for live
traffic.

```
KC3BVL KK4VCZ Hey Jim, let's get a beer.
```

Beacons are sent to the special sign BEACON.  They should be passed if
possible, but a repeater may drop them if it is low on battery power
or believes the airspace to be congested.  Beacons should not be
transmitted more than once every ten minutes, as they consume not just
their own battery power, but also that of the repeaters.

```
BEACON KK4VCZ-21 VCC=3.7 count=1337 Solar powered beacon.
```

Other packet priorities might be created in the future, in the form of
special destination addresses.  For example, we might support IP/Port
pairs for UDP forwarding to the Internet.  Please do not make up your own
special destination types, as they might complicate future parsing.
