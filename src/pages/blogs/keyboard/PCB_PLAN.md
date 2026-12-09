# Ergogen-to-PCB Plan

## Goal

Turn `ergogen.yml` into a validated, manufacturable split-keyboard PCB.

## Design consideration: reversible PCB

The mirrored half dimensions may allow a single PCB design to serve as either
half by flipping the board. Keep this option in mind when choosing footprints,
controller pin mapping, routing, connectors, and mounting arrangements.

- Provide solder pads on both PCB faces for every switch location, including
  compatible hot-swap socket pads if hot-swap support is retained.
- Allow the Helios OxB2 controller to be mounted on either PCB face, with a
  verified pin mapping for each assembly orientation. This may require a
  reversible controller footprint or configurable solder jumpers.
- Check diode placement and polarity, USB-C access, component clearance,
  mounting holes, and silkscreen for both assembly orientations.

This is an option to evaluate, not a confirmed capability of the current
design. Mirrored outlines alone do not guarantee electrical reversibility;
the current separate left/right PCB definitions and non-reversible switch
footprints have not yet been adapted for this.

## Lighting and wired interconnect requirements

- Provide per-key RGB for visibility in dim environments, with distinct
  colours indicating the active firmware layer: 38 keys per half, 76 total.
- Tentatively select SK6812 MINI-E addressable RGB LEDs, one per key. Verify
  the exact part's datasheet and footprint before committing to the design.
- Use north-facing switch and LED placement: the switch's LED opening faces
  the top of the keyboard. Apply this relative to each key's orientation,
  including rotated thumb keys and mirrored halves. The existing switch
  footprint orientations still need verification against this requirement.
- The owner confirms the switches have a shine-through port in the base.
  Verify that the chosen LED aligns with the port and clears the switch.
- Prefer static, adjustable low-brightness layer colours over decorative
  animations. Keycaps will be custom-made; their materials, profile, and
  legend illumination remain to be designed. Provide keycap suggestions
  when requested. Opaque legends will not become readable simply by adding
  RGB underneath them.
- Proposed implementation: QMK RGB Matrix with a separate addressable RGB
  LED chain driven by a local GPIO on each half. Configure split lighting
  support and layer synchronisation so both halves display the active layer.
  Exact LED footprint offsets, chain order, and GPIOs remain to be selected.
- Retain wired USB power and no battery. A three-wire interconnect carrying
  5V, GND, and half-duplex serial DATA can support this arrangement; local
  LED data does not require another inter-half wire. Connector selection and
  serial firmware configuration are still pending.
- Budget current for all 76 LEDs, both controllers, and the display against the actual
  USB supply and module power path. Rate the interconnect for the remote
  half's load, add appropriate protection and decoupling, and determine
  whether the selected LEDs require 3.3V-to-5V data level shifting.
  Firmware brightness limits are not a substitute for electrical ratings.
- Keep reversible assembly in consideration: check LED emitting direction,
  switch/socket clearance, PCB cutouts where needed, and data-chain
  routing for both assembly orientations. Populate one LED per key in the
  selected assembly, not duplicate active chains on both PCB faces.
- Before applying the LED footprint to all keys, verify its fit and light
  path with the KS-8 switches, MX hot-swap sockets, and keycaps, including the
  rotated thumb keys and both potential assembly orientations. Check for
  north-facing switch interference with the intended keycap profile.
- Investigate the existing marbastlib MX switch, diode, and LED footprint
  example as prior art. Confirm the exact footprint and version, license,
  LED variant, pad nets, orientation, socket compatibility, and reversible
  assembly support before adopting it; it has not yet been evaluated here.

### Amoeba Royale per-key reference

The [Amoeba Royale PCB and schematics](https://github.com/mtl/keyboard-pcbs/tree/7d26fe9ba3dc4dc462b70a8bf1b944632b80afbe/amoeba-royale)
provide an example of a single-key, hand-wired PCB, released with a
[CC0 declaration](https://github.com/mtl/keyboard-pcbs/blob/7d26fe9ba3dc4dc462b70a8bf1b944632b80afbe/amoeba-royale/LICENSE).
Use it as a placement and wiring reference, not as a ready-to-copy footprint:

- The example combines a Kailh MX hot-swap socket, switch centre and
  locating holes, an SMD diode (with an alternative through-hole diode),
  and an SK6812 MINI LED on the back of the board.
- Its LED is approximately 4.94 mm from the switch centre, and the PCB has
  a rounded rectangular `Edge.Cuts` opening around the LED. This is a useful
  reference for the light path; it is not a validated MINI-E cutout.
- The switch connects to a matrix net and a diode, which connects to the
  other matrix net. The LED has separate power, ground, data-in, and data-out
  connections; its data-out is chained to the next LED. The example's
  external wire pads are for a hand-wired single-key board and are not
  required at every key on this PCB.
- Our existing Ergogen MX footprint already supplies the switch and socket
  holes, and the diode footprint supplies SMD and through-hole options.
  Their exact placement, diode polarity, socket clearance, and switch
  orientation must be checked with the selected LED and on both halves.
- The reference specifies **SK6812 MINI**, not MINI-E. Confirm the exact
  MINI-E datasheet, emitting face, pad numbering, mounting and cutout needs
  before designing our LED footprint. Verify both assembly faces if the PCB
  becomes reversible, and choose only one diode option per key.
- Design the per-key copper paths for our matrix and LED chain rather than
  transferring the hand-wired board's traces. Check clearances and power
  distribution on the complete PCB, then run DRC and physically test a
  representative key before manufacture.

## Display requirements

- Add a small display for the active layer and host keyboard status, including
  Caps Lock and Num Lock. Define any additional indicators when designing the
  display layout and firmware.
- Each half will carry a small display mounted above its controller. Select
  the display model and size; check readability, viewing angle, case opening,
  mounting height, insulation, and clearance for the controller, USB-C
  connector, reset access, and thumbfan on both halves.
- Select a firmware-supported interface and reserve its GPIOs, supply, and
  connector or footprint. A small I2C OLED is one possible option, but the
  model and interface are not yet chosen.
- Implement layer and host-lock status on both displays in firmware and verify
  the required state is synchronised over the split link. Include both displays
  in the USB power budget and the remote display in the interconnect budget.
- Consider display mounting, visibility, connector placement, and assembly
  on either face when evaluating a reversible PCB.

## Micro Controller Details

Raspberry PI Mini Development Board ProMicro RP2040 compatible with Helios OxB2 MicroPython

The purchased RP2040ProMicro is an RP2040 module sold as compatible with the
Helios OxB2 / ProMicro form factor. The owner has confirmed that the purchased
boards match the seller images below. These images, rather than the original
Helios revision's pinout, are the reference for this design. The seller lists
4M/16M flash variants, a dual-core Cortex-M0+ at 133 MHz, and 264 kB SRAM;
the installed flash variant has not been recorded.

![Dimensions](HeliosOxB2_Dimensions.avif)

![Pin Diagram](HeliosOxB2_PinDiagram.avif)

### Controller footprint and mapping

The custom [RP2040 ProMicro footprint](footprints/rp2040_promicro.js) provides
both 13-hole perimeter headers, including the USB-end GPIO10 and GPIO11 holes
missing from Ergogen's built-in 24-pad `promicro` footprint. Parameters and
silkscreen use the module's native GPIO labels, not Arduino pin numbers.
The existing matrix GPIO choices are retained on both halves.

With the component face viewed from above and USB-C at the top, the seller
diagram gives these header orders, from USB end to far end:

| Position | Left header | Right header |
| --- | --- | --- |
| 1 | GP10 | GP11 |
| 2 | GP0 | 5V |
| 3 | GP1 | GND |
| 4 | GND | RST |
| 5 | GND | 3V3 |
| 6 | GP2 | GP29 |
| 7 | GP3 | GP28 |
| 8 | GP4 | GP27 |
| 9 | GP5 | GP26 |
| 10 | GP6 | GP22 |
| 11 | GP7 | GP20 |
| 12 | GP8 | GP23 |
| 13 | GP9 | GP21 |

`GP1`-`GP7` connect to `COL1`-`COL7`; `GP8`, `GP9`, `GP10`, `GP11`,
`GP20`, and `GP21` connect to their correspondingly numbered `ROW` nets.
`V5`, `V3V3`, `GND`, and `RST` are footprint parameters for nets `5V`,
`3V3`, `GND`, and `RST`. Unused GPIOs retain distinct `GP` net names.

The module outline is 33 x 17.78 mm and the first-to-last header span is
30.48 mm, as dimensioned in the seller drawing. The footprint uses 2.54 mm
header pitch, 15.24 mm between header rows, and standard Pro Micro
1.0922 mm drills / 1.7526 mm pads. Row spacing, edge offsets, drill fit,
socket fit, and USB-C overhang still need measurement or a full-size fit check
before manufacture; the supplied drawing does not dimension all of these.
Auxiliary internal/end pads are not included because they are not needed for
the matrix and their positions are not dimensioned.

`orientation: up` represents the module component face towards the PCB front;
`down` reflects the header positions across the footprint's long axis for
the opposite-facing module. Both use plated through-holes. These are still
two separate PCB layouts, not a jumper-configurable reversible controller
socket; a single reversible PCB requires a separate routing/assembly decision.

### Generating and checking the design

Run `npm install` once, then `npm test` and `npm run generate`.
Ergogen is pinned to v4.3.0. The generation script loads the local footprint
and writes the PCB files and DXF/SVG outlines to `output/`. SVG previews include
a white background so black outlines remain visible in dark-mode viewers and
when printed; PCB and DXF geometry is unchanged.
Running `npx ergogen ergogen.yml` alone no longer loads the required custom
footprint. Tests check both orientations' pad positions and net assignments,
and check that every matrix net reaches one controller pad without duplicate
matrix positions.

## Plan

1. **Complete the electrical matrix**
   - ~~Choose controller GPIO pins for every matrix column and row on both halves and map them to the seller's header pinout.~~ Verify the physical footprint fit before manufacture.
   - ~~Define the column and row nets used by `{{column_net}}` and `{{row_net}}`.~~
   - ~~Reconcile the thumbfan net assignments with the GPIO grids.~~ Verified both halves: four thumb keys use `COL4`–`COL7` on `ROW21`, and the bracket key uses `COL7/ROW20` (`Bottom_Inner2`); all 38 matrix positions per half are unique.
   - Verify switch and diode `from`/`to` parameters match the intended matrix scan direction.
   - Connect and verify controller USB power and ground nets.

   **Purchased RP2040ProMicro GPIO reference**

   - Through-hole header GPIOs: `0`–`11`, `20`–`23`, and `26`–`29`.
   - Auxiliary pads shown: `12`–`16`, `18`, `24`, and `25`. The diagram identifies GPIO `17` as `RGB_LED`; do not treat it as an unrestricted matrix GPIO.
   - GPIO `19` is not shown as exposed. Auxiliary pad exposure does not establish that a pin is free of on-board connections; these pads are not used in the current footprint.
   - `GND`, `5V`, `3V3`, and `RST` are not GPIO pins.
   - Source: the seller's [pin diagram](HeliosOxB2_PinDiagram.avif), confirmed by the owner to match the purchased boards. This supersedes the earlier original-Helios pin reference, including its GPIO17/25 LED assignments.

   ### Net assignment worksheet

   Fill in the net name and MCU GPIO number for each entry. Keep left and right assignments separate unless the circuit design intentionally shares them.

   | Half | Matrix column | Net name | MCU GPIO |
   | --- | --- | --- | --- |
   | Left | outer | COL1 | 1 |
   | Left | pinky | COL2 | 2 |
   | Left | ring | COL3 | 3 |
   | Left | middle | COL4 | 4 |
   | Left | index | COL5 | 5 |
   | Left | inner | COL6 | 6 |
   | Left | inner2 / Extra | COL7 | 7 |
   | Right | outer | COL1 | 1 |
   | Right | pinky | COL2 | 2 |
   | Right | ring | COL3 | 3 |
   | Right | middle | COL4 | 4 |
   | Right | index | COL5 | 5 |
   | Right | inner | COL6 | 6 |
   | Right | inner2 / Extra | COL7 | 7 |

   | Half | Matrix row | Net name | MCU GPIO |
   | --- | --- | --- | --- |
   | Left | modifiers / thumb | ROW21 | 21 |
   | Left | bottom | ROW20 | 20 |
   | Left | home | ROW11 | 11 |
   | Left | top | ROW10 | 10 |
   | Left | numbers | ROW9 | 9 |
   | Left | function | ROW8 | 8 |
   | Right | modifiers / thumb | ROW21 | 21 |
   | Right | bottom | ROW20 | 20 |
   | Right | home | ROW11 | 11 |
   | Right | top | ROW10 | 10 |
   | Right | numbers | ROW9 | 9 |
   | Right | function | ROW8 | 8 |

   | Signal | Net name | MCU pin / destination |
   | --- | --- | --- |
   | Ground | GND | Controller ground pins |
   | USB power | 5V | Helios OxB2 USB-C 5V input |
   | Logic power | 3V3 | Helios OxB2 3.3 V output |
   | Split connection / communication | | |

   **Reset switch decision**

   The Panasonic EVQ-PUC side-actuated tactile switches were removed from both
   the left and right Ergogen PCB sections. The Helios OxB2 controller already
   has an on-board reset switch, so an additional EVQ-PUC reset switch is not
   needed.

   **Power decision**

   The board is USB-powered through the Helios OxB2 USB-C port. Battery
   connectors and battery on/off switches are intentionally omitted from both
   Ergogen PCB sections. No battery-specific nets or footprints are required.

   ### GPIO Grid

   #### Left

   | | Column | Outer | Pinky | Ring | Middle | Index | Inner | Inner2 |
   | --- | --- | --- | --- | --- | --- | --- | --- | --- |
   | Row | GPIO | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
   | Function | 8 | F1 | F2 | F3 | F4 | F5 | F6 | |
   | Number | 9 | 1 | 2 | 3 | 4 | 5 | 6 | |
   | Top | 10 | Tab | Q | W | E | R | T | |
   | Home | 11 | Caps | A | S | D | F | G | |
   | Bottom | 20 | Shift | Z | X | C | V | B | `{[` |
   | Modifier / Thumb | 21 | Ctrl | System | Alt | Esc | \ | Space | Function |

   note: the `{[` key is physically on the Thumb row, but GPIO key-wise it sits on the Bottom_Inner2 position

   #### Right

   Mirrored from the left layout. Each half uses its own controller GPIO
   assignments.

   | | Column | Inner2 | Inner | Index | Middle | Ring | Pinky | Outer |
   | --- | --- | --- | --- | --- | --- | --- | --- | --- |
   | Row | GPIO | 7 | 6 | 5 | 4 | 3 | 2 | 1 |
   | Function | 8 | | F7 | F8 | F9 | F10 | F11 | F12 |
   | Number | 9 | | 7 | 8 | 9 | 0 | - | = |
   | Top | 10 | | Y | U | I | O | P | #~ |
   | Home | 11 | | H | J | K | L | :; | @' |
   | Bottom | 20 | `]}` | N | M | <, | >. | ?/ | Shift |
   | Modifier / Thumb | 21 | Backspace | Enter | ` | Alt Gr | System | App | Ctrl |

   note: the `]}` key is physically on the thumb row, but GPIO key-wise it sits
   on the Bottom_Inner2 position.

2. **Verify footprint definitions**
   - ~~Provide and configure the footprints referenced by the file: `mx`, `diode`, and the custom `rp2040_promicro`.~~
   - ~~Map controller pads to the purchased module's header pinout, including GPIO10/11.~~ Confirm mechanical dimensions and socket fit against the purchased module.
   - ~~Confirm each footprint definition supports the parameters used in `ergogen.yml`.~~ Accepted by Ergogen v4.3.0.

3. **Resolve outline and perimeter choices**
   - ~~Check the `thumbfan_right_upper` and `mirror_thumbfan_right_upper` selectors.~~ Removed both unused outline entries because the thumbfan zones define no `upper` row.
   - Confirm whether `left_plate` and `right_plate` are the intended PCB perimeters. The `left_cutout` and `right_cutout` outlines are currently defined but not used by the PCB sections.

4. **Generate and inspect Ergogen output**
   - ~~Run `ergogen.yml` with the selected Ergogen version.~~ Use `npm run generate` to load the custom controller footprint with Ergogen v4.3.0.
   - ~~Resolve configuration and missing-footprint errors preventing generation.~~ The known unmatched `thumbfan_right_upper` outline entries have also been removed.
   - Previous left and right plate-cutout prototypes verified the physical key
     layout and provided space beside the matrix above the thumbfan for the
     controller. The owner confirms that this iteration addresses the
     prototypes' ergonomic failure; confirm the current design still matches
     the aspects physically tested.
   - Inspect generated point layouts and outline SVGs for unverified mounting
     holes, mirrored geometry, controller fit, and component clearance.

5. **Complete the PCB in KiCad**
   - Open the generated board and verify footprint placement, orientation, and pad nets.
   - Set board constraints and route matrix and power connections.
   - Add copper zones if needed, then run DRC and resolve all relevant errors.

6. **Prepare manufacturing outputs**
   - Export Gerber and drill files from KiCad after validation.
   - Review the exports, board dimensions, and connector orientations before ordering.

## Completion criteria

- Ergogen generates the intended geometry and footprints without errors.
- Electrical nets and matrix scan direction are verified.
- KiCad DRC has no unresolved manufacturing-critical issues.
- Gerber and drill exports have been reviewed.
