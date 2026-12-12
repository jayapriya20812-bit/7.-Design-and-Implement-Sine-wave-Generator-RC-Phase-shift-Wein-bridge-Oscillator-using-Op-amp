# 7.-Design-and-Implement-Sine-wave-Generator-RC-Phase-shift-Wein-bridge-Oscillator-using-Op-amp
**Aim:**
To design and implement Sine-wave-Generator-RC-Phase-shift-Wein-bridge-Oscillato-using-Op-amp

**APPARATUS REQUIRED:**
S.No	Name of the Apparatus	Range	Quantity
1.	Function Generator	3 MHz	1
2.	DSO	30 MHz	1
3.	Dual RPS	(0 – 30) V	1
4.	Op-amp	µA741	1
5.	Bread Board		1
6.	Resistors	1K,3.3K,1.5K,33K,15K,1MΩ	2
7.	Capacitor	0.1 µF	3
8.	Connecting wires and probes	As required	


**THEORY:**

**RC PHASE SHIFT OSCILLATOR**

RC phase shift oscillator produces 360° of phase shift in two parts. Firstly,each and every RC pair in the feedback network produces 60° phase shift and totally there were three pairs, thus producing 180° Phase shift and secondly, the feedback input is given to the inverting terminal of op-amp to produce another 180° phase shift and a total phase shift of 360°.
The frequency of oscillation is given by fo = 1 /  6 (2RC ).If an inverting amplifier is used, the gain must be atleast equal to 29 to ensure the oscillations with constant .

**WIEN BRIDGE**

A bridge circuit with two components connected in series and parallel combination is used to archived the required of phase shift of 0o. When the bridge is balanced the phase shift of 0o is achieved and the feedback signal is connected to the positive terminal; of Op-amp. So the Op-amp is acting as a non-inverting amplifier and the feedback network do not provide any phase shift.
The frequency of oscillation is given by fo = 1/2πRC
 

**DESIGN:**

**RC PHASE SHIFT OSCILLATOR**

fo = 1 /  6 (2RC) Rf  29 R1
C = 0.01F, fo = 200 Hz.
R = 1 /  6 (2  f C ) = 3.3 k
Therefore, Choose R = 3.3k
To prevent loading,
R1  > 10 R
R1 =10 R = 33 k.
Rf = 29R1=1MΩ


**WIEN BRIDGE OSCILLATOR**

Select frequency f0 = 1KHz
fo = 1/2πRC
A = 1+(Rf / R1) = 3.
To find R & Rf.
Therefore Rf = 2R1 & assume C = 0.1μf & find R from
R=1/2πfC
=1/2*3.14*1*103*0.1*10-6
= 1.59KΩ.
Assume R1 = 10R & find Rf from Rf = 2R1
Therefore R1 = 1.5K *10=15KΩ
Rf = 15K *2=30KΩ


**PROCEDURE:**

1.	Connect the circuit as shown in fig. With the design values.
2.	Observe the output waveforms using a DSO.For obtaining sine wave adjust Rf.
3.	Measure the output wave frequency and amplitude.


  **CIRCUIT DIAGRAM**
<img width="1600" height="1385" alt="WhatsApp Image 2026-12-12 at 4 12 55 PM" src="https://github.com/user-attachments/assets/33c49c20-99b2-4b77-bcdb-8ae9c6d49af2" />
<img width="1600" height="1049" alt="WhatsApp Image 2026-12-12 at 4 12 56 PM" src="https://github.com/user-attachments/assets/eb09d2db-5e43-47be-b040-624b30d0dec7" />


  **MODEL GRAPH:**
<img width="1600" height="900" alt="WhatsApp Image 2026-12-12 at 4 12 55 PM (1)" src="https://github.com/user-attachments/assets/378d1261-b899-43d1-97a8-3d6c86338794" />
<img width="1366" height="699" alt="WhatsApp Image 2026-12-12 at 4 12 56 PM (1)" src="https://github.com/user-attachments/assets/5423d3f3-5445-4573-a5dd-41f664aa76d1" />


  **TABULATION:**
 <img width="1600" height="699" alt="WhatsApp Image 2026-12-12 at 4 12 57 PM" src="https://github.com/user-attachments/assets/5aebee97-231d-4504-a614-a0b15d3e5060" />
<img width="1586" height="690" alt="WhatsApp Image 2026-12-12 at 4 12 57 PM (1)" src="https://github.com/user-attachments/assets/80f595f8-2b36-4a9d-abe2-45220e1b755c" />


  **Graph:**
<img width="1362" height="964" alt="WhatsApp Image 2026-12-12 at 4 12 55 PM (2)" src="https://github.com/user-attachments/assets/af2a76a5-2d07-4747-9944-265857ca0684" />
<img width="1347" height="1044" alt="WhatsApp Image 2026-12-12 at 4 12 56 PM (2)" src="https://github.com/user-attachments/assets/1fccd409-d4f3-4f4e-9212-5a3a9e79c21e" />




**RESULT:**
Thus a RC Phase Shift and Wien Bridge oscillators designed and tested using op-amp IC 741.
 

