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

For Version 4, I kept the stepped silhouette and widened the case to put the PSU and BC-250 side by side. Each gets its own air path. I used AI-assisted 3D CAD drafting to turn measurements, marked-up screenshots, and lessons from Version 3 into revised parts in FreeCAD. The first PSU duct print showed slight lifting along the perimeter. For the next print I’m trying an 8 mm outer brim with zero gap. The separate main blower mount and removable inlet funnel are at the fit-print stage. Thermal results for this revision are still ahead.

![Version 4 with translucent shell and side-by-side ducts](docs/version-4.png)

[Redesigned assembly viewer](https://thatoneguydavid.github.io/BC-250_Steam-Machine/viewers/version-4.html)

### Enclosure and exterior

The smooth shell is the default. An optional set of ochre, slate, and graphite trim pieces draws on the look of Star Trek: The Next Generation. The rear panel and decorative front faceplate are still in development.

[Part drawings and design notes](docs/enclosure.md)

### Power supply duct assembly

The small blower takes fresh air directly from underneath the case, drives it through the supply, and sends the warm air upward at the rear. The whole three-sided channel lifts out as a unit.

[Part drawings and design notes](docs/power.md)

### BC-250 cooling assembly

Air enters through a removable 30 mm-high mouth below the rear I/O panel. Its full-width ramp feeds the downward-facing fins. The large blower mounts on a separate plate beneath the trough, and the loopback returns air to the upper heatsinks.

[Part drawings and design notes](docs/cooling.md)

### BC-250 board and rear I/O

The community board model supplied the PCB, backplate, stock bracket, upper heatsinks, and board power connector. I measured the rear connectors with the panel removed so the exhaust scoop could sit closer to the hardware.

[Part drawings and design notes](docs/board.md)

The viewers support free rotation, roll, cursor-centered zoom, and saved orientation. [Project website](https://thatoneguydavid.github.io/BC-250_Steam-Machine/)
