## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| Name: LILITH ADITHYA P| | Reg. No.: 26017006| |
|---|---|---|---|
| Date: 16/09/2026| | Batch / Section: B.E CSE| |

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
<img width="867" height="452" alt="Screenshot 2026-12-06 225845" src="https://github.com/user-attachments/assets/57369b96-5038-443e-a71d-d87a3070c9f4" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram
<img width="830" height="396" alt="Screenshot 2026-12-06 225900" src="https://github.com/user-attachments/assets/b176d776-43fc-4fda-acf8-cbcdf65ab62c" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation
<img width="867" height="515" alt="Screenshot 2026-12-06 225936" src="https://github.com/user-attachments/assets/c3504f2d-a4b7-429d-a3e1-079db9ad0094" />



**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation
<img width="883" height="451" alt="Screenshot 2026-12-06 230016" src="https://github.com/user-attachments/assets/e9a543e0-e4f8-4a08-ae39-a3ef7305cd8d" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements
<img width="875" height="440" alt="Screenshot 2026-12-06 230031" src="https://github.com/user-attachments/assets/d8851a7f-f4e9-46e4-8d00-7158acf77bbc" />


### B. KCL – Current measurements
<img width="877" height="451" alt="Screenshot 2026-12-06 230043" src="https://github.com/user-attachments/assets/3f42c63a-5e8e-425c-8458-13481fc6ae8c" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="546" height="810" alt="Screenshot 2026-12-06 230115" src="https://github.com/user-attachments/assets/eb6a21cd-207a-4230-8163-c651f9ecb095" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.



## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
