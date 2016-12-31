# Server Infrastructure

While LoRaHam networks are designed to run without depending upon the
Internet, some regional networks have been joined to our server for
record keeping and experimentation.  You are welcome to access this
infrastructure, so long as you do so politely and without creating a
burden on our limited resources.

## Finger Daemon

We run a server for the [Finger
Protocol](https://en.wikipedia.org/wiki/Finger_protocol) as defined by
RFC 742.  This server is designed to quickly show you the last ten
unique packets that concern a particular callsign, as either the
transmitter or the recipient.  Only the packet itself with a timestamp
will be shown, and the timezone is always UTC.

You can query this server from a Unix command line like so.

```
loraham% finger BEACON@loraham.org
BEACON KK4VCZ-16 VCC=3.912305 count=11150 Solar. No TX on low voltage. RT
BEACON KC3BVL-10 monitor 147.570 FM VCC=4.041 count=305 uptime=89439
BEACON KK4VCZ-01 PocketCHIP Terminal VCC=4.150 count=1595 uptime=934212
BEACON KK4VCZ-12 M0 8000mAh Solar VCC=3.718 count=1310 uptime=767777
BEACON KK4VCZ-18 VCC=4.170117 count=4662 uptime=-1107838856
BEACON KD2JHL-10 VCC=3.912305 count=5446 Solar. No TX on low voltage. RT
BEACON KK4VCZ-16 VCC=3.918750 count=11151 Solar. No TX on low voltage. RT
BEACON KK4VCZ-22 VCC=4.105664 count=3282 uptime=1926516
BEACON KK4VCZ-15 mAh=4400 32U4 VCC=4.041 count=2877 uptime=1688625
BEACON KC3BVL-10 monitor 147.570 FM VCC=4.041 count=306 uptime=89732
loraham% finger KK4VCZ-01@loraham.org
BEACON KK4VCZ-01 PocketCHIP Terminal VCC=4.163 count=1586 uptime=928938
BEACON KK4VCZ-01 PocketCHIP Terminal VCC=4.157 count=1587 uptime=929524
BEACON KK4VCZ-01 PocketCHIP Terminal VCC=4.163 count=1588 uptime=930110
BEACON KK4VCZ-01 PocketCHIP Terminal VCC=4.157 count=1589 uptime=930696
BEACON KK4VCZ-01 PocketCHIP Terminal VCC=4.157 count=1590 uptime=931282
BEACON KK4VCZ-01 PocketCHIP Terminal VCC=4.157 count=1591 uptime=931868
BEACON KK4VCZ-01 PocketCHIP Terminal VCC=4.157 count=1592 uptime=932454
BEACON KK4VCZ-01 PocketCHIP Terminal VCC=4.157 count=1593 uptime=933040
BEACON KK4VCZ-01 PocketCHIP Terminal VCC=4.157 count=1594 uptime=933626
loraham% 
```

## Web Server

We run a webserver at [secret.loraham.org](http://secret.loraham.org/)
that displays the current network connectivity and recent packets, as
well as graphs of beacon telemetry.  A replacement console built with
more modern tools is under construction.

[[images/battery.png]]

