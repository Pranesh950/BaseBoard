# BaseBoard

The BaseBoard is a Dev Board I made specifically for maximum versatility. 
Since this was my first PCB, I followed the [Fablicate guide](https://fablicate.hackclub.com/docs/guides-devboard).

I noticed that this guide is optimized as a basic dev board. 
I followed it, but then I ended up swapping the USB-C and the voltage regulator with generic versions to make the project simpler. 
The point of this project was mostly for me to learn PCB design, 
but also, by swapping out the parts, the dev board becomes much easier to design,
so this project serves as a good reference for other people to learn PCB design.

Specifically swapped out TYPE-C 16PIN 2MD(073) for Kicad's stock USB_C_Receptacle_USB2.0_16P

## Bill of materials

[Download the BOM as a CSV](BaseBoard%20BOM.csv). Part links point to LCSC. Prices are in USD and match the LCSC cart for 1 board. LCSC sells some parts only in fixed packs, so the order quantity is larger than the board quantity.

| Ref | Qty (board) | Qty (order) | Value | Footprint | Part | Supplier link |
| --- | ---: | ---: | --- | --- | --- | --- |
| U2 | 1 | 1 | STM32F103T8U6, 64 KB flash | VFQFPN-36 (6x6) | ST STM32F103T8U6 | [LCSC C19671](https://www.lcsc.com/product-detail/C19671.html) |
| U1 | 1 | 1 | 3.3 V LDO, 500 mA, 12 V max in | SOT-23-5 | Microchip MIC5219-3.3YM5-TR | [LCSC C29613](https://www.lcsc.com/product-detail/C29613.html) |
| J1 | 1 | 20 | USB-C 16P, USB 2.0, SMD, right angle | SMD | SHOU HAN TYPE-C 16PIN 2MD(073) | [LCSC C2765186](https://www.lcsc.com/product-detail/C2765186.html) |
| Y1 | 1 | 5 | 8 MHz, 12 pF load, +/-20 ppm | SMD3225-4P | HCI XC32M4-8.000-F12LJDT | [LCSC C2842191](https://www.lcsc.com/product-detail/C2842191.html) |
| C1, C2, C7, C8 | 4 | 50 | 1 uF 50 V X5R | 0603 | Samsung Electro-Mechanics CL10A105KB8NNNC | [LCSC C15849](https://www.lcsc.com/product-detail/C15849.html) |
| C3, C4, C5, C6, C11 | 5 | 100 | 100 nF 50 V X7R | 0603 | YAGEO CC0603KRX7R9BB104 | [LCSC C14663](https://www.lcsc.com/product-detail/C14663.html) |
| C9, C10 | 2 | 50 | 15 pF 50 V C0G | 0603 | Samsung Electro-Mechanics CL10C150JB8NNNC | [LCSC C1644](https://www.lcsc.com/product-detail/C1644.html) |
| R1, R2 | 2 | 100 | 5.1 kohm 1% | 0603 | UNI-ROYAL 0603WAF5101T5E | [LCSC C23186](https://www.lcsc.com/product-detail/C23186.html) |
| R3 | 1 | 100 | 10 kohm 1% | 0603 | UNI-ROYAL 0603WAF1002T5E | [LCSC C25804](https://www.lcsc.com/product-detail/C25804.html) |
| R4, R5, R6, R7 | 4 | 100 | 1 kohm 1% | 0603 | UNI-ROYAL 0603WAF1001T5E | [LCSC C21190](https://www.lcsc.com/product-detail/C21190.html) |
| R8 | 1 | 100 | 1.5 kohm 1% | 0603 | UNI-ROYAL 0603WAF1501T5E | [LCSC C22843](https://www.lcsc.com/product-detail/C22843.html) |
| D1, D2, D3, D4 | 4 | 100 | LED, red, water clear | 0603 | Hubei KENTO KT-0603R | [LCSC C2286](https://www.lcsc.com/product-detail/C2286.html) |
| SW1, SW2, SW3, SW4 | 4 | 10 | Tactile SPST 160 gf, 2 mm high | SMD 4x3 mm | XUNPU TS-1088-AR02016 | [LCSC C720477](https://www.lcsc.com/product-detail/C720477.html) |
| J2, J3, J4, J5 | 4 | - | Pin headers 2.54 mm: 1x6 x3, 1x4 x1 | THT | Not populated - no LCSC number | [Search 2.54 mm pin headers](https://www.lcsc.com/search?q=2.54mm%20pin%20header) |
| PCB | 1 | 5 (min) | 2 layer, 40x50 mm, 1.6 mm, green, OSP | PCB | JLCPCB PCB prototype (BaseBoard_gerbers_Y2) | [JLCPCB](https://jlcpcb.com/quote) |

**Cost to build 1 board (USD):**

| Item | Cost |
| --- | ---: |
| LCSC parts (13 lines, minimum packs) | $10.76 |
| LCSC shipping (Global Direct Standard Line, 10-18 days) | $10.01 |
| LCSC handling fee | $3.00 |
| **LCSC order total** | **$23.77** |
| JLCPCB PCB (minimum order 5 pcs) | $4.00 |
| JLCPCB shipping | $13.48 |
| **Total** | **$41.25** |

This is the schematic (GPIO, MCU, USB-C, Switches, LEDs, etc.) :

<img width="908" height="582" alt="Screenshot 2026-11-30 9 20 26 PM" src="https://github.com/user-attachments/assets/4415ca80-7ee0-4725-a2e5-54eb21e3875d" />

This is the PCB, unrouted and then routed : 

<img width="1151" height="628" alt="Screenshot 2026-11-30 10 49 06 PM" src="https://github.com/user-attachments/assets/a17d9d95-acc4-41e7-a9ab-d9c17c2e76c8" />

<img width="684" height="536" alt="Screenshot 2026-12-01 8 54 09 PM" src="https://github.com/user-attachments/assets/1274d8e4-e22a-4b66-bbda-0d209fa4f807" />


This is the 3d PCB render :

<img width="1337" height="705" alt="Screenshot 2026-12-08 9 16 37 PM" src="https://github.com/user-attachments/assets/94358204-7ec6-4f4c-92f3-726bc7255617" />

<img width="420" height="204" alt="JLCPCB cart" src="Images/jlcpcb-cart.png" />
