## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | Kaviya Jothi J  | **Reg. No.:** | 26000078 |
|---|---|---|---|
| **Date:** |04.12.2026 | **Batch / Section:** |26ODJ121 |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="1600" height="1312" alt="WhatsApp Image 2026-12-04 at 9 43 02 PM" src="https://github.com/user-attachments/assets/74909ccd-f23d-471d-aa6a-6c02869fc64e" />


### B. KCL circuit diagram

<img width="1600" height="1390" alt="WhatsApp Image 2026-12-04 at 9 46 58 PM" src="https://github.com/user-attachments/assets/6cddb7d0-3332-4605-ade8-ae893f85a0b0" />


## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1080" height="750" alt="BEEE EX-1 (PHOTO)" src="https://github.com/user-attachments/assets/2f14a611-de8c-47b2-8273-753d56967091" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1466" height="652" alt="Screenshot 2026-11-18 160141" src="https://github.com/user-attachments/assets/8af8828e-f948-434a-a8e7-f315c55623d8" />

**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION
A.KVL TABULATION 

<img width="1600" height="918" alt="WhatsApp Image 2026-12-04 at 10 05 24 PM" src="https://github.com/user-attachments/assets/b2758747-4cac-41fc-a7db-a4176a396411" />

B.KCL TABULATION

<img width="1600" height="1006" alt="WhatsApp Image 2026-12-04 at 10 08 31 PM" src="https://github.com/user-attachments/assets/eac5ab49-9f8d-4f00-8395-78fa0c1817e5" />



### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100 | 16.68 V| 27.8V |55.6V | 100.5|
| Practical | 100| 16.7V| 27.8V| 55.6V| 100.1|

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |100V |  | -1.48A |1.85A |0.56A |52.6A |
| Practical |100V |  | 1.58 A|1.05A |0.53 A|52.6A |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1200" height="1600" alt="WhatsApp Image 2026-12-04 at 9 43 15 PM" src="https://github.com/user-attachments/assets/c3838fb0-063c-44b1-b4de-e8b35e24c126" />

<img width="1600" height="756" alt="WhatsApp Image 2026-12-04 at 9 55 36 PM" src="https://github.com/user-attachments/assets/52a1579f-52cf-4c8e-8bd2-5e740d375223" />

**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1600" height="1306" alt="WhatsApp Image 2026-12-04 at 9 57 50 PM" src="https://github.com/user-attachments/assets/e0276fcf-2628-4736-a33d-e990c3e3f968" />

<img width="1600" height="1028" alt="WhatsApp Image 2026-12-04 at 10 00 48 PM" src="https://github.com/user-attachments/assets/b47da046-e5c6-4799-b773-ce0cd03b81c6" />



**Figure 6:** KCL calculation

## RESULT

<img width="1600" height="815" alt="WhatsApp Image 2026-12-04 at 10 05 24 PM" src="https://github.com/user-attachments/assets/2f090598-c6c6-4d64-bded-1b2a410b9877" />


Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
