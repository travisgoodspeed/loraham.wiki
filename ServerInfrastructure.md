# Server Infrastructure

While LoRaHam networks are designed to run without depending upon the Internet, some regional networks have been joined to our server for record keeping and experimentation.  You are welcome to access this infrastructure, so long as you do so politely and without creating a burden on our limited resources.

## Finger Daemon

We run a server for the [Finger Protocol](https://en.wikipedia.org/wiki/Finger_protocol) as defined by RFC 742.  This server is designed to quickly show you the last ten unique packets that concern a particular callsign, as either the transmitter or the recipient.  Only the packet itself with a timestamp will be shown, and the timezone is always UTC.

You can query this server from a Unix command line like so.

```
dell13% finger KK4VCZ-17@loraham.org            
BEACON KK4VCZ-17 2600mAh AVR32 VCC=3.467 count=1399 uptime=287166836 2016-12-04 17:44:39.214719 +0000 +0000
BEACON KK4VCZ-17 2600mAh AVR32 VCC=3.467 count=1398 uptime=286756596 2016-12-04 17:39:39.203369 +0000 +0000
BEACON KK4VCZ-17 2600mAh AVR32 VCC=3.467 count=1397 uptime=286346650 2016-12-04 17:34:39.19925 +0000 +0000
BEACON KK4VCZ-17 2600mAh AVR32 VCC=3.467 count=1396 uptime=285936997 2016-12-04 17:29:39.187262 +0000 +0000
BEACON KK4VCZ-17 2600mAh AVR32 VCC=3.467 count=1395 uptime=285527637 2016-12-04 17:24:39.177714 +0000 +0000
BEACON KK4VCZ-17 2600mAh AVR32 VCC=3.467 count=1394 uptime=285118570 2016-12-04 17:19:29.166042 +0000 +0000
BEACON KK4VCZ-17 2600mAh AVR32 VCC=3.467 count=1393 uptime=284709797 2016-12-04 17:14:29.172313 +0000 +0000
BEACON KK4VCZ-17 2600mAh AVR32 VCC=3.467 count=1392 uptime=284301317 2016-12-04 17:09:29.171089 +0000 +0000
BEACON KK4VCZ-17 2600mAh AVR32 VCC=3.467 count=1391 uptime=283893130 2016-12-04 17:04:29.153933 +0000 +0000
BEACON KK4VCZ-17 2600mAh AVR32 VCC=3.467 count=1390 uptime=283485236 2016-12-04 16:59:29.162734 +0000 +0000
dell13% finger BEACON@loraham.org 
BEACON KK4VCZ-16 VCC=4.099219 count=3961 Solar. No TX on low voltage. RT 2016-12-04 17:46:41.153598 +0000 +0000
BEACON KK4VCZ-17 2600mAh AVR32 VCC=3.467 count=1399 uptime=287166836 2016-12-04 17:44:39.214719 +0000 +0000
BEACON KK4VCZ-18 VCC=4.060547 count=3991 uptime=-1959178138 2016-12-04 17:43:01.541842 +0000 +0000
BEACON KK4VCZ-16 VCC=4.105664 count=3960 Solar. No TX on low voltage. RT 2016-12-04 17:41:43.123887 +0000 +0000
BEACON KK4VCZ-17 2600mAh AVR32 VCC=3.467 count=1398 uptime=286756596 2016-12-04 17:39:39.203369 +0000 +0000
BEACON KK4VCZ-18 VCC=4.118555 count=3990 uptime=-1960348377 2016-12-04 17:38:00.596257 +0000 +0000
BEACON KK4VCZ-16 VCC=4.112109 count=3959 Solar. No TX on low voltage. RT 2016-12-04 17:36:43.812215 +0000 +0000
BEACON KK4VCZ-17 2600mAh AVR32 VCC=3.467 count=1397 uptime=286346650 2016-12-04 17:34:39.19925 +0000 +0000
BEACON KK4VCZ-18 VCC=4.150781 count=3989 uptime=-1961518323 2016-12-04 17:33:00.828397 +0000 +0000
BEACON KK4VCZ-16 VCC=4.105664 count=3958 Solar. No TX on low voltage. RT 2016-12-04 17:31:39.098302 +0000 +0000
dell13% 
```

## Web Server

We run a webserver at [secret.loraham.org](http://secret.loraham.org/) that displays the current network connectivity and recent packets, as well as graphs of beacon telemetry.

[[images/battery.png]]

