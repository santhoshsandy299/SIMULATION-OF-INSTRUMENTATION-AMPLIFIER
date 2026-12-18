# SIMULATION OF INSTRUMENTATION AMPLIFIER

## AIM
To design and simulate an instrumentation amplifier circuit using an operational amplifier and verify its gain and output voltage.

## SOFTWARE REQUIRED
- LTspice / Multisim / Proteus
- Operational Amplifier (Op-Amp)
- Resistors
- DC Voltage Source

## THEORY
An instrumentation amplifier is a type of differential amplifier used to amplify small differential signals in the presence of large common-mode signals.

It provides high input impedance, high common-mode rejection ratio (CMRR), low noise and accurate amplification.

It is commonly used in medical equipment, sensor interfacing, measurement systems and industrial applications.

## CIRCUIT DESCRIPTION
The instrumentation amplifier consists of three operational amplifiers.

- The first two op-amps act as input buffer amplifiers.
- The third op-amp acts as a differential amplifier.
- The resistor network determines the overall voltage gain.
- The output voltage is proportional to the difference between the two input voltages.

## GAIN EQUATION

For a three-op-amp instrumentation amplifier:

\[
A_v=\left(1+\frac{2R_1}{R_G}\right)
\left(\frac{R_3}{R_2}\right)
\]

The output voltage is:

\[
V_{out}=A_v(V_2-V_1)
\]

Where:

- \(R_1,R_2,R_3\) = Resistors
- \(R_G\) = Gain-setting resistor
- \(V_1,V_2\) = Input voltages
- \(A_v\) = Voltage gain

## SIMULATION PROCEDURE

1. Open the simulation software.
2. Select three operational amplifiers.
3. Connect the op-amps to form an instrumentation amplifier.
4. Connect the input voltage sources to the first two op-amps.
5. Connect the resistor network and gain-setting resistor.
6. Provide the required DC power supply.
7. Connect the output to a voltage measurement instrument.
8. Run the simulation.
9. Observe and record the output voltage.
10. Verify the simulated output with the theoretical output.

## OBSERVATION TABLE

<img width="900" height="1600" alt="image" src="https://github.com/user-attachments/assets/caa26203-68d0-47b2-8175-4913461d1853" />

## RESULT
Thus, the instrumentation amplifier circuit was designed and simulated successfully. The output voltage was observed and verified with the theoretical gain equation
<img width="900" height="1600" alt="image" src="https://github.com/user-attachments/assets/e8aca358-b596-4f13-9d4b-a752b994b64f" />

