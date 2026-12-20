# Rock, Paper, Scissors Machine

A small machine that plays rock, paper, scissors against you. When you press reset, the LED blinks three times as a countdown, then a servo swings a pointer to rock, paper or scissors. It runs on an Arduino UNO R4 Minima with an SG90 servo, an LED and a resistor, inside a 3D printed case.

I built it from parts I already had (breadboard and jumper wires), which is why it's on the bulky side. A second version would be soldered with smaller parts so the case could shrink.

## How it works

1. On reset, the Arduino reads a value stored in EEPROM, adds 37 and writes it back. It combines that value with noise from analog pin A5 to seed the random number generator, so each reset gives a different result.
2. The LED blinks three times.
3. The Arduino picks a result and moves the servo:

| Result | Servo angle |
|--------|-------------|
| Rock | 0° |
| Paper | 90° |
| Scissors | 180° |

4. The LED stays on to show the result is locked in. Press reset to play again.

## Bill of Materials

| Item | Qty | Source | Price (USD) |
|------|-----|--------|-------------|
| Arduino UNO R4 Minima | 1 | [Amazon](https://www.amazon.com/dp/B0C78K4CD4) | ~$20 |
| SG90 micro servo | 1 | [Amazon](https://www.amazon.com/dp/B0BKPL2Y21) | ~$8 |
| Half-size breadboard | 1 | [Amazon](https://www.amazon.com/dp/B07DL13RZH) | ~$8 |
| Jumper wires | ~8 | [Amazon](https://www.amazon.com/dp/B07GD2BWPY) | ~$7 |
| 5 mm LED and 220 Ω resistor (Plusivo LED kit with resistors) | 1 each | [RobotShop](https://robotshop.com/products/plusivo-diffused-led-assortment-kit-w-bonus-resistor-pack) | $9.99 |
| PLA filament | small amount | [Bambu Lab](https://us.store.bambulab.com/products/pla-matte) | ~$20 / spool |
| **Total** | | | **~$73** |

Tool used: Bambu Lab A1 mini ([link](https://bambulab.com/en-us/a1-mini)). The BOM is also in [`BOM.CSV`](BOM.CSV).

## Wiring

| From | To | Suggested wire color |
|------|----|----------------------|
| Servo signal (orange) | Arduino D9 | Orange |
| Servo VCC (red) | Arduino 5V | Red |
| Servo GND (brown) | Arduino GND | Black |
| Arduino D13 | 220 Ω resistor, then LED anode (long leg) | Yellow |
| LED cathode (short leg) | Arduino GND | Black |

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
        S[Signal]
        SV[VCC]
        SG[GND]
    end
    D9 -->|orange| S
    V5 -->|red| SV
    G1 -->|black| SG
    D13 -->|yellow| R[220 ohm resistor] --> LA[LED anode]
    LC[LED cathode] -->|black| G2
```

My original Tinkercad diagram is below. It shows an UNO R3, but the R4 Minima uses the same pin numbers.

<img width="944" height="637" alt="Wiring diagram" src="https://github.com/user-attachments/assets/7aee3874-ead6-4602-91ff-02ccdb2a062e" />

## Files

- `CAD/RPS.f3z` - Fusion 360 source
- `CAD/RPS top.step`, `CAD/RPS bottom.step`, `CAD/RPS dial.step` - STEP files
- `CAD/Case Top.stl`, `CAD/Case Bottom.stl`, `CAD/Dial.stl` - print-ready files
- `Code` - Arduino sketch

## Assembly

<img width="462" height="618" alt="Exploded view" src="https://github.com/user-attachments/assets/f84e58f8-2020-4025-8185-8704dccd275f" />

1. Print the case top, case bottom and dial in PLA.
2. Mount the servo in the top piece and press the dial onto the servo horn.
3. Place the Arduino and breadboard in the bottom piece.
4. Wire everything using the table above and push the LED through its hole.
5. Close the case. A couple of my holes were tight, so I opened them up with a soldering iron instead of reprinting.

## Uploading the code

1. Connect the Arduino over USB and open the Arduino IDE.
2. Select **Arduino UNO R4 Minima** as the board (install "Arduino UNO R4 Boards" from the Boards Manager if needed).
3. Paste the contents of [`Code`](Code) into a new sketch and upload it.
4. Press reset to play.

## Images

<img width="701" height="903" alt="Finished build" src="https://github.com/user-attachments/assets/0a2ea5a6-bff5-4fd3-b633-dc64c6106efe" />
