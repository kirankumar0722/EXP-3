## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name:** KIRAN KUMAR V | | **Reg. No.:** 26018171 | |
|---|---|---|---|
| **Date:** 3-12-2026| | **Batch / Section:** 26ODJ121 | |

---

## AIM

To control the status of the given lamp by using two-way switches.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range / Type | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Incandescent lamp | 60 W | 1 No. |
| 2 | Lamp holder | Pendant type | 1 No. |
| 3 | SPDT switch | 230 V, 5 A | 2 Nos. |
| 4 | Wires | 1/18" | As required |
| 5 | PVC pipe | 1/4" | As required |
| 6 | Wooden board | — | 1 No. |
| 7 | Round block | — | 1 No. |
| 8 | Simulation software | Proteus Design Suite | 1 |

## THEORY

- A two-way switch is installed near the first step of the stairs. The other two-way switch is installed at the upper part where the stairs end.
- The light point is provided between the first and last stair at an adequate location and height. If the light is switched on by the lower switch, it can be switched off by the switch at the top, or vice versa.
- The circuit can also be used in places like a bedroom, where the person need not walk back to the place from where the light was switched on in order to switch it off.
- Two numbers of two-way switches are used for this purpose. The supply is given to the switch at the short-circuited (common) terminal.
- The connection to the light point is taken from the similar short-circuited (common) terminal of the second switch. The other two independent terminals of each switch are connected through cables.

## PROCEDURE

1. Place the accessories on the wiring board as per the circuit diagram.
2. Place the PVC pipe and insert two wires into the PVC pipe.
3. Take one wire; connect one end to the phase side and the other end to the middle (common) point of SPDT switch 1.
4. The upper point of SPDT switch 1 is connected to the lower point of SPDT switch 2.
5. The lower point of SPDT switch 1 is connected to the upper point of SPDT switch 2.
6. Another wire is taken through the PVC pipe, and the middle (common) point of SPDT switch 2 is connected to one end of the lamp holder.
7. The other end of the lamp holder is connected to the neutral line.
8. Screw the accessories on the board and switch on the supply.
9. Test the circuit for all possible combinations of switch positions.

## A. DIRECT CONNECTION

### Circuit diagram

<img width="1600" height="695" alt="WhatsApp Image 2026-12-03 at 6 03 42 PM" src="https://github.com/user-attachments/assets/36804f97-cd74-47c8-9957-90f476eb2b76" />


**Figure 1:** Staircase wiring – direct connection

### Tabulation 1: Truth table – direct connection

<img width="1600" height="807" alt="WhatsApp Image 2026-12-03 at 6 19 46 PM" src="https://github.com/user-attachments/assets/ffa0b0f7-a6ec-4b03-9b69-fad19f57e057" />


## B. CROSS CONNECTION

### Circuit diagram

<img width="1600" height="605" alt="WhatsApp Image 2026-12-03 at 6 03 42 PM (1)" src="https://github.com/user-attachments/assets/07a560e4-10a1-43df-a8e6-598c9ca335fd" />


**Figure 2:** Staircase wiring – cross connection

### Tabulation 2: Truth table – cross connection

<img width="1599" height="936" alt="WhatsApp Image 2026-12-03 at 6 19 46 PM (1)" src="https://github.com/user-attachments/assets/6b8bd593-f8bf-432b-85ae-0f26eb55c30a" />

<img width="1600" height="837" alt="WhatsApp Image 2026-12-03 at 6 19 46 PM (2)" src="https://github.com/user-attachments/assets/a4226908-02ae-4607-b4f6-99504713628e" />

## SIMULATION USING PROTEUS

Build both the direct and cross connection circuits in Proteus using an AC source, two SPDT switches and a lamp. Run the simulation for each switch combination and paste screenshots showing the lamp ON and OFF states.

### A. Direct connection – simulation

<img width="852" height="296" alt="WhatsApp Image 2026-12-03 at 6 56 47 PM" src="https://github.com/user-attachments/assets/8395a490-47d9-4398-bf81-7b8d1dab2195" />


**Figure 3:** Proteus simulation – direct connection

### B. Cross connection – simulation

<img width="828" height="324" alt="WhatsApp Image 2026-12-03 at 6 56 48 PM" src="https://github.com/user-attachments/assets/6bd8d5a2-7e4c-432b-9a71-ca14746eaf72" />


**Figure 4:** Proteus simulation – cross connection

## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
