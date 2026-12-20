# Rock, Paper, Scissors Machine

A little machine that plays Rock, Paper, Scissors against you. Press reset, the LED flashes **3 times** as a countdown, and then a servo spins a pointer to **Rock, Paper or Scissors**. Built with an **Arduino UNO R4 Minima**, an **SG90 servo**, an LED and a resistor, all inside a 3D printed case.

> It's fairly bulky because I used parts I already had (breadboard + jumper wires). If I made it again I'd solder everything and use smaller parts to shrink the case.

---

## How it works
1. On reset, the Arduino reads a number saved in EEPROM, adds 37, and saves it back. It mixes that with electrical noise from pin A5 to seed the random number generator, so you don't get the same "random" answer every time you reset.
2. The LED blinks 3 times (countdown).
3. The Arduino picks 0, 1 or 2 and moves the servo:

| Choice | Servo angle |
|--------|-------------|
| Rock | 0° |
| Paper | 90° |
| Scissors | 180° |

4. The LED stays on to show the result is locked in. **Press reset to play again.**

---

## Bill of Materials

| # | Item | Qty | Link | Price (USD) |
|---|------|-----|------|-------------|
| 1 | Arduino UNO R4 Minima | 1 | [Amazon](https://www.amazon.com/dp/B0C78K4CD4) | ~$20 |
| 2 | SG90 micro servo | 1 | [Amazon](https://www.amazon.com/dp/B0BKPL2Y21) | ~$8 |
| 3 | Half-size breadboard | 1 | [Amazon](https://www.amazon.com/dp/B07DL13RZH) | ~$8 |
| 4 | Jumper wires | ~8 | [Amazon](https://www.amazon.com/dp/B07GD2BWPY) | ~$7 |
| 5 | 5 mm LED | 1 | any electronics kit | ~$0.50 |
| 6 | 220 Ω resistor (for the LED) | 1 | any electronics kit | ~$0.50 |
| 7 | PLA filament | small amount | [Bambu Lab](https://us.store.bambulab.com/products/pla-matte) | ~$20 / spool |
| | **Total (parts)** | | | **~$64** |
| — | 3D printer (tool – I used a Bambu Lab A1 mini) | 1 | [Bambu Lab](https://bambulab.com/en-us/a1-mini) | ~$200 |

*Prices are approximate. The BOM is also in [`BOM.CSV`](BOM.CSV).*

---

## Wiring

| From | To | Wire color (suggested) |
|------|----|------------------------|
| Servo **signal** (orange) | Arduino **D9** | 🟠 Orange |
| Servo **VCC** (red) | Arduino **5V** | 🔴 Red |
| Servo **GND** (brown) | Arduino **GND** | ⚫ Black |
| Arduino **D13** | 220 Ω resistor → LED **anode (+, long leg)** | 🟡 Yellow |
| LED **cathode (−, short leg)** | Arduino **GND** | ⚫ Black |

```mermaid
flowchart LR
    subgraph Arduino["Arduino UNO R4 Minima"]
        D9[D9]
        V5[5V]
        G1[GND]
        D13[D13]
        G2[GND]
    end
    subgraph Servo["SG90 Servo"]
        S[Signal - orange]
        SV[VCC - red]
        SG[GND - brown]
    end
    D9 -->|orange| S
    V5 -->|red| SV
    G1 -->|black| SG
    D13 -->|yellow| R[220 Ω resistor] --> LA[LED + long leg]
    LC[LED − short leg] -->|black| G2
```

Original Tinkercad diagram (it shows an UNO R3, but the R4 Minima has the same pin numbers):

<img width="944" height="637" alt="Wiring diagram" src="https://github.com/user-attachments/assets/7aee3874-ead6-4602-91ff-02ccdb2a062e" />

---

## Files
```
CAD/
├── RPS.f3z          → Fusion 360 source
├── RPS top.step / RPS bottom.step / RPS dial.step
├── Case Top.stl / Case Bottom.stl / Dial.stl   → ready to print
Code                 → Arduino sketch
```

---

## Assembly
<img width="462" height="618" alt="Exploded view" src="https://github.com/user-attachments/assets/f84e58f8-2020-4025-8185-8704dccd275f" />

1. **Print** `Case Top.stl`, `Case Bottom.stl` and `Dial.stl` in PLA.
2. **Mount the servo** in the top piece and press the **pointer/dial** onto the servo horn.
3. **Put the Arduino and breadboard** in the bottom piece.
4. **Wire everything** using the table above.
5. **Push the LED** through its hole in the case.
6. Close the case. (Some of my holes didn't fit perfectly, so I widened them with a soldering iron instead of reprinting.)

---

## Uploading the code
1. Plug the Arduino into your computer.
2. Open the **Arduino IDE** and select **Arduino UNO R4 Minima** as the board (install the "Arduino UNO R4 Boards" package from the Boards Manager if needed).
3. Create a new sketch and paste in the contents of [`Code`](Code).
4. Click **Upload**.
5. Press the reset button to play!

---

## Images
<img width="701" height="903" alt="Finished build" src="https://github.com/user-attachments/assets/0a2ea5a6-bff5-4fd3-b633-dc64c6106efe" />
