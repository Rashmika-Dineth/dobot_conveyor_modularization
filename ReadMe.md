# Conveyor Belt Modularisation and Height Adjustment

## Work Log -- 1--3 December 2026

### Project overview

During 1--3 December 2026, work was carried out to develop the conveyor
belt into a **standalone, modular unit** that can be used in different
locations and integrated into other automation setups.

The work included updating the conveyor's power and control
arrangements, installing the stepper motor control hardware, developing
the Arduino pulse-control program, and assembling and wiring the system.
A new adjustable leg knob was also designed in 3D to increase the
overall height of the conveyor belt.

### Work completed

#### 1. Conveyor height adjustment -- 3D design

-   Designed a leg knob for the conveyor belt to allow its height to be
    increased.
-   Created a 3D design for the new component.
-   The design supports the mechanical modification needed to raise the
    conveyor belt.

<table>
  <tr>
    <td>
      <img src="./Images/Image (14).JPG" alt="DOBOT M1 SCARA – Day 1" width="500">
    </td>
    <td>
      <img src="./Images/Image (15).JPG" alt="DOBOT M1 SCARA – Day 1" width="500">
    </td>
  </tr>
</table>

[Stand Nob Design](./3D_design/Stand_Nob.stl)

<table>
  <tr>
    <td>
      <img src="./Images/Image (6).jpg" alt="DOBOT M1 SCARA – Day 1" width="500">
    </td>
    <td>
      <img src="./Images/Image (8).jpg" alt="DOBOT M1 SCARA – Day 1" width="500">
    </td>
  </tr>
</table>

#### 2. DIN rail installation

-   Mounted a DIN rail on the conveyor belt.
-   Prepared the conveyor for mounting the electrical and control
    components in an organised way.

<table>
  <tr>
    <td>
      <img src="./Images/Image (1).jpg" alt="DOBOT M1 SCARA – Day 1" width="500">
    </td>
    <td>
      <img src="./Images/Image (2).jpg" alt="DOBOT M1 SCARA – Day 1" width="500">
    </td>
  </tr>
</table>

#### 3. Power supply update

-   Updated the 12 V power supply arrangement to provide a 12 V supply
    for the conveyor control system.
-   Prepared the power distribution for the installed electronics.


#### 4. Stepper motor driver installation

-   Mounted the stepper motor driver on the DIN rail.
-   Prepared the driver connections for integration with the Arduino and
    stepper motor.

<table>
  <tr>
    <td>
      <img src="./Images/Image (3).jpg" alt="DOBOT M1 SCARA – Day 1" width="500">
    </td>
    <td>
      <img src="./Images/Image (4).jpg" alt="DOBOT M1 SCARA – Day 1" width="500">
    </td>
  </tr>
</table>

The settings are set as following, 

 - Pulsus per revolution is 200. So, S1-ON, S2-ON S3-OFF

 - The surrent of the motor is set to 1A and Peak is set to 1.2A. So, S4-ON, S5-OFF, S6-ON 

<table>
  <tr>
    <td>
      <img src="./Images/Image (23).jpg" alt="DOBOT M1 SCARA – Day 1" width="500">
    </td>
    <td>
      <img src="./Images/Image (21).jpg" alt="DOBOT M1 SCARA – Day 1" width="500">
    </td>
  </tr>
</table>

#### 5. Arduino installation and program update

-   Mounted the Arduino board as part of the conveyor control unit.
-   Updated the Arduino program to generate the required step pulses for
    controlling the stepper motor.
-   Prepared the Arduino control arrangement for operation as part of
    the modular conveyor system.

    [The Arduino code can be found here](./Code/ArduinoCode.ino)

    ![](./Images/Image%20(17).JPG)

#### 6. Soldering and system wiring

-   Completed the required soldering work.
-   Wired the Arduino, stepper motor driver, power supply and associated
    connections.

![](./Images/Image%20(16).jpg)

-   Organised the electrical connections to make the conveyor a
    self-contained module that can be moved and used in different
    locations.

<table>
  <tr>
    <td>
      <img src="./Images/Image (5).jpg" alt="DOBOT M1 SCARA – Day 1" width="500">
    </td>
    <td>
      <img src="./Images/Image (7).jpg" alt="DOBOT M1 SCARA – Day 1" width="500">
    </td>
  </tr>
</table>

#### 7. Why use LM7805 as 5V voltage regulator. 

- The system was designed to use a single power source to supply both the motor and the microcontroller responsible for generating the pulse signals.

- The microcontroller module can be easily replaced with any pulse-generation module or another microcontroller. Therefore, the required operating voltage for the module is either 5 V or 3.3 V, depending on the selected device.

- According to the [LM7805 datasheet](https://cdn.sparkfun.com/assets/1/7/7/3/2/LM7805.pdf), the maximum allowable power dissipation (PD) is less than 15 W. During the experiment, the measured current consumption ranged from 70 mA to 170 mA. Since the voltage regulator drops the input voltage from 12 V to 5 V, the voltage difference is 7 V. Using the power dissipation formula (P = V \times I), the maximum power dissipation is:

- [
P = 7 \times 0.17 = 1.19,W
]

![](./Images/Image%20(18).JPG)

- Therefore, the maximum estimated power dissipation is approximately 1.19 W, which is well below the specified maximum allowable power dissipation of 15 W.

### Completed outcome

-   Completed the assembly and wiring of **four conveyor control
    units**.
-   Integrated the power supply, Arduino and stepper motor driver into
    the conveyor setup.
-   Updated the Arduino pulse-generation program.
-   Designed a leg knob to support increasing the conveyor belt height.
-   Developed the conveyor setup as a modular unit that can be used
    wherever it is required.

<table>
  <tr>
    <td>
      <img src="./Images/Image (9).jpg" alt="DOBOT M1 SCARA – Day 1" width="500">
    </td>
    <td>
      <img src="./Images/Image (10).jpg" alt="DOBOT M1 SCARA – Day 1" width="500">
    </td>
  </tr>
    <tr>
    <td>
      <img src="./Images/Image (11).jpg" alt="DOBOT M1 SCARA – Day 1" width="500">
    </td>
    <td>
      <img src="./Images/Image (12).jpg" alt="DOBOT M1 SCARA – Day 1" width="500">
    </td>
  </tr>
</table>

### How to connect with dobot

![](./Images/Image%20(20).jpg)

### Summary

The work completed from 1--3 December 2026 focused on making the
conveyor belt a portable and reusable automation module. The electrical
and control components were installed, the Arduino pulse-control program
was updated, and the system was soldered and wired. In addition, a
3D-designed leg knob was developed to increase the conveyor belt height.
A total of four completed units were produced.
