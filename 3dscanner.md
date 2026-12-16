# Arduino 3D Scanner: Innovator Journal

## Part 1: Building a Spinning 2D Scanner (Minimum Testable Prototype)

### 2D scanner prototype

Our long-term goal is a 3D scanner built around an Arduino. Before making the system more complex, we started with a simple prototype to test the basic concept. A rotating sensor that measures distances at specific angles and sends the collected data to a computer. This makes it a 2D scanner because it captures only a single plane of its surroundings. 

This entry focuses on the initial code and our plans for testing it. We have not tested the code on the physical hardware at this stage. Instead of the scanner spinning a full circle, a servo sweeps the sensor back and forth across a section of the angle.

### Parts and connections

| Part | Role | Connection |
| --- | --- | --- |
| Arduino Uno | Runs the scan and sends readings to the computer over USB | n/a |
| SG90 servo | Rotates the sensor through the scanning plane | Signal on D9 |
| HC-SR04 ultrasonic sensor | Measures distance | TRIG on D7, ECHO on D6 |
| Shared ground | Servo and sensor both ground to the Arduino GND | GND |
| Sensor mount and base | Keep the sensor aimed consistently and the scanner stable | n/a |

During wiring, we still need to confirm the ultrasonic sensor’s exact model and power requirements, as well as whether the servo needs a separate power supply. If it does, the servo and Arduino must still share a common ground.

For the wiring, we used circuito.io as a reference for connecting the servo to the Uno. Our final layout uses a breadboard to join the Arduino Uno, the HC-SR04 and the SG90.

*Arduino Uno, HC-SR04 and SG90 connected through a breadboard*

### How the code works

We asked ChatGPT to generate the starting code. We then went through it section by section to understand it and planned tests to check it against real hardware.

The scanning process follows four steps: the servo rotates to a specific angle, pauses briefly, takes a distance measurement, and prints the result. This sequence ensures that each distance reading corresponds to the angle at which it was taken.

- **Angle range:** The scanner rotates from −90° to +90° in increments of 2°. Since the servo operates between 0° and 180°, the code adds 90° to each angle to convert it into a valid servo command. This gives 91 measurement positions per sweep but the actual range may be smaller depending on how the sensor is mounted (we’ll check during testing). 

- **Settling delay:** After each rotation, the code waits 50 milliseconds to give the sensor enough time to stabilize before taking a measurement. We chose this as an initial delay and will adjust it based on our test results.

- **Distance calculation:** The Arduino activates the ultrasonic sensor by sending a short signal through the trigger pin (LOW for 2 µs, HIGH for 10 µs, then LOW again). The `pulseIn` function measures how long it takes for the echo to return. We multiply this time by 0.0343, the speed of sound in centimetres per microsecond, and divide it by two to account for the sound travelling to the object and back. This gives us the distance in centimetres.

- **Data output:** The Arduino sends each measurement to the computer in the format `angle,distance` at a baud rate of 115200. We will use these angle and distance pairs to plot the surrounding objects and construct a 2D scan

```cpp
#include <Servo.h>

Servo s;
int trig = 7, echo = 6;

void setup() {
  Serial.begin(115200);
  s.attach(9);
  pinMode(trig, OUTPUT);
  pinMode(echo, INPUT);
}

void loop() {
  for (int a = -90; a <= 90; a += 2) {
    s.write(a + 90);
    delay(50);

    digitalWrite(trig, LOW);
    delayMicroseconds(2);
    digitalWrite(trig, HIGH);
    delayMicroseconds(10);
    digitalWrite(trig, LOW);

    long t = pulseIn(echo, HIGH);
    float d = t * 0.0343 / 2;

    Serial.print(a);
    Serial.print(",");
    Serial.println(d);
  }
}
```

### Planned tests

- **Accuracy:** Place a flat object at a known distance and compare the sensor readings with a ruler. Repeat the test at different distances to check accuracy and consistency.

- **Servo movement:** At the end of each sweep, the servo returns from 180° to 0°. Since this is a much larger movement than the usual 2° step, we may need a longer delay.

- **Missing echoes:** When no echo is received, `pulseIn` times out and returns 0. We will check how often this occurs and determine how to handle these readings.

### What we learned

Reviewing the code helped us understand how motor movement and sensor measurements can work together in a single loop. We also learned the importance of recording each distance alongside its angle and allowing enough time for both the servo to stabilize and the echo to return.

**Next steps:** Get the 2D scanner working reliably and plot the collected data before introducing an additional axis of movement to create a 3D scanner.

---

## Entry 2: Stepper Motor Troubleshooting and the Infrared Sensor

When we got to this stage we worked on a stepper motor circuit and a Sharp infrared distance sensor. The big result is that we got one stepper motor running, which took about two class sessions of troubleshooting.We also wired up the sensor that caught on flames and examined how its output relates to distance.

| Item | Status |
| --- | --- |
| One stepper motor running with a test program | Done |
| Repeatable stepper movement | Not yet tested |
| Sharp infrared sensor wired to the Arduino | Done (temporary joints) |
| Sharp sensor calibrated against known distances | Not yet done |
| Multiple steppers running together | Not started |
| Sensor and motor mounts | Not started |
| Motor movement linked to sensor readings | Not started |

### infrared distance sensor

#### Sensor specifications

We are using a Sharp infrared distance sensor marked 2Y0A21 F 62 A, which belongs to the GP2Y0A21YK0F family. According to its datasheet, it measures distances between 10 and 80 cm.

#### How the sensor works

Unlike our previous ultrasonic sensor, this sensor measures distance using infrared light rather than sound. It uses a method called triangulation, where infrared light reflects off an object and reaches different positions on an internal detector depending on the object's distance. The sensor converts this position into an analog voltage, which the Arduino reads through an analog input pin. To use these readings for scanning, we need to convert the voltage into distance and check its accuracy against known measurements.

Reading the data sheets output voltage vs. distance and voltage vs. inverse distance, These are Sharp's reference curves, not data our group collected.

- **Voltage vs. distance:** Between 10 and 80 cm, the voltage decreases as distance increases, but the relationship is not linear. Below 10 cm, the curve reverses, meaning a very close object can produce the same voltage as a farther object. This is why we need to stay within the sensor's specified range.

- **Voltage vs. inverse distance (1/distance):** This graph is nearly linear across most of the measuring range. It helps explain why using a simple linear equation to convert voltage directly into distance would be inaccurate.

- **White paper vs. gray paper:** The two surfaces produce slightly different voltage readings, so we will need to test different surface types when calibrating our sensor.

#### Mounting rules from Sharp's application note

Since triangulation depends on where reflected light reaches the detector, the sensor's orientation can affect its accuracy. Sharp provides two guidelines that we will consider when designing our sensor mount.

- **Surface boundaries (1):** When scanning a surface with both light and dark sections, the boundary should be parallel to the line connecting the infrared emitter and receiver. Different levels of reflection can cause inaccurate readings even when both sections are the same distance away.

- **Moving targets (2):** Objects should move perpendicular (90°) to the line connecting the emitter and receiver to reduce measurement errors. This direction is relative to the sensor's orientation, not necessarily horizontal to the table.

Before using the sensor for scanning, we plan to compare readings from stationary and moving objects at known distances.

#### Wiring

The sensor has three wires:

| Wire | Arduino connection | For what/Purpose |
| --- | --- | --- |
| Red | 5V | Power |
| Black | GND | Ground reference |
| White | An analog input pin | Output signal |

Matthew and I used scissors to remove some insulation from the wire ends and expose the metal conductors. We then inserted each exposed wire into the female end of a jumper wire and secured the connection with electrical tape. This took around 5 tires because I messed up on securing the connection multiple times by not placing the wire correctly before stamping it. The male ends were connected to the corresponding Arduino pins.

Although this method works for a prototype, electrical tape only holds the wires in place and does not guarantee a reliable electrical connection. For a more durable setup, we should use proper connectors or solder and insulate the joints to prevent them from loosening. Using wire strippers instead of scissors would also make the process more precise.

#### Calibration plan

We are using Colin’s Sensor Prototype and Calibration journal as a reference. He used the same GP2Y0A21YK0F sensor and applied a power regression to the datasheet graph to develop a formula for converting voltage into distance.

### Designing the stepper motor circuit

#### Two power supplies, one shared ground

Since the Arduino cannot power the stepper motor directly, we used an external 12 V supply to power the motor through the driver. The Arduino supplies 5 V to the driver's logic circuit and sends control signals, while the driver controls the current flowing through the motor's coils. Following Pololu's A4988 wiring guide, we used two separate power rails on the breadboard to keep the 5 V and 12 V supplies separate, while maintaining a common ground.

| Connection | Role |
| --- | --- |
| External 12 V rail | Motor power input (VMOT) |
| Arduino 5 V rail | Logic power input (VDD) |
| Common ground | Joins the external supply negative, driver GND and Arduino GND so control signals share a reference |
| Arduino control wires | Carry the STEP and DIR signals |
| Motor wires | Connect the motor's two coils to the driver outputs |

The 12 V and 5 V power rails must remain separate, even though they share a common ground. Connecting the 12 V supply to the Arduino's 5 V pin or the driver's logic inputs could damage the components.

#### The reference diagram

We used a wiring diagram from How To Mechatronics as a reference. It shows how the motor's two coil pairs connect to the driver, how the external supply powers the motor, and how the Arduino provides logic power and STEP and DIR signals. The diagram also includes a common ground and a capacitor across the motor power supply. Since the diagram uses an Arduino Mega and we are using an Uno, we need to make sure our connections match the pins defined in our test code.

### Getting the driver ready to run

#### SLEEP and RESET

At first  the motor did not respond to our commands even though it was receiving power. We solved this by connecting the driver's SLEEP and RESET pins, which let the driver stay active and respond to the Arduino's control signals.

According to the Allegro A4988 datasheet, both the SLEEP and RESET pins are active LOW:

- **SLEEP LOW:** Puts the driver into a low-power mode and disables the motor outputs.
- **RESET LOW:** Resets the internal stepping sequence, disables the outputs, and prevents the driver from responding to STEP signals.

Both pins need to be HIGH for the motor to operate normally. Following Pololu's guidance for boards with a pull-up on SLEEP, we connected RESET to SLEEP to keep RESET at a stable HIGH voltage. Before adding the jumper wire, RESET was likely floating or LOW, which would explain why our motor was not responding.

Just connecting the two pins is not enough if both remain LOW. They must receive the correct logic voltage, which in our setup is 5 V, not 12 V. This experience taught us that one missing connection can stop the entire circuit from working.

#### Adjusting the current limit

We used a different driver for this step. The driver has a small adjustable potentiometer that allows us to control the motor's current limit. To adjust it, we followed these steps:

1. Set the multimeter to DC voltage mode.
2. Connect the black probe to GND.
3. Place the red probe against the metal part of the screwdriver touching the adjustment screw.
4. Slowly turn the screw while monitoring the voltage on the multimeter.

Our target reference voltage was approximately 1.2 V for our particular motor and driver. We managed to reach 1.206 V, which was very close to our target. Throughout this process, we referred to the YouTube tutorial Control a NEMA 17 Stepper Motor with A4988 Driver and Arduino: Full Guide.

**Points to remember:**

- Voltage which we adjusted was known as the reference voltage (VREF), which set the limit of the current rather than measuring the amount of the current which passes through the motor.
- Right value of VREF varies according to the driver board and the rated current of the motor, which was stated by Pololu in their A4988 documentation; hence, we cannot just select any voltage that was suggested for some other board.
- Careful adjustments of the potentiometer were required since the metal screwdriver was also acting as a conductor to the red probe.

### 4. Problem log and lessons

| What happened | Cause (confirmed or suspected) | What we took from it |
| --- | --- | --- |
| We wired the whole circuit without setting the current limit. On power-up the driver burned out and smoked, some wires got hot enough for their insulation to melt, and several stuck together. The driver's heat sink was extremely hot and nearly burned a finger when touched. We unplugged immediately. | We suspect the missing current limit let too much current through for the driver to handle, and that this heated the wires until they melted. But smoke and melted insulation alone can't separate the current setting from a wiring fault or another electrical problem. | Check the driver's settings before running the motor. Replace any damaged wires before another test. Make wiring changes only with power disconnected. Watch carefully where the 12 V and 5 V go. |
| The motor would not move even though it was powered and receiving commands. | SLEEP and RESET were not held HIGH. A floating or LOW RESET is the likely explanation. | Link SLEEP and RESET so both are HIGH. |
| During current-limit adjustment, the multimeter kept reading zero and the value would not change. | One of the drivers we were using was broken. | Swapping to a working driver let us continue. |

#### Troubleshooting the zero reading

One of the most frustrating parts was seeing the multimeter repeatedly display zero no matter how much we adjusted the screw. Although the faulty driver contributed to the problem, a zero reading does not have to mean the driver is broken. Next time, we should check the multimeter settings, power supply, ground connection, and probe placement before replacing any components.

Looking back, we spent too much time adjusting a driver that was not functioning properly. We could have saved ourselves a lot of time by checking each possible cause individually rather than assuming the hardware was working.

### Result: the first working motor

The test program has been run after approximately 2 classes of work. This enables testing of movement before adding distance sensing. The group’s work by hand has included setting up the hardware, adjusting the driver, solving a problem with a zero reading, and testing the motor in class.

Our current motor milestone is one motor run with a test program. We still need to test that its movement is repeatable and connect it to the sensor measurements before we have a working scanner.

### Reflection and next steps

The biggest achievement of our project was to get a stepper motor running with a stepper motor driver after having several failures with different drivers. We also learned how to read out the current limit of a driver, how to change the current limit of a driver and how it is better to first implement the motor and sensor separately before combining them.

Next, we plan to:

- Secure the sensor connections.
- We plan to take measurements of the distance to the sensor at known distances of 10 to 80 cm and compare the results of several measurements of the same distance.
- Build a setup with more than one stepper motor running in parallel.
- Laser-cut or 3D-print mounts for the sensor and the motors.

### AI use

The stepper motor test code was generated by ChatGPT as well as help with explaining the circuit and sensor concepts that were not understood. The graphs and images in Entry 2 (distance-response graph, wiring diagram, photos, and sensor-orientation diagrams) were also explained by AI.

---

### The first attempt: smoke

We built the full stepper circuit but never set the driver's current limit. When we powered it on, the driver burned out and gave off smoke, some wires got hot enough that their insulation melted and fused together, and the driver's heat sink was hot enough to nearly burn a finger. We unplugged everything immediately.

Our best explanation is that the unset current limit let too much current through for the driver to handle. We should be honest that the smoke and melted insulation only prove something got extremely hot. They do not tell us whether the cause was the current setting, a wiring mistake, or another electrical fault.

**Lessons from this:**

- Check the driver's settings before running the motor.
- Replace any damaged wires before the next test.
- Change wiring only with power disconnected.
- Track carefully where the 12 V and 5 V supplies go.

### How the circuit is laid out

[Insert photo: full stepper setup with the Arduino at lower left, the driver on the breadboard, and the motor on the right]

The breadboard has two separate power rails. A 12 V external supply feeds the motor side of the driver, and the Arduino's 5 V feeds the driver's logic side. The Arduino only sends control signals, while the driver switches current through the motor's coils from the external supply. This keeps the motor's heavy power demands away from the Arduino, as shown in Pololu's A4988 wiring guide.

| Connection | Purpose |
| --- | --- |
| External 12 V rail | Motor power input (VMOT) |
| Arduino 5 V rail | Logic power input (VDD) |
| Common ground | Ties together the supply negative, driver GND and Arduino GND so signals share a reference |
| Arduino control wires | Carry the STEP and DIR signals |
| Motor wires | Connect the motor's two coils to the driver outputs |

The 12 V and 5 V positive rails must stay separate. Sharing a ground does not mean joining the supplies. The 12 V supply must never touch the Arduino's 5 V pin or the driver's logic inputs.

We followed a wiring diagram credited to How To Mechatronics. It shows an Arduino Mega, while our build uses an Uno, so the control wires on our Uno have to match the pins in our test code. The diagram shows the two motor coil pairs going to the driver, the external supply powering the motor side, the Arduino providing logic power plus STEP and DIR, the shared ground, and a capacitor across the motor supply.

[Insert reference wiring diagram]

### Why SLEEP and RESET had to be connected

The motor would not move until we linked the driver's SLEEP and RESET pins together. Power and movement commands alone were not enough, because these two pins decide whether the driver is ready to operate.

[Insert close-up photo of the driver wiring with the SLEEP/RESET jumper]

On an A4988-type driver both pins are active LOW (see the Allegro A4988 data sheet):

- LOW on SLEEP puts the chip into a low-power state and switches the motor outputs off.
- LOW on RESET resets the internal step sequence, switches the outputs off and makes the driver ignore STEP commands.

Both must therefore be HIGH for normal stepping. On carriers with a pull-up on SLEEP, Pololu describes linking RESET to SLEEP so RESET is also pulled HIGH rather than floating at an undefined voltage. A floating or LOW RESET is the likely reason our motor did nothing before the jumper. What matters is that both pins sit HIGH at the correct logic voltage. Tying two pins together that are both LOW would not work, and driving each HIGH separately is also valid. In our setup these pins belong to the 5 V logic side, not the 12 V motor rail. It was a good reminder that one small connection can stop a whole circuit.

### Setting the current limit with a multimeter

We switched to a different driver and set its current limit by adjusting the small potentiometer screw. The steps were:

1. Set the multimeter to DC voltage.
2. Put the black probe on GND.
3. Touch the red probe to the metal shaft of a screwdriver resting on the potentiometer screw.
4. Turn the screw and watch the reading.

We aimed for a reference voltage of about 1.2 V, and the meter showed 1.206 V. We followed the YouTube guide Control a NEMA 17 Stepper Motor with A4988 Driver and Arduino: Full Guide.

[Insert photo: screwdriver on the potentiometer with the meter reading 1.206 V]

This voltage is the reference voltage (VREF), and it sets the current limit. The meter is not measuring motor current directly. The right VREF depends on the specific driver board and the motor's rated current, so we have to use the instructions for our own driver rather than copying a number from another board (Pololu's A4988 documentation explains the relationship). Because the red probe runs through a metal screwdriver, touching a neighbouring pin could short the circuit, so this step needed care.

### The reading that stayed at zero

For a long time the meter kept showing zero and nothing we did changed it. Eventually we found that one of our drivers was broken. Swapping in a working one let us continue, and after about two classes we got the motor running.

A zero reading alone does not prove a driver is dead. Next time we will first check the meter's DC setting, the power supply, the ground connection, and whether the probes are on the right points. The real lesson was to test one assumption at a time, because we had spent ages trying to adjust hardware that could never give the reading we needed.

### First successful motor test

We ran a test program and got one stepper motor turning. This gives us a way to test movement before combining it with distance sensing. ChatGPT generated the test code. Our hands-on work was wiring, adjusting the driver, troubleshooting the zero reading and testing the motor in class.

This is our current milestone: one motor has run with a test program. We still have to confirm repeatable movement and connect it to the sensor measurements before it counts as a working scanner.

### Wiring the Sharp infrared sensor

We also worked on a Sharp infrared distance sensor marked 2Y0A21 F 62 A (the GP2Y0A21YK0F family).

| Sensor wire | Arduino connection | Purpose |
| --- | --- | --- |
| Red | 5V | Power |
| Black | GND | Ground reference |
| White | An analog input pin | Output signal |

The wire ends were still insulated, so we used scissors to strip enough insulation to expose the metal. Each bare wire went into the female end of a male-to-female jumper wire, and we secured each joint with electrical tape. The male ends then plugged into the Arduino connections above.

This works for the prototype, but tape only holds the joint in place and the conductors still need firm metal contact. A more permanent version should use proper connectors or soldered, insulated joints so movement does not loosen anything. Wire strippers would also give much better control than scissors.

For calibration, we referred to Colin's Sensor Prototype and Calibration journal. It covers the same GP2Y0A21YK0F sensor, fits a power regression to the data-sheet graph, and checks the results with a ruler. We plan to follow the same approach once our sensor is wired.

### How the infrared sensor measures distance

This sensor works very differently from the ultrasonic one in our first prototype, which timed an echo. The Sharp sensor emits infrared light that reflects off an object and enters a receiver. It uses triangulation: as the object's distance changes, the reflected light lands on a different spot on a position-sensitive detector inside the sensor. Internal electronics convert that position into an analog output voltage. The data sheet specifies a measuring range of 10 to 80 cm. The Arduino reads the voltage on an analog pin, and we will need to convert it into a distance and check it against known measurements.

### Reading the response graphs

[Insert Sharp graphs: output voltage vs. distance, and voltage vs. inverse distance, for white and gray paper]

These are reference curves from the data sheet, not measurements we collected.

- **Upper graph (voltage vs. distance):** voltage generally falls as distance grows across the 10 to 80 cm range. The curve is not straight, so equal voltage changes do not mean equal distance changes. Below about 10 cm the curve turns around, so a very close object can give the same voltage as a farther one. Objects should stay inside the specified range.

- **Lower graph (voltage vs. 1/distance):** much of the useful range becomes nearly a straight line, which explains why a simple linear conversion would fit the upper graph poorly.

- **White vs. gray paper:** the two curves differ, which is a reminder to test several surfaces when calibrating.

### Mounting considerations from Sharp's application note

Triangulation depends on where the reflected light lands, so how the sensor is oriented matters.

- **Surface boundaries (section 3-1):** if the target has a boundary between differently reflective areas, such as dark beside light, keep that boundary parallel to the imaginary line joining the centres of the emitter and receiver. This reduces errors near the boundary, since uneven reflection can disturb the reading even when both sections are the same distance away.

- **Moving targets (section 3-2):** a target moving through the sensor's view should travel perpendicular (90°) to the emitter-to-receiver line to reduce movement-related errors. The arrows in the diagram are relative to the sensor's orientation, not a requirement to move horizontally across a table.

[Insert both orientation diagrams]

These two points will guide the sensor mount design. We plan to compare readings from stationary and moving targets at known distances before trusting the data for scanning.

### Reflection and next steps

Our biggest achievement is getting a stepper motor running after a failed driver and many frustrating attempts. We learned how to check what a driver is currently set to accept, how to adjust its current limit, and why it helps to isolate the motor and sensor work so each part is understood before they are combined.

Next steps:

- Secure the sensor connections.
- Record sensor readings at known distances between 10 and 80 cm and compare repeated measurements.
- Build a setup with multiple stepper motors running at the same time.
- Laser-cut or 3D-print mounts for the sensor and motors.

### AI Use

ChatGPT generated the Arduino scanner code and the stepper motor test code. Our group supplied the project experiences, photos, diagrams and reference links, and carried out the wiring, current-limit adjustment, troubleshooting and motor tests.


## Entry 3: Mechanical Design, CAD, and 3D Reconstruction

### Transitioning from a Prototype to a Complete Scanning System

Our first prototype used a servo and ultrasonic sensor to scan one horizontal plane. After completing one stepper motor setup and adding the Sharp infrared sensor shown in Entry 2, we took the next steps in creating a 3D scanner. Just measuring distance is not enough to find a point in space, we also need to find the sensor’s position, direction, and object orientation. Three NEMA 17 stepper motors allow us to make these controlled movements.

| **Axis** | **Mechanical Function** |
| --- | --- |
| Pan | Rotates the sensor horizontally to collect measurements across the object. |
| Tilt | The vertical motor can change the angle of the sensor to make measurements higher or lower. |
| Turntable | The rotation motor can rotate the object to allow other areas of the object to be scanned. |

The Arduino Uno controls all 3 stepper motors and takes readings from the Sharp GP2Y0A21YK0F infrared sensor. The computer calculates spatial coordinates using the distances from the sensor and the three stepper motor angles. Together, these form a point cloud which describes the surface of the object.

### Developing the Mechanical Structure in Onshape

We modeled the scanner in [Onshape](https://cad.onshape.com/documents/73eb3c2c3d4ffcfd2e019c6a/v/22927e7e6b0fd6401f14e8e0/e/716f8a040d7abc4b4a435a54) before manufacturing its components. We used Onshape’s programming language FeatureScript to make some solid geometry models, combine different parts together, and cut holes for bolts. The parts automatically updated when changing dimensions because of parametric modeling, making revisions easy.

The base doesn’t move while the lower motor turns the frame sideways and the upper motor turns the frame sideways and up and down. We also imported 3D models of the motors and electronics into the assembly to make sure we had proper clearance and everything fit.

Structural Reinforcement and Dimensional Adjustments

It’s crucial for the frame to be as rigid as possible because if the frame bends or moves it would change the measurement angle. To prevent this, we strengthened the frame and deepened the upper beam. We also thickened the arm and added a triangular brace. Lastly, we shortened the scanner’s height and made the base wider.

| **Design Feature** | **Final Specification** |
| --- | --- |
| Distance between motor centers | Reduced from 95 mm to 70 mm |
| Reduction in overall height | 25 mm |
| Overall scanner height | Approximately 260.5 mm |
| Base dimensions | 180 × 180 mm |
| Arduino mounting spacers | 12 mm |
| Arduino mounting screws | Three M2 screws |

We’ve repositioned the Arduino on the other side of the structure and added 12 mm spacers to raise it, allowing better access to its ports. To secure the board we used three M2 screws, leaving the last corner to be supported by a support post since the connector doesn’t leave enough room for a screw head.

[Original CAD model — Revision J](https://matthewma11.github.io/assets/arduino-3d-scanner/entry-3/scanner-compact.jpg)

*Figure: Sensor supported by the orange arm above the motor assembly, Arduino mounted to the side of the structure.*

In Onshape, we used assembly joints to simulate the motion of the scanner, making sure that the arm is free to tilt both ways without coming in contact with the structure, before returning it to the HOME position.

### Designing a Material-Efficient Rotating Platform

Instead of moving the whole scanner around the object, the object rotates on a turntable. To save time and space, we designed the turntable in the same Onshape document with a similar motor to the other one. To minimize use of filament, the large base was replaced with an open frame structure and a thin plate was designed instead of curved walls.

[View the original circular platform design](https://matthewma11.github.io/assets/arduino-3d-scanner/entry-3/platform-first-design.jpg)

*Figure: Original turntable design, prior to replacing curved wall with support posts.*

The base was enlarged to 160mm in width and 10x10mm posts with diagonal braces 8mm in width were added to resist side-to-side forces. One of the side braces is left out to install the motor horizontally and screw it on to its shelf.

### Platform Dimensions and Rotational Support

A 150 mm rotating plate is positioned above a PTFE ring to reduce friction. There is a small gap between the frame and the plate so there is no friction when the plate is rotating.

| **Platform Feature** | **Measurement** |
| --- | --- |
| X-shaped base width | 160 mm |
| Supporting post cross-section | 10 × 10 mm |
| Diagonal brace size | 8 mm |
| Rotating plate diameter | 150 mm |
| Plate thickness | 3 mm |
| Height of plate surface | 193.5 mm |
| Height of upright sensor center | 236.5 mm |
| Vertical difference | 43 mm |

The upright sensor is 236.5 − 193.5 = 43 mm (4.3 cm) above the rotating plate. This has to be factored in when using the Scanner Studio software.

### Connecting the Rotating Plate to the Motor Shaft

The hub of the plate houses the shaft of the motor. We shortened this hub from 26.5 mm to 12 mm and attached it to the motor with adhesive instead of a clamp.

The motor has a round shaft which could slip in a round hole. For this reason we used a d-shaped hole on the plate. The flat of the d-shaped hole assists with transfer of torque to rotate the plate. We used adhesive to stop the plate from detaching. The 5 mm motor shaft fits into the 5.2 mm hole on the plate. The flat part of the d shape is 2.1 mm from the center. This is to allow for printing tolerance. We intended on testing the fit of the shaft in the hole before applying any adhesive.

### Preparing the CAD Models for 3D Printing

We exported two STL files, one for the frame, the other for the plate and its hub. We imported these files into Bambu Studio to prepare for printing on the Bambu Lab P1S.

| **Printing Parameter** | **Selected Setting** |
| --- | --- |
| Printer | Bambu Lab P1S |
| Material | PLA |
| Nozzle diameter | 0.4 mm |
| Layer height | 0.28 mm |
| Printing profile | Extra Draft |
| Wall count | 3 |
| Infill density | 15% |
| Infill pattern | Gyroid |
| Support structure | Tree supports |
| Estimated frame printing time | 5 hours 55 minutes |
| Estimated PLA consumption | 213 g |

The frame was set up upright with its feet touching the print bed and the plate was set up with its hub facing up. Gyroid infill was selected to save on material. Three outer walls were used for strength. Tree supports were used to hold up overhangs during the print. Print time was estimated at 5 hours 55 minutes, using 213g of PLA to print the frame. Supports would need to be printed and removed separately for the plate.

### Programming the Three-Motor Control System

Our single-motor design evolved into the ThreeMotorScanner V2. This is also an Arduino based design with three NEMA 17 motors and three separate A4988 motor driver boards. The drivers regulate the current supplied to the motor by the motor power supply. As discussed in Entry 2, the ground of the motor power supply should be connected to the Arduino logic ground. The driver for each motor must have its current limit adjusted to be appropriate for that motor.

Each pulse on the STEP pin will move the motor either one step or microstep in the direction selected by the DIR pin. All three motor drivers have their active-low ENABLE pin tied to Arduino pin D8.

### Arduino Pin Configuration

| **Component or Signal** | **Arduino Uno Pin** |
| --- | --- |
| Sharp infrared sensor output | A0 |
| Pan motor STEP | D2 |
| Pan motor DIR | D3 |
| Tilt motor STEP | D4 |
| Tilt motor DIR | D5 |
| Turntable motor STEP | D6 |
| Turntable motor DIR | D7 |
| Shared ENABLE | D8 (active LOW) |

### Converting Angular Positions into Motor Pulses

The program converts the requested motor angle into a pulse count using:

N = round(θP / 360)

N is the number of pulses, θ is the angle rotated in degrees and P is the number of pulses in one complete rotation. For example if there are 200 full steps in one rotation then each step rotates 360/200 which is 1.8 degrees. To rotate 90 degrees we would need to generate (90 \* 200) / 360 which is 50 pulses.

Micro stepping can break each of the full steps down further. With 1/8 micro stepping there are 1600 steps in a rotation. This would make each step 0.225 degrees. At 1/16 micro stepping there are 3200 steps in a rotation (each step being 0.1125 degrees).

### Establishing an Efficient Scanning Sequence

The scan pattern is horizontal first. The turntable doesn’t move while the pan motor is operating. When the row is finished the tilt motor increases the elevation of the sensor. The pan motor moves the sensor back across in the opposite direction. Moving back and forth decreases any unnecessary movement of the platform. Once the platform has finished scanning that row it rotates to provide a different view of the object.

### Processing Infrared Sensor Measurements

To decrease vibration the code adds a delay of 150ms before any measurement. It then takes three readings on the A0 pin with 50ms in between them and averages them to minimize error. This is shown below in the code.

```cpp
float adc = sum / 3.0;

float voltage = adc * ADC_REFERENCE_V / 1023.0;

float distance = voltage > 0
  ? DISTANCE_K * powf(voltage, DISTANCE_EXPONENT)
  : -1;
```

The Arduino has a 10 bit ADC (Analog to Digital Converter). This takes the sensor’s analog signal and converts it to a number between 0 and 1023. The reading is converted to volts as shown below.

V = (average ADC × Vref) / 1023

As mentioned previously in Entry 2, to approximate the non-linear response of the sensor the equation d = KV^n can be used. Using the values K = 27.86 and n = -1.15 we get:

d = 27.86V^(−1.15)

This is a best estimate based on the response of the sensor, it hasn’t been verified by testing. To check its accuracy we will compare distances calculated with this equation to actual physical distances measured with a ruler. If the sensor returns a voltage of zero then -1 is displayed to let the user know the reading was bad. If the reading is not between 10cm and 80cm then ‘OUT_OF_RANGE’ is displayed. The Arduino then transmits 3 angles, the distance, and the average of the ADC readings over USB using serial communication at 115200 baud, which matches the computer’s communication speed.

[View the ThreeMotorScanner Arduino sketch](https://github.com/MatthewMa11/MatthewMa11.github.io/blob/main/assets/arduino-3d-scanner/entry-3/ThreeMotorScanner.ino)

### Developing Scanner Studio

Scanner Studio uses two primary technologies to convert the data it receives to generate a 3D point cloud:

| **Technology** | **Purpose** |
| --- | --- |
| Web Serial API | Establishes communication between the browser and Arduino through USB. |
| Three.js | Renders the calculated three-dimensional coordinates as an interactive point cloud. |

Users can look around the model by spinning the virtual visualization.

### Calculating Three-Dimensional Coordinates

The position of the sensor must be factored in, not just its angle, in Scanner Studio. The sensor is located 7 cm above the joint for tilting. Therefore, when the arm tilts, the sensor moves in an arc. Measurement calculations use the line of sight of the sensor, as follows:

p = s + d û

p is the 3D position of the point, s is the 3D position of the sensor, d is the distance, and û is the unit vector representing direction. The position of the point is then determined relative to the center of the turntable. Accounting for the offset of the sensor is necessary to prevent error with changes in the angle of tilt.

### Compensating for Turntable Rotation

Points of the object being scanned can be seen from different views by rotating the turntable. If not adjusted, different scans of the same object would have different point locations. Scanner studio rotates each scan by an equal and opposite angle to that of the turntable to align each measurement with respect to the coordinate system of the object being scanned.

### Calibrating the Physical and Digital Systems

The CAD model currently provides these values:

| **Calibration Parameter** | **Measurement** |
| --- | --- |
| Sensor offset above tilt joint | 7 cm |
| Distance from scanner's rotational reference point to turntable center | 25 cm |
| Sensor height above platform in upright position | 4.3 cm |

### We will need to update the height of the platform in Scanner Studio, and check other measurements of the physical model. Differences between the actual model and the CAD model can result from both the printing and the assembly process.

### Users can also calibrate the sensor by entering the true distances of 2 points. Then any point between the 2 can be verified. The user can easily change the calibration and reconstruct the point cloud with new settings since the original measurements are saved. The demo scan is done with fake measurements to generate data, whereas real scanning would result in data loss for areas of the object being scanned that the sensor can’t see.

### Exporting Scan Data

Users have the option to hide the platform and background and export scans in 3 formats:

| **File Format** | **Information Preserved** |
| --- | --- |
| PLY | The visible three-dimensional points forming the reconstructed object. |
| CSV | Original numerical measurements for further analysis in spreadsheet software. |
| JSON | The complete scanning session, including measurements, configuration settings, and scanning progress. |

### Establishing Reference Positions and Operational Controls

Prior to starting the scan, we manually position the sensor and turntable and use the 'Set Zero' feature to create their home position. From then on, the Arduino counts the STEP pulses to determine the relative angle of the turntable. This is an open loop control system, which means that any missing step of the motor would go unnoticed. Therefore accurate position alignment is of extreme importance. Scanner Studio includes other scan features as well:

| **Control** | **Function** |
| --- | --- |
| Set zero | Establishes the current motor positions as the angular reference points. |
| Stop | Stops the scan, and locks the motors in place. |
| Return home | Commands the motors to return to their defined zero positions. |
| Communication timeout | Stops the scan automatically if the browser doesn't send data for 8 seconds. |

### Software Verification and Compilation

We tested the software to confirm its coordinate conversion function and to make sure it is ready to use with the hardware.

| **Verification** | **Result** |
| --- | --- |
| Software tests | 24 / 24 passed |
| Arduino program storage | 9,396 bytes |
| Working memory for global variables | 357 bytes |
| Arduino compilation | Successful |

### We ran 24 tests on the software, including tests of rotating the turntable, and we were able to open saved files. All 24 tests were successful. This software was then compiled on an Arduino Uno and used 9,396 bytes of storage space, as well as 357 bytes of working memory for variables. While we believe the software functions correctly, we cannot say the same for the actual hardware.

### Final Assembly and Hardware Testing

After finishing the design, we manufactured and assembled the physical scanner and rotating platform.

[View our assembled scanner and turntable](https://matthewma11.github.io/assets/arduino-3d-scanner/entry-3/final-product.jpg)

*Figure: This system consists of the yellow platform rotating the blue sample, with the white mechanism positioning the IR sensor above the motor. Other electronics are mounted on the side of the scanner mechanism.*

The initial hardware test was successful. This was great news, as in entry 2, we spent two whole class periods troubleshooting a motor and finally burned it and the driver out. We still don't know how accurate the point cloud measurements are, nor how repeatable the scans are.

### Reflection and Future Development

With this stage I started realizing that in order to do software engineering, I also have to think about mechanical design. For example, to adjust the height of the platform, we had to change the reference height in Scanner Studio as well. Without this adjustment, scanning an object on the platform would provide an incorrect z-axis measurement. The consistency and accuracy of a scan is dependent on all of these parameters working in unison.

Our next step is to scan the same object more than once, measure it with a ruler, and see if the measurements match. This is used to test both accuracy and repeatability. Some other things to look at include: the final assembly, IR conversion constants, and any steps the motors may have missed.

### Project Resources

- [Onshape scanner and rotating platform assembly](https://cad.onshape.com/documents/73eb3c2c3d4ffcfd2e019c6a/v/22927e7e6b0fd6401f14e8e0/e/716f8a040d7abc4b4a435a54)
- [Compact scanner CAD model — Revision J](https://matthewma11.github.io/assets/arduino-3d-scanner/entry-3/scanner-compact.jpg)
- [Original rotating platform design](https://matthewma11.github.io/assets/arduino-3d-scanner/entry-3/platform-first-design.jpg)
- [ThreeMotorScanner Arduino program](https://github.com/MatthewMa11/MatthewMa11.github.io/blob/main/assets/arduino-3d-scanner/entry-3/ThreeMotorScanner.ino)
- [Photograph of the assembled scanner](https://matthewma11.github.io/assets/arduino-3d-scanner/entry-3/final-product.jpg)

### AI Usage

With ChatGPT and Codex, we developed Onshape FeatureScripts, the Arduino code, and Scanner Studio code. They also reviewed our mechanical designs, created the software, made the STL files, and figured out how much 3D printing we would need to do. They also wrote this journal entry. Revisions of the design were made to use less 3D printing material, to lower the platform of the scanner, and make the hub shorter. All group members helped build the hardware.
