# EXP-5.-Experimental-verification-of-frequency-response-of-Digital-fiber-optic-link
## AIM

To study an 660nm & 950nm Fiber Optic Digital Link. Here you will study how digital Signal can be transmitted over Fiber Cable & reproduced at the receiver end.

## EQUIPMENTS REQUIRED

~~~
	Link-B Kit with power supply.
	Patch chords.
	20MHz Dual Channel Oscilloscope.
	1 MHz Function Generator.
	1 Meter Fiber Cable.
~~~

## THEORY 

Fiber optic links can be used for transmission of digital as well as analog signals. Basically a fiber optic link contains three main elements, a transmitter, an optical fiber and a receiver. The transmitter module takes the input signal in electrical form and then transforms it into optical (light) energy containing the same information. The optical fiber is the medium which takes the energy to the receiver. At the receiver light is converted back into electrical form with the same pattern as originally fed to the transmitter.

### TRANSMITTER:
LED, digital DC coupled transmitters are one of the most popular varieties due to their ease of fabrication. We have used a standard TTL gate to drive a NPN transistor, which modulates the LED SFH450V or SFH 756V source. (Turns it on and off).

### RECEIVER:
SFH-551V is a digital optodetector. It delivers a digital output, which can be processed directly with little additional external circuitry. The integrated circuit inside the SFH551V optodetector comprises the photodiode device, a transimpedance amplifier, a comparator and a level shifter.

The photodiode converts the detected light into a photocurrent. With the aid of an integrated lens the light emanating from the plastic Fiber is almost entirely focused on the surface of the diode. At the next stage the trans-impedance amplifier converts the photocurrent into a voltage. In the comparator, the voltage is compared to a reference voltage. In over to ensure good synchronism between the reference and the trans- impedance output voltage, the former is derived from a second circuit of a similar kind, which incorporates a “blind” photodiode. The comparator derives a level shifter with an open collector output stages. Here a catch diode (similar to Schottky-TTL) prevents the saturation of the output transistor, thus limiting the output voltage to the supply voltage.

<img width="903" height="528" alt="image" src="https://github.com/user-attachments/assets/d5c7826b-a65b-4a01-9b54-21be385a39be" />

## PROCEDURE

~~~
	Refer to the block diagram & carry out the following connections and settings.
	Connect the power supply with proper polarity to the kit link-B and switch it on.
	Keep all Switch Faults in OFF position.
	Keep switch SW8 towards TX position.
	Keep switch SW9 towards TX1 position.
	Keep switch SW10 towards TTL position.
	Keep Jumper JP5 towards +5V position.
	Keep Jumpers JP6 shorted.
	Keep Jumper JP8 towards Pulse position.
	Feed TTL Square wave signal of 1KHz from the function generator to the IN post of Digital Buffer.
~~~
<img width="807" height="292" alt="image" src="https://github.com/user-attachments/assets/dc3aa21d-601d-488b-92f7-2e54979d3c5f" />

~~~
	Connect the output post OUT of Digital Buffer to the post TX IN of Transmitter.
	Slightly unscrew the cap of SFH756V (660nm). Do not remove the cap from the connector. Once the cap is loosened, insert the one meter fiber into the cap. Now tighten the cap by screwing it back.
	Connect the other end of the Fiber to detector SFH551V (Photo Transistor Detector) very carefully.
	Observe the detected signal at post TTL OUT on oscilloscope.
~~~
<img width="814" height="295" alt="image" src="https://github.com/user-attachments/assets/d5a720a5-d5ce-4904-a675-d1b773e2a43a" />

~~~
	To measure the digital bandwidth of the phototransistor vary the input signal frequency and observe the detected signal at various frequencies.
	Determine the frequency at which the detector stops recovering the signal. This determines the max. bit rate on the digital link.
	Keep switch SW9 towards TX2 position.
	Keep Jumper JP7 towards +5V position.
	Remove fiber cable from SFH756V (660nm) and slightly unscrew the cap of SFH450V (950nm). Do not remove the cap from the connector. Once the cap is loosened, insert the one meter fiber into the cap. Now tighten the cap by screwing it back.
	Observe the detected signal at post TTL OUT on oscilloscope.
~~~
<img width="838" height="303" alt="image" src="https://github.com/user-attachments/assets/fc32f976-d2eb-4e49-aaad-1af807c148a6" />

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
