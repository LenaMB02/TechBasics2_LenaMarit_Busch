# Learning Log Entry 6: 17.11.2026

## Notes:

* this week we moved on to stepper motors and got a much better idea of how precise step movements work
* wiring the stepper driver and keeping track of steps and directions took a bit of attention, especially with the power supply and common ground
* combining the stepper motor with a touch sensor and LEDs made the behavior much easier to see and test

---

## What we did:

* looked at when to use a stepper motor (high precision and strong torque at low speeds) and explored the inside of a unipolar stepper motor with the `ULN2003` driver board
* wired up the stepper motor and driver with the Arduino and tested powering it both via the power module (sharing a common ground) and via 5V
* worked with stepper libraries (`cheapStepper` and `Stepper`) and tested movement functions like `moveDegrees()`, `move()`, and `moveTo()`
* talked about blocking vs. non-blocking functions (`moveDegrees()` vs. `newMoveDegrees()`)
* added a touch sensor (on pin 2) to stop the stepper motor (`stepper.stop()`) and combined the setup with a red and green LED to show movement direction
* looked at examples like NEMA stepper motors, drivers (`A4988`, `DRV8825`, `TMC2208`), linear motion (threaded rod vs. pulley/belt), and homing with limit switches or Hall sensors

---

## What I have learned:

* stepper motors move in discrete steps, and `stepsPerRevolution` defines how many steps equal a full rotation (and `moveDegrees()` helps convert between degrees and steps)
* a stepper motor does not automatically know its current position without a reference or homing mechanism
* blocking movement functions pause the sketch while running, whereas non-blocking alternatives help when other things need to happen at the same time
* when using an external power module with the Arduino, a shared `GND` connection is essential

---

## The code we used:

```cpp
// Example structure using cheapStepper for the 28BYJ-48 + ULN2003
#include <CheapStepper.h>

CheapStepper stepper(8, 9, 10, 11);

void setup() {
  stepper.setRpm(12);
}

void loop() {
  stepper.moveDegrees(true, 90);
  delay(1000);
  stepper.moveDegrees(false, 90);
  delay(1000);
}
