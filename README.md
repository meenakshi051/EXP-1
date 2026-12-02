## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |MEENAKSHI R | **Reg. No.:** |26018251|
|---|---|---|---|
| **Date:** |16.11.2026 | **Batch / Section:** |26ODJ121 |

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

<img width="1600" height="1560" alt="WhatsApp Image 2026-12-02 at 5 51 11 PM" src="https://github.com/user-attachments/assets/23c57893-e5b6-4dfa-a233-f1d070cdbb53" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1600" height="1582" alt="WhatsApp Image 2026-12-02 at 5 53 33 PM" src="https://github.com/user-attachments/assets/024eabbd-93f3-4837-9dbb-a306183feeb9" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="812" height="507" alt="Screenshot 2026-12-02 174619" src="https://github.com/user-attachments/assets/44f43104-8f5b-4a32-975c-5f21b6570908" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="813" height="422" alt="Screenshot 2026-12-02 174631" src="https://github.com/user-attachments/assets/fc226b4f-12ce-458d-971f-c1cd03b1ed58" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 |100 |1668V |27.8V |55.6V | 100.05|
| 2 |100 | 16.7V|27.8V | 55.6V|100.1 |


### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V)  | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 |52.63V |1.85A | 0.56| 52.63| | |
| 2 | 52.6V|1.05 | 0.53|52.6V | | |


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1600" height="1241" alt="WhatsApp Image 2026-12-02 at 5 56 06 PM" src="https://github.com/user-attachments/assets/9b5f196f-dc9c-4880-a98d-0a0386084a26" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1080" height="1495" alt="WhatsApp Image 2026-12-02 at 5 56 31 PM" src="https://github.com/user-attachments/assets/9b644231-c365-496d-b99f-95577b6f57d2" />


<img width="1471" height="1600" alt="WhatsApp Image 2026-12-02 at 5 56 45 PM" src="https://github.com/user-attachments/assets/7662f5f0-77f1-4082-bfa3-0af5f95f5d03" />



**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
