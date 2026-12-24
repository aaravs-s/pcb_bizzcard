# NFC PCB Business Card

A business card made into a working circuit board. It features an NFC tag which allows for phones to tap the card and for a link to a website to open. When you tap it an led turns on. Its built into a credit card size so it can fit inside of a wallet.

| Front | Back |
|---|---|
| <img width="2384" height="1544" alt="image" src="https://github.com/user-attachments/assets/908f82a9-0176-44c4-92a1-63f25ec093f3" />
 | <img width="2384" height="1544" alt="image" src="https://github.com/user-attachments/assets/769dbb93-ba8d-4be5-87da-c18e0ee15df4" />
 |


## Schematic and layout

A phone's NFC reader gives off a 13.56 MHz magnetic field. The coil picks it up and powers the NFC chip, which sends back the stored link. The chip passes some of that power to the LED.
<img width="983" height="424" alt="image" src="https://github.com/user-attachments/assets/92af2535-8570-4664-a4ea-0b695946fa44" />
<img width="823" height="546" alt="image" src="https://github.com/user-attachments/assets/e0c46420-f929-4505-b97c-b1106f6358d7" />



## Parts

| Ref | Part | Price each | Buy |
|---|---|---|---|
| U1 | NXP NT3H2111 NFC chip | $0.5487 | [LCSC C710403](https://www.lcsc.com/product-detail/C710403.html) |
| C1 | 15 pF capacitor, 0402 | $0.0018 | [LCSC C1548](https://www.lcsc.com/product-detail/C1548.html) |
| C2 | 220 nF capacitor, 0402 | $0.0081 | [LCSC C16772](https://www.lcsc.com/product-detail/C16772.html) |
| R1 | 47 ohm resistor, 0402 | $0.0012 | [LCSC C25118](https://www.lcsc.com/product-detail/C25118.html) |
| D1 | Red LED, 0603 | $0.0077 | [LCSC C2286](https://www.lcsc.com/product-detail/C2286.html) |

The majority of the cost is fabricating pcb and getting it assembled PCBA.

