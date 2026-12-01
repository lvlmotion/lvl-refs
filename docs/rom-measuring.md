---
title: Measuring Range of Motion
parent: LEVEL ROM for Android
description: connect sensors, choose inclinometer or reference mode, then Align, Tare and Snapshot
nav_order: 1
---

# Measuring Range of Motion

This guide walks a range-of-motion session in the LEVEL ROM app, from
connecting sensors to sharing the measurements.

## Two ways to measure

LEVEL ROM works in one of two modes. You choose the mode on the connect screen
by marking a sensor as the reference, or not.

**Inclinometer mode (no reference sensor).** Each sensor measures how far it
has turned from where it was when you pressed Tare. Use it like a digital
inclinometer: strap one sensor on the moving segment, hold the start position,
tare, then move. It is quick to set up, but it measures the segment, not the
joint: if the rest of the body moves too, that movement is in the reading.

**Reference sensor mode.** One sensor goes on the segment that should stay
still (for example the thigh, for knee flexion), and is marked as the
reference. Every other sensor (a target) then measures its angle relative to
the reference, so the reading is the joint angle even if the person shifts.
Reference mode needs one extra step, Align, at the start of each session.

| | Inclinometer | Reference sensor |
|---|---|---|
| Sensors | 1 or 2 targets | 1 reference + 1 or 2 targets |
| Measures | each target's turn since Tare | each target's angle relative to the reference, since Tare |
| Align | not used (button greyed out) | once per session, before mounting |
| Tare | yes | yes, after Align |
| Screen label | **Inclinometer** | **vs** and the reference's location |

## 1. Prepare the sensors

Charge the sensors and wake them by picking them up or moving them. For what
the light on the sensor means, see [About sensors](about-sensors). Decide
where each sensor goes using the [Sensor Placement Guide](sensor-placement).

## 2. Connect and assign the sensors

Open LEVEL ROM. The first time, tap **Get Started**, accept the documents, and
allow Bluetooth access. The app then scans for sensors on its own (over the
phone's Bluetooth, or through a LEVEL Hub plugged into the phone).

For each sensor you want to use:

- Tap **Location** and pick where it will sit on the body (for example
  **R Thigh** or **R Shank**). Each location can be used once; picking a taken
  location moves it to this sensor. **Clear** removes it.
- For reference sensor mode, tap **Ref** on the sensor that goes on the
  still segment. Only one sensor can be the reference. Leave **Ref** off on
  every sensor for inclinometer mode.

You can measure up to 2 targets at once. The app remembers the locations and
reference from last time and fills them in when it finds the same sensors.

When the button at the bottom reads **CONNECT N SENSORS**, tap it. Once every
sensor shows as connected (each labelled **TARGET** or **REFERENCE**), tap
**START ROM**. Tap a connected sensor to change the colour of its light, which
helps tell the sensors apart.

<p style="color:#FF3B30;font-size:1.3em"><strong>RETAKE SCREENSHOT #1: ROM scan screen, one sensor with Ref on and two with locations set (box Ref and Location)</strong></p>

## 3. The measurement screen

The top of the screen shows the mode and status:

- **Inclinometer**, or **vs** followed by the reference's location.
- In reference mode, **Aligned** with the time since you aligned, or
  **Not aligned**.
- **Tared** with the time since you tared, or **Not tared**. After a minute it
  adds **re-tare** as a reminder.

Each target has a card. The large number is the total rotation since Tare, in
degrees, whatever direction the segment moved. Below it, **rotX**, **rotY** and
**rotZ** split that same rotation into three angles. In reference mode the
angles are relative to the reference. **More** shows extra detail, including a
3D view of the sensor; you don't need it for routine measuring.

<p style="color:#FF3B30;font-size:1.3em"><strong>RETAKE SCREENSHOT #2: ROM measurement screen with a target card, the status badges and the ALIGN / TARE / SNAPSHOT buttons (box the three buttons)</strong></p>

## 4. Align (reference sensor mode only)

Align makes the reference and the targets agree on which way they are
pointing. Without it, a movement can show up partly in the wrong angle. Do it
once at the start of every session, **before** strapping the sensors on.

1. Stack every sensor on top of the reference sensor, the same way up and
   pointing the same way.
2. Hold the stack still on a table.
3. Tap **ALIGN**, read the note, and tap **Align**.

The status changes to **Aligned**. Align clears the tare, so always Tare
after Align. If you reconnect or start over, align again.

In inclinometer mode the **ALIGN** button is greyed out: there is no
reference to align to.

## 5. Mount the sensors and Tare

Strap the sensors on, as in the [Sensor Placement Guide](sensor-placement).
Put the person in the start (neutral) position for the movement you are
measuring, hold still, and tap **TARE**.

Tare sets the current position to zero: every angle on screen now reads how far
the segment has moved from this position. It takes the position at the moment
you tap, so make sure the person is still. Tare again whenever you change the
start position or move to a new movement; it is quick and asks no questions.

## 6. Take snapshots

Ask the person to move to the end of the range and hold. Tap **SNAPSHOT**.
The app adds a row to the **Snapshots** table for each target with:

- **time** - when the snapshot was taken
- **target** - the sensor's location
- **angleRot** - the total rotation
- **1**, **2**, **3** - the three angles

Each value is the average of the last half second, so hold the position
briefly before tapping. If a sensor sent no data in the last second, its cells
show a dash.

To record a reading from a goniometer next to the sensor value, tap the row,
type the goniometer angle in degrees, and tap **Save**. It appears as **gt**
under the rotation.

A typical measurement is: Tare at neutral, move to end range, Snapshot, return.
Repeat as many times as you need; every snapshot is kept.

## 7. Joint type (optional, reference mode)

In reference mode the screen also shows **1-DoF**, **2-DoF** and **3-DoF**
buttons for the kind of joint being measured (one, two or three ways it can
move). With **1-DoF** or **2-DoF**, tap **Calibrate joint** after Tare and
follow the hint on screen: from neutral, move the joint one way and back a few
times, then tap **Finish calibration** (with **2-DoF**, **Next: joint 2**
first) when the card says Ready. The angles then follow the joint's own axes.
Until you calibrate, the card notes that it shows the unconstrained reading.

## 8. Save and share

Every snapshot is saved on the phone as you go, together with the raw sensor
data and a log of each Align, Tare and Snapshot, in a folder named after the
date and time under `Documents/LEVEL_ROM/`.

- **New session** closes the current session and starts a new, empty table.
  The sensors stay connected. Use it between people or between visits.
- **Share** closes the session, packs its folder into a zip file and opens the
  phone's share menu (email, Drive and so on). A new, empty session starts
  afterwards.
