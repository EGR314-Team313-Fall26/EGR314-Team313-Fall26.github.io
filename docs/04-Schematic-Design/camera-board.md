# Schematic Design: Camera and Lighting Board


## Tyler Dean - Main Processing Board
Subsystem 1 of the pipe inspection robot. This board has the Esp32 and connections to other boards. Power regulation is also handled here with 12V coming in from a wall adapter then being regulated to 3.3V to power the ESP and distribute to teammates.
### Schematic

![Main Board Schematic](../images/Tyler_schematic.png)

### Front PCB

![Main Board Front](../images/Tyler_PCB_front.png)

### Back PCB

![Main Board Back](../images/Tyler_PCB_back.png)

### PDF Files

- [Schematic PDF](../images/Tyler_schematic.pdf)
- [Front PCB PDF](../images/Tyler_PCB_front.pdf)
- [Back PCB PDF](../images/Tyler_PCB_back.pdf)

### Gerber Files

- [Download Gerber ZIP](../images/Tyler_Dean%281%29.zip)

---

## Okenna Anthony-Wise - Camera Board
Subsystem 2 of the pipe inspection robot. This board holds the OV2640 camera, makes its 2.8V and 1.2V supplies, lights the pipe with three white LEDs, and passes the camera signals to the processing board through a 24-pin FPC cable.
### Schematic

![Camera Board Schematic](../images/Okenna_schematic.png)

### Front PCB

![Camera Board Front](../images/Okenna_PCB_front.png)

### Back PCB

![Camera Board Back](../images/Okenna_PCB_back.png)

### PDF Files

- [Schematic PDF](../images/Okenna_schematic.pdf)
- [Front PCB PDF](../images/Okenna_PCB_front.pdf)
- [Back PCB PDF](../images/Okenna_PCB_back.pdf)

### Gerber Files

- [Download Gerber ZIP](../images/Okenna_Anthony-Wise%281%29.zip)

---

## Jon San Vincente - Motor Driver Board

## Jon San Vincente - Motor Driver Board

### Schematic

![Motor Driver Schematic](../images/Jon_schematic.png)

### Front PCB

![Motor Driver Front](../images/Jon_PCB_front.png)

### Back PCB

![Motor Driver Back](../images/Jon_PCB_back.png)

### PDF Files

- [Schematic PDF](../images/Jon_schematic.pdf)
- [Front PCB PDF](../images/Jon_PCB_front.pdf)
- [Back PCB PDF](../images/Jon_PCB_back.pdf)

### Gerber Files

- [Download Gerber ZIP](../images/JonSanVincente.zip)

---
## Ayush Rathi - Distance Sensor Board
This small circuit board holds a laser distance sensor (the **VL53L1CX**). It measures how far away objects are, up to 4 meters. The robot uses it to see obstacles in front of it. The sensor sends its readings to the ESP32 microcontroller using two wires (I²C), and it runs on 3.3 V power from the main board.

### Schematic

![Distance sensor Schematic](..docs/04-Schematic-Design/EGR314 Schametic.pdf)

### Front PCB

![Distance sensor Front](..docs/04-Schematic-Design/Screenshot 2026-12-07 200830.png)

### Back PCB

![Distance sensor Back](..docs/04-Schematic-Design/Screenshot 2026-12-07 201511.png)

### PDF Files 

- [Schematic PDF](..docs/04-Schematic-Design/EGR314 Schametic.pdf)
- [Front PCB PDF](..docs/04-Schematic-Design/Screenshot 2026-12-07 200830.png)
- [Back PCB PDF](..docs/04-Schematic-Design/Screenshot 2026-12-07 201511.png)

### Gerber Files

- [Download Gerber ZIP](..docs/04-Schematic-Design/314 FILES PCB zip.zip)

---
