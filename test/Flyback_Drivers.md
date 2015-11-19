---
title: Flyback Drivers
permalink: /Flyback_Drivers/
---

Half-Bridge Driver
------------------

<http://www.stevehv.4hv.org/FBD.htm>

This design uses a 555 timer to feed a square wave to a [TC4422 gate driver](http://ww1.microchip.com/downloads/en/DeviceDoc/21946B.pdf), which drives two [IRFP260 N-channel MOSFETs](http://www.vishay.com/docs/91215/91215.pdf) via a custom 1:2:2 gate drive transformer. These transformers take turns 'pushing' and 'pulling' current across the flyback transformer's primary
