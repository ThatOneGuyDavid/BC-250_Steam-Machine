# A BC-250 SteamMachine case

[![V4’s side-by-side cooling ducts with V3 shown at the same angle in the upper-right inset](docs/comparison-preview.png)](https://thatoneguydavid.github.io/BC-250_Steam-Machine/viewers/comparison.html)

[![V3 case assembly](docs/version-3.png)](https://thatoneguydavid.github.io/BC-250_Steam-Machine/viewers/version-3.html)

[![V4 case assembly](docs/version-4.png)](https://thatoneguydavid.github.io/BC-250_Steam-Machine/viewers/version-4.html)

## From V3 to V4 with an AI CAD draftsman

V3 is the thermal benchmark build, designed in SketchUp. V4 is in development in FreeCAD with AI-assisted CAD drafting. Its wider case places the power supply beside the BC-250, each with its own intake and roof exhaust.

[Open the live V3 and V4 comparison](https://thatoneguydavid.github.io/BC-250_Steam-Machine/viewers/comparison.html)

[V3 assembly](https://thatoneguydavid.github.io/BC-250_Steam-Machine/viewers/version-3.html) · [V4 assembly](https://thatoneguydavid.github.io/BC-250_Steam-Machine/viewers/version-4.html) · [Download the V4 assembly (GLB)](https://thatoneguydavid.github.io/BC-250_Steam-Machine/viewers/BC-250-wide-case.glb)

## V3 airflow

[![V3 cutaway showing the rear intake, lower fin channels, blower, return duct and upper heatsink.](docs/drawings/BC-250-airflow-cutaway.png)](docs/drawings/BC-250-airflow-cutaway.png)

Air enters below the rear I/O panel, passes through the lower heatsink fins into the blower, then turns back through the upper heatsink toward the rear. Arrow colors indicate relative warming along the path.

## V4 component changelog

### December 2, 2026 · Power duct print and assembly

The V4 power duct printed well, and everything fit perfectly during assembly. The S-400-12 power supply, WINSINN blower and DE-14 AC inlet are all installed in the printed duct.

![The open side shows how the power supply sits between the AC inlet and the blower.](docs/photos/psu-duct-open-side.jpg)

The open side shows how the power supply sits between the AC inlet and the blower.

![End view of the DE-14 AC inlet seated in the printed opening.](docs/photos/psu-duct-ac-inlet.jpg)

End view of the DE-14 AC inlet seated in the printed opening.

![The underside shows the mounting hardware and the circular intake beneath the blower.](docs/photos/psu-duct-underside.jpg)

The underside shows the mounting hardware and the circular intake beneath the blower.

![The outer wall runs the length of the supply and turns up at the exhaust end.](docs/photos/psu-duct-outer-wall.jpg)

The outer wall runs the length of the supply and turns up at the exhaust end.

### December 1, 2026 · First-print review

The updated viewers show the revisions from this review. Fit checks on the revised prints are pending.

- **Trough and main blower mount.** Splitting the assembly into three pieces kept support use low on the first print. The permanent joints now use M3 screws with plain shaft holes under the heads and thread-cutting pilots in the receiving parts.
- **Inlet mouth.** The upper lip was a press fit against the modified heatsink. I pulled it back 1 mm for a slip fit, removed the lower face screw on each side, and gave the slotted ears full-width recessed seats to clear the uneven supported surface. The PCB standoffs are now 1.5 mm tall for solder-pad clearance.
- **Return duct.** The longer outlet rises over the coin-cell holder. A measurement from the board set its outside floor 15 mm below the heatsink top, giving a 13.4 mm inside opening. The outside corners blend into the blower flange and heatsink hood, and the bend flows into the widening duct.
- **Return duct support bridge.** Three M3 screws now clamp the bridge directly to the duct rib. The rib follows the curved underside across its full width to close the gap at the leg mount.
- **Parts awaiting their first print.** TBD.

## Assembly guides

[Enclosure](docs/enclosure.md) · [Power supply duct](docs/power.md) · [BC-250 cooling](docs/cooling.md) · [Board and rear I/O](docs/board.md)
