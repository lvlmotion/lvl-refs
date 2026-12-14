---
title: About Sensors
parent: Hardware
description: LEVEL Inez sensor basics - USB-C charging and battery levels, waking and sleeping, the reset button, LED light patterns, and the X, Y and Z axes
nav_order: 2
---

# About Sensors

The basics of handling a sensor: charging it, waking it, resetting it,
reading the light on it, and which way its axes point.

<figure>
  <img src="assets/about-sensors/sensor-top.jpg" alt="A LEVEL Inez sensor, a small black square unit with a status LED, a button, a USB-C charging port, and a reset button" width="320">
  <figcaption>A LEVEL Inez sensor. It has a status LED, a button, a USB-C port for charging, and a small reset button - take a moment to find each of these on your own sensor.</figcaption>
</figure>

## Charging

Each sensor charges from any USB-C cable and charger. Check a sensor's battery level in the app.

The app shows one of four battery levels. Roughly how long a sensor keeps
recording on each, while streaming:

| Battery level | Cell voltage | Charge left | Recording time left |
|---|---|---|---|
| HIGH | above 3.5 V | 20 to 100% | 10+ hours (about 50 hours from full) |
| MED | 3.3 to 3.5 V | 4 to 20% | about 10 hours at the start of MED |
| LOW | 3.3 V or below | 0 to 4% | under 1 hour |
| NO BATTERY | 0 V (no reading) | 0% | 0 minutes, recharge now |

The last part of the battery drains fast: a sensor drops from MED to empty much
quicker than it falls from full to MED. If you have more recording to do,
recharge as soon as you see LOW.

## Waking and sleeping

A sensor is either awake or asleep. It sleeps to save battery and wakes
automatically when you pick it up or move it. An asleep sensor shows no light
and will not appear in the app until it wakes.

## Reset button

There is a small reset button next to the USB-C port. If a sensor does not wake
on movement, or stops responding, press the reset button and it will restart.

## LED light patterns

The sensor has a single multi-colour LED that shows what the device is doing.
The pattern (breathing, solid, or blinking) tells you what the sensor is doing.
The colour is the one you chose for that sensor, unless the battery is low or
the sensor is charging.

| What the sensor is doing     | Connected to phone | Sensor plugged in | Colour             | Pattern                             |
|------------------------------|--------------------|-------------------|--------------------|-------------------------------------|
| Idle, waiting for connection | No                 | No                | Your chosen colour | Breathing (smooth fade up and down) |
| Connected, not recording     | Yes                | Either            | Your chosen colour | Solid                               |
| Recording (streaming data)   | Yes                | Either            | Your chosen colour | Blinking (short on, longer off)     |
| Button press sent to the app | Yes                | Either            | Red                | One quick flash                     |
| Low battery                  | Either             | No                | Red                | Breathing, solid or blinking        |
| Charging                     | No                 | Yes               | Red                | Solid, dim                          |
| Fully charged                | No                 | Yes               | Green              | Solid, dim                          |
| No battery / deep sleep      | No                 | No                | No light           | -                                   |

**Breathing** means the light fades smoothly up and down. You see this while the
sensor is powered on and waiting to connect (or after it disconnects and returns
to waiting).

**Blinking (recording)** is a distinct on/off rhythm. This is the pattern to
look for to confirm a sensor is actively recording.

**Solid** means steady, constant light with no change. In your chosen colour, the
sensor is connected but not recording.

**Red** means the battery is low if the sensor is not plugged in. The pattern
stays the same, so a sensor that is recording on a low battery blinks red. It
has under an hour of recording left: recharge it as soon as you can.

**On the charger**, a sensor that is not connected shows dim solid red while it
charges and dim solid green when it is full. A sensor that is connected or
recording keeps its usual light while it charges.

### Notes

- **Colours can be customised.** The sensor colour (used for the idle,
  connected, and recording states) can be changed per sensor from the app, so a
  deployment may use different colours. Avoid red, so that you can tell when the
  battery is low.
- **No light at all** means the sensor is asleep or the battery is fully
  depleted.

## Sensor axes

The sensor measures movement along and around three axes, X, Y and Z, fixed to
the sensor itself. Find them using the button and the LED on the face:

- **+Z** points straight out of the face with the button and LED.
- **+Y** points from the button toward the LED.
- **+X** points across the face, at a right angle to Y. With the face toward you
  and the LED to the right of the button, +X points down.

<figure>
  <img src="assets/about-sensors/sensor-axes.svg" alt="Diagram of the sensor's axes. Top view with the button and LED facing you: +Y points from the button to the LED, +X points down, +Z points out of the face toward you. A 3D view shows the same three axes on the sensor." width="680">
  <figcaption>The sensor's X, Y and Z axes. They move with the sensor, so they depend on how it is worn.</figcaption>
</figure>

A rotation around an axis is positive when it turns counter-clockwise as you
look down that axis toward the sensor (the right-hand rule: point your right
thumb along the axis and your fingers curl in the positive direction).

When a sensor lies flat with its face up, +Z points up. Turning it flat on a
table turns it around Z; tipping it toward or away from the LED turns it around
X; rolling it sideways turns it around Y.

