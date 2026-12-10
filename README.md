# 5.Design-implement-and-simulate-Active-low-pass-High-pass-and-Band-pass-filter

**AIM:**
To design and obtain the frequency response of i)	First order Low Pass Filter (LPF) ii)	First order High Pass Filter (HPF) iii)	Band pass filter and also simulate it using LT-Spice.

**APPARATUS  and SOFTWARE REQUIRED:**
S.No	Name of the Apparatus	Range
1.	Function Generator	3 MHz
2.	DSO	30 MHz
3.	Dual RPS	(0 – 30) V
4.	Op-Amp	µA741
5.	Bread Board	
6.	Resistors	1.6K,10K,5.86K,38.8K,7.9K
7.	Connecting wires and probes	As required
8.  LT SPICE software

**THEORY:**

**LOW PASS FILTER**

A LPF allows frequencies from 0 to higher cut of frequency, fH. At fH the gain is 0.707 Amax, and after fH gain decreases at a constant rate with an increase in frequency. The gain decreases 20dB each time the frequency is increased by 10. Hence the rate at which the gain rolls off after fH is 20dB/decade or 6 dB/ octave, where octave signifies a two fold increase in frequency. The frequency f=fH is called the cut off frequency because the gain of the filter at this frequency is down by 3 dB from 0 Hz. Other equivalent terms for cut-off frequency are -3dB frequency, break frequency, or corner frequency.
 
**HIGH PASS FILTER**

The frequency at which the magnitude of the gain is 0.707 times the maximum value of gain is called low cut off frequency. Obviously, all frequencies higher than fL are pass band frequencies with the highest frequency determined by the closed –loop band width all of the op-amp.

**BAND PASS FILTER**

A band pass filter has a pass band between two cutoff frequencies fH and fL such that fH > fL. Any input frequency outside this pass band is attenuated. There are two types of band-pass filters. Wide band pass and Narrow band pass filters. We can define a filter as wide band pass if its quality factor Q <10. If Q>10, then we call the filter a narrow band pass filter. A wide band pass filter can be formed by simply cascading high-pass and low-pass sections. The order of band pass filter depends on the order of high pass and low pass sections.

**DESIGN:LPF & HPF**

Given: fH = 1 KHz = 1/ (2πRC)
Let C = 0.1 µF, R = 1.6 KΩ
For n = 2, α (damping factor) = 1.414, Passband gain = Ao = 3 - α =3 – 1.414 = 1.586.
Transfer function of second order butterworth LPF as:
H(s) = 1.586/S2 + 1.414 s + 1
Now	Ao = 1 + (Rf / R1) = 1.586 = 1 + 0.586
Let Ri = 10 KΩ, then Rf = 5.86 KΩ

**DESIGN: BAND PASS FILTER**

Design a BPF to pass a band of 400Hz to 2KHz with a pass band gain of 4.
1.	Select the highest cut-off frequency of LPF as fH = 10 KHz and the lowest cut-off frequency of HPF as fL = 1 KHz.
2.	Design the HPF first by taking fL = 1KHz. Assume the value of C < 1μf.
3.	 Let C = 0.1μf.
4.	Calculate R from the expression. Given: fH = 2KHz = 1/ (2πR1C1)
5.	Let C1 = 0.1 µF, R1 = 7.9 KΩ
Given: fL = 400Hz = 1/ (2πR2C2)
Let C2 = 0.1 µF, R2 = 39.8 KΩ
Pass band Gain=4
Now		Ao = 1 + (Rf / R1) 2-1=(Rf / Ri)
Ri = Rf
Let Ri = Rf = 10 KΩ


**PROCEDURE - (LPF & HPF):**

1.	Connect the circuit as shown in the circuit diagram.
2.	Select the corresponding cut-off frequency (higher or lower) and determine the value of C&R. select the value of R1 & Rf depending on desired passband gain Af..
3.	Apply a constant voltage input sinusoidal signal to the non-inverting terminal of op-amp.
4.	Tabulate the output voltage Vo with respect to different values of input frequency.
5.	Calculate passband gain and plot the graph of frequency versus voltage gain & check the graph to get approximately the same characteristic as shown in the model graph.
 
**BAND PASS FILTER**

1.	Select the lower and higher cut-off frequency and calculate the value of R & C for the given frequencies.
2.	Design for LPF & HPF separately and then combine the circuit by first placing the HPF followed by a LPF (i.e) HPF in series with LPF.
3.	Connect the circuit as shown in the circuit diagram.
4.	Apply a constant voltage input sinusoidal signal to the non-inverting terminal of op-amp.
5.	Tabulate the output voltage Vo with respect to different values of input frequency.
6.	Calculate passband gain and plot the graph of frequency versus voltage gain & check the graph to get approximately the same characteristic as shown in the model graph.
 

**LPF:**
  **CIRCUIT DIAGRAM**

<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/2e59d7d8-3060-48b1-95be-6b43330c04e2" />

  **MODEL GRAPH:**
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/8eb11ff7-abdc-42a5-8c77-7d91f396c932" />


  **TABULATION:**
 <img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/91c95cba-afa1-4462-8400-579e9db5f1ee" />

  **GRAPH:**
<img width="739" height="1600" alt="image" src="https://github.com/user-attachments/assets/6bc5b12a-e103-49b1-8e83-d293dfeb3f14" />




**HPF:**
  **CIRCUIT DIAGRAM**
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/3396cbe9-f18b-4b00-89ea-7eddbcc67bac" />


  **MODEL GRAPH:**
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/d4fe7b10-331f-4f4d-acd1-9f6ce553644d" />


  **TABULATION:**
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/618bffc7-43e3-4dd9-9775-416c0a0e2f3d" />

 **GRAPH:**
 <img width="739" height="1600" alt="image" src="https://github.com/user-attachments/assets/ede9e969-93d8-499b-af84-06c4ae02fe2d" />


  **BPF:**
    **CIRCUIT DIAGRAM**

<img width="1600" height="833" alt="image" src="https://github.com/user-attachments/assets/3c51058c-312c-4ac4-902e-7adc7a8c6e26" />


  **MODEL GRAPH:**

<img width="1600" height="906" alt="image" src="https://github.com/user-attachments/assets/3c6b197d-f105-44b4-a9a3-c6b4ba27e21c" />
GRAPH
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/cb7d60a8-2e48-4e2e-b427-f1d38a7a144b" />

  **TABULATION:**
<img width="1600" height="1070" alt="image" src="https://github.com/user-attachments/assets/a5070f03-bb70-4960-a9ea-1f39f77be4ff" />

**LT-SPICE Tool:PROCEDURE:**
•	Double click on LT-Spice icon.
**LT-SPICE Tool:PROCEDURE:**
•	Double click on LT-Spice icon.
•	New schematic window open.
•	Pick and paste the required component from the library and draw the circuit diagram .
•	Complete the connection.
•	Save the file by giving file name.
•	Click on the run option ->click advanced open ->select Ac analysis->enter the amplitude time delay stop time value.
•	Click on the run option ->simulation window opens->place the probe ->output graph is obtained.
 
  **LT SPICE**
  **CIRCUIT and Waveform**
    
  **LOW PASS FILTER:**
  <img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/2030c136-1fb6-4130-bf16-02e2161f913d" />
**HIGH PASS FILTER**

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/9e9a9120-5ca3-4375-9a48-46a8c128a045" />

**BAND PASS FILTER**
<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/d5ef21ad-c200-452d-bb85-93a69d2e6939" />



**RESULT:**
Thus the Active Low pass, High pass and Band Pass Filters are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.
 
