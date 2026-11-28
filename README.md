# A BC-250 SteamMachine case

## From V3 to V4 with an AI CAD draftsman

I built V3 and used it for thermal testing. For V4, I widened the case so the power supply and BC-250 can sit side by side with separate air paths. I used AI as my CAD draftsman in FreeCAD. When the printed blower mount hit the fan shroud, I measured the protrusions and marked up the problem areas. Those measurements went into the blower model and guided the revised mounting bosses.

**V4 is still in development.** The revised blower mount is awaiting a physical fit check, and V4 thermal testing is still ahead.

[![V4’s cooling ducts and two exhaust ports in the main view, with V3 at the same angle in the upper-right inset.](docs/comparison-preview.png)](https://thatoneguydavid.github.io/BC-250_Steam-Machine/viewers/comparison.html)

Follow the blue PSU duct to its own exhaust in V4. Swap views to see how the layout changed from V3.

[Open the live V3 and V4 comparison](https://thatoneguydavid.github.io/BC-250_Steam-Machine/viewers/comparison.html)

Rotate the main view to turn both assemblies together. Choose Cooling and toggle the heatsink trough assembly to see how the one-piece V3 mount became several parts in V4.

## Version 3 · Thermal benchmark build

Version 3 is the case I designed in SketchUp, built, and used for the thermal benchmark tests. The large angled mouth below the rear I/O panel draws air through the downward-facing heatsink fins. The fins form the passage, and the printed trough closes its open side.

![Original Version 3 case](docs/version-3.png)

[Original assembly viewer](https://thatoneguydavid.github.io/BC-250_Steam-Machine/viewers/version-3.html)

### Version 3 thermal flow

[![Scaled Version 3 cutaway showing the rear intake, lower fin channels, blower, return duct and upper fin tunnel.](docs/drawings/BC-250-airflow-cutaway.png)](docs/drawings/BC-250-airflow-cutaway.png)

Air enters below the rear I/O panel, passes through the lower heatsink fins into the blower, then turns back through the upper heatsink toward the rear. Arrow colors indicate relative warming along the path.

## Version 4 · Design in development

V4 keeps the stepped silhouette and puts the PSU beside the BC-250. Each has a separate intake and roof exhaust. The revised blower plate has three round towers and a recessed butyl tape seat. The trough has extended inlet ears and eight blind M3 insert pockets. The revised mount still needs a physical fit check, and the first PSU duct print showed some perimeter lift. Thermal results are available for the V3 build only.

![Version 4 with translucent shell and side-by-side ducts](docs/version-4.png)

[Redesigned assembly viewer](https://thatoneguydavid.github.io/BC-250_Steam-Machine/viewers/version-4.html)

### Enclosure and exterior

The review model shows the smooth shell, integral PSU duct retaining ledge and removable rear panel. The shell and rear panel measure 235.75 × 345 × 104.23 mm together. Rear interfaces remain in development.

[Part drawings and design notes](docs/enclosure.md)

### Power supply duct assembly

The small blower takes fresh air from beneath the case and drives it through the upright PSU. A clip-in outlet and separate stepped lip ring carry the exhaust through the roof.

[Part drawings and design notes](docs/power.md)

### BC-250 cooling assembly

Air enters through a removable mouth beneath the rear panel. The purple trough guides it through the lower fins to the Wathai blower. A separate round-tower plate mounts the blower, and the return duct and support bridge direct air back through the upper heatsinks.

[Part drawings and design notes](docs/cooling.md)

### BC-250 board and rear I/O

The community STEP supplies the PCB, backplate, upper heatsinks and board power connector. V4 omits the stock aluminum I/O bracket. The separate case rear panel remains in place. I measured the rear connector housings to shape the roof scoop around them.

[Part drawings and design notes](docs/board.md)

In the comparison viewer, drag to rotate both versions, Shift-drag to pan and scroll to zoom. Swap keeps your viewing angle. Your browser remembers visibility, camera settings and the selected versions after refresh. [Project website](https://thatoneguydavid.github.io/BC-250_Steam-Machine/)
