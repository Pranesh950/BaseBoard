# BaseBoard

The BaseBoard is a Dev Board I made specifically for maximum versatility. Since this was my first PCB, I follow the fabricate guide : https://fabricate.hackclub.com/docs/guides-devboard

I noticed that this guide is optimized as a basic dev board, I followed it but then I ended up swapping the USB-C and the Voltage regulator with generic versions to make the project simpler. The point of this project was mostly for me to learn PCB design, but also by swapping out the parts the dev board becomes much easier to design, so this project serves as a good reference for other people to learn PCB design.

Specifically swapped out TYPE-C 16PIN 2MD(073) for KiCad's stock USB_C_Receptacle_USB2.0_16P footprint.

This is the schematic (LEDs, Switches, USB-C, GPIO, MCU, etc.) :

<img width="908" height="582" alt="Screenshot 2026-11-30 9 20 26 PM" src="https://github.com/user-attachments/assets/79f9e542-24d7-49a2-863c-c78ad3c76932" />

This is the PCB view, Unrouted, and then routed :

<img width="672" height="533" alt="Screenshot 2026-12-01 7 19 37 PM" src="https://github.com/user-attachments/assets/19d77580-45a8-4e6a-96ea-053fd3e5e159" />

<img width="684" height="536" alt="Screenshot 2026-12-01 8 54 09 PM" src="https://github.com/user-attachments/assets/8d424332-c0fc-4fc3-8cc7-ce4d42d1b66d" />

This is the 3d render :

<img width="1337" height="705" alt="Screenshot 2026-12-08 9 16 37 PM" src="https://github.com/user-attachments/assets/2580a714-0185-4867-8225-21a27ece8d0f" />

Complete BOM:

| Ref | Qty | Value | Footprint | Part (manufacturer + MPN) | LCSC | Unit price | Line total |
|---|---|---|---|---|---|---|---|
| U2 | 1 | STM32F103T8U6, 64 KB flash | VFQFPN-36 (6x6) | ST STM32F103T8U6 | [C19671](https://www.lcsc.com/product-detail/C19671.html) | $4.1563 | $4.1563 |
| U1 | 1 | 3.3 V LDO, 500 mA, 12 V max in | SOT-23-5 | Microchip MIC5219-3.3YM5-TR | [C29613](https://www.lcsc.com/product-detail/C29613.html) | $0.7537 | $0.7537 |
| J1 | 1 | USB-C 16P, USB 2.0, SMD, right angle | SMD | SHOU HAN TYPE-C 16PIN 2MD(073) | [C2765186](https://www.lcsc.com/product-detail/C2765186.html) | $0.0760 (20+) | $0.0760 |
| Y1 | 1 | 8 MHz, 12 pF load, +/-20 ppm | SMD3225-4P | HCI XC32M4-8.000-F12LJDT | [C2842191](https://www.lcsc.com/product-detail/C2842191.html) | $0.2111 (5+) | $0.2111 |
| C1, C2, C7, C8 | 4 | 1 uF 50 V X5R | 0603 | Samsung Electro-Mechanics CL10A105KB8NNNC | [C15849](https://www.lcsc.com/product-detail/C15849.html) | $0.0088 (50+) | $0.0352 |
| C3, C4, C5, C6, C11 | 5 | 100 nF 50 V X7R | 0603 | YAGEO CC0603KRX7R9BB104 | [C14663](https://www.lcsc.com/product-detail/C14663.html) | $0.0052 (100+) | $0.0260 |
| C9, C10 | 2 | 15 pF 50 V C0G | 0603 | Samsung Electro-Mechanics CL10C150JB8NNNC | [C1644](https://www.lcsc.com/product-detail/C1644.html) | $0.0112 (50+) | $0.0224 |
| R1, R2 | 2 | 5.1 kohm 1% | 0603 | UNI-ROYAL 0603WAF5101T5E | [C23186](https://www.lcsc.com/product-detail/C23186.html) | $0.0015 (100+) | $0.0030 |
| R3 | 1 | 10 kohm 1% | 0603 | UNI-ROYAL 0603WAF1002T5E | [C25804](https://www.lcsc.com/product-detail/C25804.html) | $0.0017 (100+) | $0.0017 |
| R4, R5, R6, R7 | 4 | 1 kohm 1% | 0603 | UNI-ROYAL 0603WAF1001T5E | [C21190](https://www.lcsc.com/product-detail/C21190.html) | $0.0015 (100+) | $0.0060 |
| R8 | 1 | 1.5 kohm 1% | 0603 | UNI-ROYAL 0603WAF1501T5E | [C22843](https://www.lcsc.com/product-detail/C22843.html) | $0.0016 (100+) | $0.0016 |
| D1, D2, D3, D4 | 4 | LED, red, water clear | 0603 | Hubei KENTO KT-0603R | [C2286](https://www.lcsc.com/product-detail/C2286.html) | $0.0078 (100+) | $0.0312 |
| SW1, SW2, SW3, SW4 | 4 | Tactile SPST 160 gf, 2 mm high | SMD 4x3 mm | XUNPU TS-1088-AR02016 | [C720477](https://www.lcsc.com/product-detail/C720477.html) | $0.0510 (10+) | $0.2040 |
| J2, J3, J4, J5 | 4 | Pin headers 2.54 mm: 1x6 x3, 1x4 x1 | THT | Not populated — no LCSC number | — | — | — |

| Total | — | — | — | — | — | — | $5.53 for 1 board, $27.64 for 5 boards |

