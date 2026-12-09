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

(Please edit this to match what you actually did.) ChatGPT generated the Arduino scanner code and the stepper motor test code. [Add any other ways you used AI, such as help with wording or explaining the references.] Our group supplied the project experiences, photos, diagrams and reference links, and carried out the wiring, current-limit adjustment, troubleshooting and motor tests.
