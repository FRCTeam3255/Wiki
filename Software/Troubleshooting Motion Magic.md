# Troubleshooting Motion Magic

When a mechanism using Motion Magic is not reaching its target correctly, avoid immediately changing PID values. Most Motion Magic issues are caused by incorrect sensor configuration, unrealistic motion constraints, or mechanical limitations rather than PID values alone.

---

# Before Changing Any Gains

## Verify Sensor Scaling

Confirm that the mechanism position reported by the motor controller matches the physical position of the mechanism.

For example:

```text
Command: 20 inches
Reported Position: 20 inches
Actual Position: 20 inches
```

If the reported and actual positions do not match, revisit:

- `SensorToMechanismRatio`
- Gear ratios
- Pulley diameter calculations
- Distance per rotation calculations

---

## Verify Encoder Direction

Ensure the encoder increases in the correct direction.

```text
Elevator Up     -> Position Increases
Elevator Down   -> Position Decreases
```

An inverted sensor can cause extremely strange closed-loop behavior.

---

## Verify Motion Magic Is Actually Being Used

Confirm that the mechanism is being controlled using a Motion Magic request such as:

```java
motor.setControl(
    motionMagicRequest.withPosition(targetPosition)
);
```

and that all intended configuration values are being applied to the motor controller.

---

# Understanding Motion Magic Tuning

Motion Magic tuning can generally be divided into two categories:

1. Motion Profile Tuning
2. PID and Feedforward Tuning

Many teams begin by tuning PID values when the actual issue is an overly aggressive motion profile.

---

# Motion Profile Tuning

Motion Magic controls:

- Cruise Velocity
- Acceleration
- Jerk

Think of these values as controlling how aggressively the mechanism attempts to move.

---

## Cruise Velocity

Cruise Velocity determines the maximum speed allowed during a move.

### Symptoms of Excessive Cruise Velocity

- Overshoots target
- Arrives at target with significant momentum
- PID changes have little effect
- Mechanism works better on short moves than long moves

### Testing

Reduce velocity significantly:

```java
motionMagic.MotionMagicCruiseVelocity =
    originalValue / 2.0;
```

If overshoot decreases, the mechanism is likely carrying too much momentum into the target.

---

## Acceleration

Acceleration determines how quickly the mechanism reaches cruise velocity.

### Symptoms of Excessive Acceleration

- Sharp starts and stops
- Large current spikes
- Overshoot despite extensive PID tuning
- Mechanism appears difficult to control

### Testing

Reduce acceleration before changing PID values:

```java
motionMagic.MotionMagicAcceleration =
    originalValue / 2.0;
```

If overshoot improves, acceleration was likely too aggressive.

---

## Jerk

Jerk determines how quickly acceleration changes.

### Symptoms of Excessive Jerk

- Harsh movement
- Mechanical shock
- Chain slap
- Belt vibration

Jerk typically affects smoothness more than position accuracy.

---

# PID and Feedforward Tuning

Only begin tuning PID and Feedforward values after the motion profile behaves reasonably.

---

## P Gain

P gain corrects position error.

### Too Low

- Slow response
- Undershoots target
- Requires a long time to settle

### Too High

- Oscillation
- Hunting around the setpoint
- Repeated overshoot

Example:

```text
Target
   |
   v
---/\_/\_/\---
```

---

## D Gain

D gain provides damping.

### Too Low

- Excessive overshoot
- Oscillation near the target

### Too High

- Sluggish movement
- Slow response to commands

D gain is often particularly useful on elevators.

---

## Gravity Feedforward (kG)

Gravity feedforward is important for vertical mechanisms such as elevators.

### kG Too Low

- Struggles moving upward
- Requires larger P gains
- Sags while holding position

### kG Too High

- Mechanism rises unexpectedly
- Holds above the requested position

---

# Common Logging Signals

When troubleshooting Motion Magic, log at least:

- Target Position
- Actual Position
- Velocity

These three signals can diagnose the majority of Motion Magic issues.

Additional useful signals:

- Closed Loop Error
- Applied Voltage
- Motor Current

---

# Understanding Closed Loop Error

Closed Loop Error is simply:

```text
Target Position - Actual Position
```

Example:

```text
Target = 40
Actual = 35

Error = +5
```

The controller sees:

```text
"I am 5 inches low."
```

Another example:

```text
Target = 40
Actual = 45

Error = -5
```

The controller sees:

```text
"I am 5 inches high."
```

Closed Loop Error is extremely useful because it tells you whether the controller believes it has reached the target.

---

# Interpreting Symptoms

## Scenario: Position Conversion Problem

```text
Target = 40
Reported = 40
Actual = 45
```

Possible causes:

- Incorrect gear ratio
- Incorrect pulley diameter
- Incorrect sensor scaling

The controller believes it reached the target.

---

## Scenario: Motion Profile Too Aggressive

```text
Target = 40
Reported = 45
Actual = 45
```

Velocity remains high as the mechanism approaches the target.

Possible causes:

- Cruise Velocity too high
- Acceleration too high

---

## Scenario: Poor PID Tuning

```text
Target = 40
Actual = 43
Actual = 38
Actual = 41
Actual = 39
```

Possible causes:

- P gain too high
- D gain too low

This is the classic oscillation pattern.

---

## Scenario: Overshoots Once and Settles

Symptoms:

- Overshoots target once
- No repeated oscillation
- D gain has little effect
- PID changes reduce but do not eliminate the issue

Common causes:

- Cruise Velocity too high
- Acceleration too high
- Mechanism carrying excessive momentum

Investigate Motion Magic profile settings before spending significant time adjusting PID gains.

---

# Troubleshooting Checklist

Before touching PID:

- [ ] Verify encoder direction
- [ ] Verify reported position matches physical position
- [ ] Verify target position is correct
- [ ] Verify Motion Magic settings are being applied
- [ ] Verify Cruise Velocity is reasonable
- [ ] Verify Acceleration is reasonable
- [ ] Verify Jerk is reasonable
- [ ] Check for mechanical backlash
- [ ] Check for chain or rope slack
- [ ] Check for belt stretch

After the above:

- [ ] Tune kG
- [ ] Tune kP
- [ ] Tune kD
- [ ] Validate final accuracy at multiple mechanism positions

---

# Real Example

A common symptom is:

```text
Elevator overshoots 3-5 inches
No oscillation
D gain changes do not help
Encoder values are correct
```

One such case was ultimately resolved by significantly reducing Motion Magic Cruise Velocity.

This indicated that the mechanism was reaching the target with excessive momentum rather than suffering from incorrect PID gains.

---

> **Rule of Thumb**
>
> If a mechanism overshoots and oscillates, investigate PID.
>
> If a mechanism overshoots once and settles, investigate the Motion Magic profile first.
