---
title: Project Reflection
---

# Project Reflection

## Lessons Learned

1. **Expect things to fail, and plan for it.** Our first prototype did not work as we intended. Many of the problems could have been avoided with better planning. A prototype should be built knowing that some boards, parts or connections will fail.

2. **Design the board so it can be tested.** We added test points for power but not for our signals, so we could not properly debug some of our components. Test points on every important signal save a lot of time.

3. **Choose parts that can be hand soldered.** Our ribbon cable had extremely small pads that were hard to solder and hard to test. Larger surface-mount parts, headers and jumper wires are easier to build and fix.

4. **Understand the whole system, not only your own subsystem.** All the subsystems have to work together as one device. Knowing your teammates' pins, voltages and communication methods avoids problems when everything is connected.

5. **Structure the code and document each device.** One giant loop made our code hard to manage. Using timers, interrupts and error messages, and gathering the documentation for each device early, would have given us better working code.

6. **Test mechanical parts early.** Our removable lid was too tight and the axle shaft could not support the wheels properly. Printing and test-fitting parts early would have caught both problems sooner.

7. **Communicate often.** Regular meetings and clear agreement on how the subsystems connect would have prevented many of our integration problems.
8. **Select the correct microcontroller version.** We needed an ESP32-S3 with additional memory (PSRAM) to support camera operation and image processing. Understanding the different memory configurations before purchasing a microcontroller is important for meeting the requirements of the project.

9. **Verify firmware compatibility early.** We encountered difficulties finding ESP32-S3 firmware that supported both our external memory configuration and camera functionality. Verifying firmware and library compatibility early in the project would have saved time during programming and troubleshooting.

10. **Understand the requirements of serial communication protocols.** We learned that proper hardware and software configurations are necessary for communication between components. For example, incorrect resistor configurations on our I2C communication lines prevented the ESP32-S3 from communicating with sensors even when the code was configured correctly. Understanding signal requirements, pin assignments, and communication protocols would have helped prevent these issues.
## Recommendations

Recommendations for Future Students:

1. Work ahead whenever possible to stay up to date on assignments and allow extra time for unexpected problems during the project.
2. When selecting components, choose larger surface-mount components whenever possible to make hand soldering and troubleshooting easier.
3. Schedule regular group meetings outside of class to discuss progress, address problems, and coordinate design decisions.
4. Take the time to understand your teammates' subsystems as well as your own, since all subsystems must eventually work together as one complete system.
5. Have your teammates review your schematic and PCB design before ordering boards, paying particular attention to pin assignments, component footprints, and connections between subsystems.


## Version 2.0

Our first prototype did not function as we intended. Unforeseen obstacles became challenges that could have been avoided with better planning. For Version 2.0, we came up with three main changes to create a better device.

**1. Better code.** More time was needed to write working code. Each subsystem owner should have gathered proper coding documentation for their device. We could have used timers, interrupts and error messages so that our sensors could multitask, instead of using one giant loop where the code must run from the first line to the last before restarting. We could also have created a structured messaging system to make sure the correct data is sent in the expected format by the expected sender.

**2. Better 3D printed chassis.** The main problems were that the removable lid was too tight and the axle shaft could not support the wheels properly. To fix these problems, we would increase the tolerance between the connecting points of the removable top. To fix the collapsing axle, we would increase the structural strength at the wheel, for example with a higher infill density in that area.

**3. Better connections between our boards.** The ribbon cable had extremely small pads that were hard to solder and hard to test. To solve this, we would use regular headers and jumper wires, or a cable with larger pads. We would also add test points to important connections. We had test points for power but not for our signals, so we could not properly debug some of our components.

**Backup boards.** For Version 2.0 we would also build 2 to 3 copies of each board. That way, if anything breaks during testing, we can switch to a second working board and keep testing.

### Future Ideas

We could have done a lot better if we had more time. Since this was a prototype, the result was limited by our time and our current skill level. With more time, we could add:

- A **rotating camera** so the robot can look in different directions.
- A **remote control** or a **wired live video feed** from the RC car, so an operator can watch the pipe in real time for surveillance.
- An **AI camera** that monitors the pipe and detects whether anything is moving.
