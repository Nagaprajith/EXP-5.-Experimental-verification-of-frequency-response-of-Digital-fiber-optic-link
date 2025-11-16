# EXP-5.-Experimental-verification-of-frequency-response-of-Digital-fiber-optic-link
## AIM

To analyze the relationship between input and received signal of a 600nm fiber optic cable using digital link.

## EQUIPMENTS REQUIRED

~~~
Fiber optic trainer kit ST 2502
Power supply
Patch cords
CRO (Cathode Ray Oscilloscope)
660 nm fiber cable
~~~

## THEORY 

~~~
Fiber optic links can be used for transmission of digital as well as analog signals. A fiber optic link typically consists of three main elements:

Transmitter: Converts the electrical input signal into optical (light) energy.
Optical Fiber: Serves as the transmission medium for the light signal.
Receiver: Converts the received light back into an electrical signal, preserving the original signal pattern.
~~~

## PROCEDURE

~~~
Connect the power supply to the board.
Ensure that all switched faults are set to ‘Off’.
Make the following connections:
a. Connect the 1 KHz square wave output to emitter 1's input.
b. Connect the fiber optic cable between emitter output and detector input.
c. Connect detector 1's output to comparator 1’s input.
d. Connect comparator 1's output to AC amplifier 1's input.
On the board, switch emitter 1's driver to digital mode.
Switch on the power.
Monitor both the inputs to comparator 1 (TP13 & TP14). Slowly adjust the comparator's bias preset until the DC level on TP13 lies midway between the high and low levels of the signal on TP14.
Observe the input to emitter 1 (TP5) and the output from AC amplifier 1 (TP28). Verify that both signals are identical.
Vary the frequency between 10 Hz to 1 MHz and observe the output voltage for a constant input voltage of 5V.
Calculate the bandwidth by determining the gain in decibels (dB).
~~~

## BLOCK DIAGRAM & CONNECTION DIAGRAM

![WhatsApp Image 2025-11-16 at 15 38 05_a394ed59](https://github.com/user-attachments/assets/c0c8f713-3ebf-4ca2-ad4e-bb9a81cbd3a2)

## TABULATION

![WhatsApp Image 2025-11-16 at 15 38 24_66efdc43](https://github.com/user-attachments/assets/3c33b77d-1f3c-4081-8f0e-9b10c4c02976)

Transmission through Digital Link

|Frequency (Hz)	|Output Signal| Amplitude (Vo)|	Gain = Vo/Vi	Gain in dB|
|---------------|-------------|---------------|-------------------------|
|        300Hz  |      2.5v   |      0.5      |       -6.02             |
|        1KHz   |      32v    |      6.4      |        16.12            |
|        2KHz   |      34v    |      6.8      |        16.6             |
|        5KHz   |      36v    |      7.2      |        17.14            |
|        10KHz  |      37v    |      7.4      |        17.38            |
|        20KHz  |      37v    |      7.4      |        17.38            |
|        50KHz  |      37v    |      7.4      |        17.38            |
|        100KHz |      27v    |      5.4      |        14.64            |
|        250KHz |      12.7v  |      5.11     |        14.16            |

## MODEL GRAPH

![WhatsApp Image 2025-11-16 at 15 38 28_0b2875e0](https://github.com/user-attachments/assets/bc203110-bcca-418e-9033-462a9ce11709)
![WhatsApp Image 2025-11-16 at 15 39 11_6bd2c734](https://github.com/user-attachments/assets/c39f00d5-0cc6-41ce-8526-cdb97773cefd)

## RESULT
Thus the frequency response of Digital fiber optic link has been verified sucessfully
