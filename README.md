# 1.Design-implement-and-simulation-of-Inverting-noninverting-and-Differential-amplifier

**AIM:**
To design , implement and simulate  an inverting, non- inverting and differential amplifiers

**APPARATUS  and SOFTWARE REQUIRED:**
S.No	Name of the Apparatus	Range	Quantity
1.	Function Generator	3 MHz	1
2.	DSO	30 MHz	1
3.	Dual RPS	(0 – 30) V	1
4.	Op-Amp	µA741	1
5.	Bread Board		1
6.	Resistors	1K,10K	2
7.	Connecting wires and probes	As required	
8.  LT SPICE software

**THEORY:**
Op-amp in open-loop configuration has a very few application because of its enormous open-loop gain. Controlled gain can be can be achieved by taking a part of output signal to the input with the help of feedback. This is called as Closed- Loop Configuration. The three basic types of closed-loop amplifier configuration are:
1.	Inverting amplifier.
2.	Non-inverting amplifier.
3.	Differential amplifier.
The entire configuration can be operated with either AC or DC input.

**INVERTING AMPLIFIER:**
This is the most widely used op-amp. Here, the output voltage Vo is feedback to the inverting input terminal through the Rf – R1 network. The negative sign in gain indicates the phase shift of 180ο.
The circuit closed-loop voltage gain is Avcl= -RF / R1

**NON - INVERTING AMPLIFIER:**
If signal is applied to the non-inverting input terminal of op-amp without inverting the input signal such a circuit is called non-inverting amplifier. Here the output is feedback to the inverting input terminal. The phase shift of input signal does not occur in non-inverting terminal.
The circuit closed-loop voltage gain is ACL = 1 + ( RF / R1)

**DIFFERENTIAL AMPLIFIER**
A circuit that amplifies that amplifies the difference between two input signals is called as differential amplifier. It is useful in instrumentation amplifier. If the two input signals are the same, the output should be zero. Differential amplifier with a single op-amp has the exact gain of an inverting amplifier and it is given as
𝐴	= 	𝑉𝑜/(V2-V1) = −𝑅𝑓/R1

**DESIGN:**

**Inverting amplifier:**
    Gain is     A = -Rf/R1
        Take  A = 10
        Rf =10 R1
        Choose R1 = 1kΩ, Rf=10kΩ
        
**Non inverting amplifier:**
    Gain is    A = 1+ Rf/R1
      Take A = 2
      Rf = R1
      Choose Rf = 10kΩ, R1=10kΩ
      
**Differential amplifier**
  Gain is 𝐴=	𝑉𝑜/(𝑉1− V2)= − 𝑅𝑓/𝑅1
Take  A = 10
 Rf =10 R1
Choose R1 = 1kΩ, Rf=10kΩ

**PROCEDURE:**
**Inverting and Non-inverting amplifier:**
1.	Select R1 as a constant value and choose a value of Rf.
2.	Connect the circuit as per as the circuit diagram.
3.	Apply the constant amplitude input voltage to the circuit.
4.	Measure the output voltage amplitude for different value of V1 from DSO.
5.	Calculate the practical Voltage for different value of V1& compare it with theoretical output.
6.	Practical gain & theoretical voltage should be approximately equal.
7.	Plot the graph of the input wave versus output wave for any one practical case.
   
** Differential amplifier:**
1.	Select the value of R1, R2, R3 & Rf such that R1=R2 and R3=Rf.
2.	Connect the circuit as per as the circuit diagram.
3.	Provide constant input voltage Vin1 to Non-inverting terminal of op-amp through R1 & constant input voltage Vin2 to inverting terminal of op-amp through R2.
4.	Measure the output voltage using DSO.
5.	Calculate the theoretical Vo and compare it with practical Vo.
6.	Practical output & theoretical calculation should be approximately equal.
7.	Plot the graph of the input wave versus output wave for any one practical case.
 
**PIN DIAGRAM:**

**INVERTING AMPLIFIER:**
  **CIRCUIT DIAGRAM**

<img width="759" height="1600" alt="image" src="https://github.com/user-attachments/assets/8643792c-c7d3-4a6e-ab5d-5731aa8fafdd" />

  **MODEL GRAPH:**

<img width="1185" height="1600" alt="image" src="https://github.com/user-attachments/assets/3f014c7d-b4bb-4ffe-8687-868536a05d75" />

  **TABULATION:**
 <img width="450" height="1600" alt="image" src="https://github.com/user-attachments/assets/a442cb8a-9e39-4862-8fcb-5aa80bfd8967" />


**MODEL CALCULATION:**
<img width="812" height="1600" alt="image" src="https://github.com/user-attachments/assets/de0cf12f-7a5b-40f4-ad41-72ab58c712ec" />

**NON INVERTING AMPLIFIER:**
  **CIRCUIT DIAGRAM** &   **TABULATION:**
<img width="1013" height="1600" alt="image" src="https://github.com/user-attachments/assets/f11ef5c3-5092-4490-83f2-32521ab8e15c" />


  **MODEL GRAPH:**

<img width="1142" height="1600" alt="image" src="https://github.com/user-attachments/assets/e9a73396-3941-40dc-8857-cc124c0310c8" />

  **DIFFERENTIAL AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1600" height="1101" alt="image" src="https://github.com/user-attachments/assets/36689f0d-490a-47e0-a644-3eb0fe458720" />


  **MODEL GRAPH:**

<img width="1209" height="1600" alt="image" src="https://github.com/user-attachments/assets/d0dc31f7-a73d-475f-a1d2-0ea5939570a8" />

  **TABULATION:**
<img width="1600" height="776" alt="image" src="https://github.com/user-attachments/assets/fc74e749-6bec-4e85-9ea0-90488f843d87" />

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
  <img width="962" height="1600" alt="image" src="https://github.com/user-attachments/assets/b45b5bc3-c4e4-4c84-9e58-bc5d4006572a" />
<img width="935" height="1600" alt="image" src="https://github.com/user-attachments/assets/76404289-f1e2-4d37-91b4-40436532bd2b" />
<img width="919" height="1600" alt="image" src="https://github.com/user-attachments/assets/21b1eda9-278e-436e-87e5-414d12134486" />


**RESULT:**
Thus the Inverting, Non-Inverting and Differential Amplifiers are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.
 






