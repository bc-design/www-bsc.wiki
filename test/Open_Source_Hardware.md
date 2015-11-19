---
title: Open Source Hardware
permalink: /Open_Source_Hardware/
---

Arduino as Oscilloscope
-----------------------

From [<https://docs.google.com/document/d/18SpGbboyXHWd04xeR2Na5LScBEVtYuW1DqWI6rWWIJ0/edit>\# Google Docs]:

Use the ‘AnalogReadSerial’ Arduino example sketch to send an analog voltage reading to the computer:

    /*
      AnalogReadSerial
     Reads an analog input on pin 0, prints the result to the serial monitor

     This example code is in the public domain.
     */

    void setup() {
      Serial.begin(9600);
    }

    void loop() {
      Serial.println(analogRead(A0));
    }

Use this python program to receive the data on the computer and graph it: (note this requires the ‘matplotlib’ module — apt-get install python-matplotlib)

    import serial, numpy, matplotlib
    from time import sleep
    port = '/dev/ttyACM0'
    ser = serial.Serial(port,9600,timeout=0)
    f = open('/tmp/workfile', 'w')
    i = 0
    while i<500:
        data = ser.read(9999)
        if len(data) > 0:
                f.write(data)
        i = i+1

    data = numpy.genfromtxt('/tmp/workfile')
    import matplotlib.pyplot as plt
    z = plt.plot([])
    z += plt.plot(data)
    plt.show()

With a wire across the 555 terminal in place of a resistor, the LED is clearly blinking violently. The graph:

((insert graph here!))

Can I increase the baud rate above 9600 on the Arduino? <http://arduino.cc/en/Serial/Begin>

I currently use:

Serial.begin(9600);

As it turns out, all I have to do is use:

Serial.begin(115200);

possible baud rates: 300, 600, 1200, 2400, 4800, 9600, 14400, 19200, 28800, 38400, 57600, or 115200

After making the same adjustment in the Python script:

((insert second graph!))

According to this: <https://sites.google.com/site/measuringstuff/the-arduino#TOC-Sample-Rates> with this setup, I’m sampling around 500 times per second. I can add timestamps by printing ‘micros()’. As the site mentions, you can use Arduino memory magic to get up to 56k samples per second! But you’re still limited to only 100 samples by the onboard memory... must get an Arduino with a memory card!

References
----------

Information on the pySerial module: <http://pyserial.sourceforge.net/pyserial_api.html>

High-speed sampling with the Arduino: <https://sites.google.com/site/measuringstuff/the-arduino#TOC-Sample-Rates> <http://www.geocomputing.co.uk/getpage.php?type=page&page=megaspeedtest> <http://forum.arduino.cc/index.php/topic,6549.0.html>

Python i/o tutorial: <http://www.tutorialspoint.com/python/python_files_io.htm>

Python pyserial module: <http://pyserial.sourceforge.net/pyserial_api.html>

Arduino serial information: <http://arduino.cc/en/Serial/Begin>

[Category: DIY](/Category:_DIY "wikilink")
