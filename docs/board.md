# BC-250 board and rear I/O

The community board model supplied the PCB, backplate, stock bracket, upper heatsinks, and board power connector. I measured the rear connectors with the panel removed so the exhaust scoop could sit closer to the hardware.

Board geometry credit: [awesome-bc250 community STEP](https://github.com/kalpakprod/awesome-bc250/blob/main/assets/stl/bc-250-body.step).

## FR4 circuit board

![FR4 circuit board in two views](drawings/Pcb.png)

The community STEP supplies the 310 × 144 × 1.6 mm PCB reference. The underside crossbar supports the I/O end, and the adjustable hold-down captures the clear lip at the blower end.

## Aluminum backplate

![Aluminum backplate in two views](drawings/Backplate.png)

The underside aluminum backplate provides the placement datum for the added lower heatsink. Their rear edges line up, keeping access to the I/O bracket holes.

## Aluminum upper heatsinks

![Aluminum upper heatsinks in two views](drawings/UpperSinks.png)

The two upper aluminum fin banks have staggered entrances. The loopback follows that step and delivers air to both banks. Their discharge faces the rear roof scoop.

## Aluminum I/O bracket

![Aluminum I/O bracket in two views](drawings/IoBracket.png)

The stock aluminum I/O bracket locates the board at the connector end. The revised model includes provisional openings around the measured rear connectors. The lower heatsink ends short of the bracket mounting holes.

## Nylon power connector

![Nylon power connector in two views](drawings/ConnectorBody.png)

The board-side nylon power connector comes from the community STEP. It locates the harness termination on the PCB. The PSU duct provides a separate wiring exit at the front.

## Nickel connector contacts

![Nickel connector contacts in two views](drawings/Contacts.png)

The nickel contacts are grouped inside the board power connector. The drawing shows their installed arrangement as represented in the community model.

## Rear-left dual USB-A

![Rear-left dual USB-A in two views](drawings/UsbLeft.png)

This dual USB-A stack sits flush with the board edge. Its measured housing is 13 mm wide, 15.5 mm tall and 17 mm deep. Its left edge is 31.75 mm from the straight left PCB edge.

## Rear-right dual USB-A

![Rear-right dual USB-A in two views](drawings/UsbRight.png)

The second USB stack uses the same hardware. Its left edge sits 70.3 mm from the PCB datum. The scoop has a separate relief here, and the model assumes its plug face is flush.

## DisplayPort

![DisplayPort in two views](drawings/DisplayPort.png)

The flush DisplayPort housing measures 16 mm wide, 6.3 mm tall and 13.5 mm deep. Its left edge sits 49 mm from the PCB datum.

## RJ45 Ethernet

![RJ45 Ethernet in two views](drawings/Ethernet.png)

The RJ45 housing is flush with the PCB edge. It measures 15.6 mm wide, 13.5 mm tall and 21.5 mm deep, with its left edge 90 mm from the board datum. These dimensions set the local scoop relief.

## LED/button stack

![LED/button stack in two views](drawings/ButtonStack.png)

The 8.4 × 22.5 × 9 mm stack sits flush with the board edge. Both Ø4.8 mm buttons project 4 mm past it. Their centers sit 6.4 and 18.4 mm above the PCB.
