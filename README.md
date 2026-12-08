## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |sheik udhuman  | **Reg. No.:** |  212225040407|
|---|---|---|---|
| **Date:** |13/10.2026 | **Batch / Section:** | 26OD2248|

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

<img width="1440" height="1080" alt="WhatsApp Image 2026-12-08 at 6 20 50 AM" src="https://github.com/user-attachments/assets/33a00d58-6611-49d8-929d-76d1633c153b" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1440" height="1080" alt="WhatsApp Image 2026-12-08 at 6 20 51 AM" src="https://github.com/user-attachments/assets/e613df51-1db7-4532-ab13-63afb40a8f18" />

**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation
<img width="1440" height="1080" alt="WhatsApp Image 2026-12-08 at 6 20 54 AM (1)" src="https://github.com/user-attachments/assets/74b4848e-8fc9-4c5c-8a34-278879663a05" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1440" height="1080" alt="WhatsApp Image 2026-12-08 at 6 20 54 AM (1)" src="https://github.com/user-attachments/assets/2e214d00-19c7-4223-b184-8b3366805a41" />

**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="1440" height="1080" alt="WhatsApp Image 2026-12-08 at 6 20 52 AM" src="https://github.com/user-attachments/assets/d631453c-d51e-41e6-b994-53ef653b699a" />

### B. KCL – Current measurements

<img width="1440" height="1080" alt="WhatsApp Image 2026-12-08 at 6 20 53 AM" src="https://github.com/user-attachments/assets/24dc60e6-03c8-4ddd-9785-3e0ac2924333" />

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1440" height="1080" alt="WhatsApp Image 2026-12-08 at 6 21 47 AM (1)" src="https://github.com/user-attachments/assets/40fd4aca-a0cb-4c87-8b5b-98734bfcaab2" />
<img width="1080" height="759" alt="WhatsApp Image 2026-12-08 at 6 21 47 AM" src="https://github.com/user-attachments/assets/179a59e6-1da9-4287-9ae8-ab6c7f58e828" />

**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1600" height="1200" alt="WhatsApp Image 2026-12-08 at 6 30 13 AM (1)" src="https://github.com/user-attachments/assets/4ed9b85d-6ba1-49cb-a4b5-392d9d933601" />
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-08 at 6 30 13 AM" src="https://github.com/user-attachments/assets/e3a60be1-bf8e-4699-8a8a-a4c702dfbd62" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
