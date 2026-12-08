---
title: Project Resources
---

## 3D Chassis Design

The following ZIP file contains the 3D CAD part files
used for the InspectBot chassis assembly.

### CAD Files

- [Download 3D Chassis CAD Files (ZIP)](../images/3D%20Part%20Files.zip)
## Ayush Test code
from machine import Pin, SoftI2C
import sys

m = sys.implementation._machine
print(m)

if "S3" in m:
    pins = [1,2,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,38,39,40,41,42,47,48]
else:
    pins = [4,5,13,14,16,17,18,19,21,22,23,25,26,27,32,33]

found = False
for sda in pins:
    for scl in pins:
        if sda == scl:
            continue
        try:
            i2c = SoftI2C(scl=Pin(scl), sda=Pin(sda), freq=100000, timeout=2000)
            if 0x29 in i2c.scan():
                print("FOUND sensor: SDA =", sda, " SCL =", scl)
                found = True
        except Exception:
            pass

if not found:
    print("Sensor not found on any pin pair")
## Pictures at innovation hub
![R1](../images/r1.jpg)

![R2](../images/r2.jpg)

![R3](../images/r3.jpg)

![R4](../images/r4.jpg)

![R5](../images/r5.jpg)

![R6](../images/r6.jpg)
