# How Model Rockets Fly: Physics, Design and Safety

*A plain-language research article based on the UK Rocketry Association (UKRA) Rocketry Handbook, Version 1.2, with added worked calculations*

---

## Abstract

A model rocket is a small flying vehicle that shows the basics of aerospace engineering: thrust, weight, drag, stability and recovery. This article explains how such a rocket works, how to choose a motor, how to check that it will fly straight, and how to launch it safely. It draws on the UKRA training handbook and adds a simple flight calculation to show why the handbook's rules make sense.

**Keywords:** model rocketry, impulse, thrust-to-weight ratio, centre of pressure, stability, range safety

---

## 1. Introduction

Model rockets are light, reusable rockets powered by small, factory-made, single-use motors. They are not toys. Poor handling of a rocket or motor can injure people.

The UKRA handbook is a training course for young fliers. Learners study the theory, take a multiple-choice test (pass mark 60%), then complete supervised practical tests before preparing and flying rockets.

This article asks four questions:

1. What happens during a flight?
2. How do we choose the right motor?
3. What keeps a rocket flying straight?
4. How is risk to people controlled?

---

## 2. The Flight

A flight has five stages.

```mermaid
flowchart LR
    A[Ignition] --> B[Thrust] --> C[Coast] --> D[Ejection] --> E[Descent]
```

| Stage | What happens |
|---|---|
| Ignition | An electric current heats the igniter, which lights the propellant. |
| Thrust | Hot gas leaves the nozzle and the rocket speeds up. |
| Coast | The motor has stopped thrusting. The rocket keeps climbing and slows down. A delay charge produces tracking smoke. |
| Ejection | A small charge pushes off the nose cone and releases the parachute, ideally at the highest point (apogee). |
| Descent | The rocket drifts down under its parachute. |

---

## 3. Anatomy

### 3.1 The rocket

| Part | Job |
|---|---|
| Nose cone | Reduces drag. It fits loosely so it can come off. |
| Body tube | The main structure. |
| Fins | Keep the rocket stable. |
| Launch lug | Slides on the launch rod to guide the first moments of flight. |
| Motor tube and hook | Hold the motor in place. |
| Shock cord | Joins the nose cone and parachute to the body. |
| Parachute | Slows the fall. |

### 3.2 The motor

The motors described in the handbook use **black powder** in a strong cardboard case. From the nozzle end to the front they contain:

1. **Ceramic nozzle**, which speeds up the escaping gas
2. **Propellant**, which produces thrust
3. **Delay grain**, which burns slowly and makes smoke
4. **Ejection charge**, which deploys the parachute
5. **Ceramic cap**, which breaks when the ejection charge fires

These motors are used once and thrown away. They must never be reloaded or modified.

### 3.3 The ignition system

A launch controller is a battery, a launch button, a continuity light and a **safety key**. Without the key, no current can reach the igniter. The continuity light shows that the circuit is complete, using a current too small to fire it.

---

## 4. Choosing a Motor

### 4.1 Impulse

Impulse measures the total "push" a motor gives:

$$I = F_{avg} \times t$$

where *I* is impulse in newton-seconds (N·s), *F* is average thrust in newtons (N) and *t* is burn time in seconds (s).

### 4.2 Reading a motor code

In the code **C6-7**:

| Symbol | Meaning |
|---|---|
| C | Total impulse class: more than 5 and up to 10 N·s |
| 6 | Average thrust: 6 N |
| 7 | Delay: ejection 7 s after the motor burns out |

Each letter allows about twice the impulse of the one before it: A (up to 2.5 N·s), B (up to 5), C (up to 10), D (up to 20).

### 4.3 The 5:1 rule

The handbook requires average thrust to be **at least five times the rocket's weight** at launch.

$$\frac{F_{avg}}{m \times g} \geq 5$$

A rocket that leaves the rod too slowly has too little air flowing over its fins to steer itself.

**Example.** A 160 g rocket on a C6 motor weighs about 1.57 N. The ratio is 6 / 1.57 = 3.8. This is below 5, so it must not fly.

Rearranging the rule gives the heaviest rocket each motor can lift safely (calculated here with g = 9.81 m/s²):

| Motor | Average thrust | Maximum launch mass |
|---|---|---|
| B4 | 4 N | about 82 g |
| B6 / C6 | 6 N | about 122 g |
| A8 | 8 N | about 163 g |
| D12 | 12 N | about 245 g |

### 4.4 Choosing the delay

The delay should match the time the rocket takes to coast to apogee. If it is too short or too long, the parachute opens while the rocket is moving fast and may be damaged.

- Wide rockets have more drag and fly lower, so use a shorter delay.
- In wind, use a shorter delay.
- A two-stage rocket uses zero delay in the lower stage and a long delay in the upper stage.

---

## 5. A Worked Flight Estimate

*This section is an addition to the handbook.*

**Assumed rocket:** mass 100 g, diameter 25 mm, drag coefficient 0.75, C6 motor giving a steady 6 N and the full 10 N·s, air density 1.225 kg/m³, vertical flight in still air. Mass loss from burning propellant is ignored.

Drag grows with the square of speed:

$$D = \tfrac{1}{2} \rho v^2 C_d A$$

| Result | Without drag | With drag |
|---|---|---|
| Burn time | 1.7 s | 1.7 s |
| Speed at burnout | 84 m/s | 76 m/s |
| Coast time | 8.5 s | 5.8 s |
| Apogee | about 426 m | about 254 m |

**What this shows:**

- Drag removes about 40% of the height in this example.
- Most of the climb happens after the motor has stopped.
- A coast of about 6 s suggests a delay of 5 to 7 s.

These are estimates. Real motors have an initial thrust spike and may deliver less than the class maximum. Simulation software such as OpenRocket or RockSim gives better predictions.

---

## 6. Stability

### 6.1 Two important points

- **Centre of gravity (CG):** the balance point of the rocket.
- **Centre of pressure (CP):** the point where the air's forces effectively act.

A stable rocket has its **CG ahead of its CP** (closer to the nose). The handbook's rule is a gap of one to two body diameters, using the widest diameter.

```
   NOSE  ◄─────────────────────────  TAIL

     /‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾\▲
    <           ● CG       ◎ CP      |
     \___________________________/▼
                 └── 1 to 2 ──┘
                    diameters
```

If a gust tilts the rocket, air hits the fins at an angle. The fins produce a sideways force at the back, which turns the nose back into the airflow. This is how a weather vane works.

### 6.2 Fixing an unstable design

| Change | Effect |
|---|---|
| Larger or more tail fins | Moves the CP backwards |
| Weight added to the nose | Moves the CG forwards |
| Extra fins near the nose | Moves the CP forwards, which **reduces** stability |

Added nose weight also increases launch mass, so check the 5:1 rule again.

### 6.3 The swing test

This is a simple test that needs no computer.

1. Pack the rocket as for flight, with motor, wadding and parachute. Do not fit an igniter.
2. Tie a string loop around the balance point so the rocket hangs level, and tape it in place.
3. In a clear space, swing it in a circle, letting the string out to 2 to 3 m.
4. A stable rocket flies **nose first**. If it tumbles or flies backwards, do not launch it.

Test before the first flight, after any repair or change, and whenever the safety officer asks.

---

## 7. Safety

### 7.1 Minimum distances

| Motor class | Single motor | Multiple motors |
|---|---|---|
| ¼A, ½A, A | 2 m | 3 m |
| B, C | 3 m | 6 m |
| D | 5 m | 10 m |

These are minimums. The handbook also sets a 10 m minimum for members of the ATC (Air Training Corps), and its club range layout keeps everyone at least 10 m from the pads. **Using 10 m as your working distance is a sensible choice.**

### 7.2 Minimum site size

| Motor class | Minimum site |
|---|---|
| ¼A, ½A | 15 × 15 m |
| A | 30 × 30 m |
| B | 60 × 60 m |
| C | 120 × 120 m |
| D | 150 × 150 m |

Each side must also be **at least as long as the expected altitude**. The rocket in Section 5 would need a site of about 260 × 260 m, far more than the C-class minimum.

### 7.3 Range procedure

A **Range Safety Officer (RSO)** controls the launch area and must always be obeyed.

1. The RSO declares the range open for preparation.
2. Inspect the rocket and fill in a flight card.
3. The RSO checks and approves the rocket.
4. Place it on the pad and connect the igniter. Keep the safety key out.
5. The range is closed and everyone moves back.
6. With permission, insert the key, count down from five and launch.

Anyone can call **"HOLD"** to stop a launch. Remove the key and wait. **"HEADS UP"** warns that a rocket may land near people.

### 7.4 Pre-flight checklist

- [ ] Body undamaged
- [ ] Fins firm, straight and free of cracks
- [ ] Shock cord and parachute lines secure
- [ ] Parachute free of tears and melting
- [ ] Nose cone loose enough to eject
- [ ] Recovery wadding fitted
- [ ] Motor held by its clip
- [ ] Igniter touching the propellant, wires not touching each other

### 7.5 Misfires and recovery

**If the motor does not light:** remove the safety key, wait at least one minute, then approach with the RSO.

**When recovering:** walk, do not run, and wait until the range is reopened. Never try to retrieve a rocket from power lines or another dangerous place.

---

## 8. Discussion

The handbook's rules connect directly to the physics:

| Rule | Reason |
|---|---|
| Thrust at least 5 × weight | Enough speed for the fins to work |
| CG ahead of CP | The rocket corrects its own direction |
| Correct delay | Parachute opens at low speed |
| Large site | Room for high flights and parachute drift |
| Safety key | Prevents accidental ignition |

**Limitations.** The handbook is a short beginner course. It does not teach how to calculate the CP, predict altitude or size a parachute. It covers small black powder motors, not high-power rocketry. Its distances and site sizes may have been updated, so **check the current UKRA Safety Code and your local laws before flying.** Outside the UK, different rules apply.

---

## 9. Conclusion

Safe model rocketry depends on three checks: **enough thrust**, **a stable design** and **a controlled range**. A beginner who understands impulse, the 5:1 rule and the CG-CP relationship can explain most of what makes a flight succeed or fail. The best next steps are to join a club, build a simple kit and simulate it before flying.

---

## References

1. UK Rocketry Association. *Rocketry Handbook, Version 1.2: A training course for young rocketeers.* Original link: <https://ukra.org.uk/wp-content/uploads/2024/07/rocketryhandbookv1.2.pdf>. Copy consulted: <http://ftp.demec.ufpr.br/foguete/bibliografia/RocketryHandbookV1.2.pdf>
2. Stine, G. H. *Handbook of Model Rocketry.* (Suggested further reading.)
3. Van Milligan, T. *Model Rocket Design and Construction.* (Suggested further reading.)
