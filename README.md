# FPC RFQ Checklist: What to Send for an Accurate Flex PCB Quote

I'm Zou Hui, an FPC engineer. I don't run a fab of my own — I coordinate flex PCB fabrication and assembly with partner factories, and a lot of my work is engineering review and DFM checks before anything goes into production.

This is the checklist I work through when reviewing a request for quote. The more of it you can send up front, the fewer assumptions the factory has to make — and assumptions are where quote revisions and delays usually come from.

## Files and data to send

- [ ] **Gerber files** — RS-274X or Gerber X2, including board outline and drill files. Note the design version and date so everyone is quoting the same revision.
- [ ] **Stack-up** — layer count, copper thickness per layer, dielectric thickness, target total thickness and tolerance, stiffener locations and thickness, bend areas, and any controlled-impedance requirements.
- [ ] **Materials** — base film type and thickness (for example polyimide), adhesive or adhesiveless construction, coverlay or solder mask, stiffener material (PI, FR4, stainless steel), and shielding film if needed. If you are open to equivalents, say so — it can widen your options.
- [ ] **Surface finish** — ENIG, immersion silver/tin, OSP, hard gold on contact fingers, carbon ink, or whatever your design calls for. State gold thickness if it is specified.
- [ ] **BOM (for assembly)** — manufacturer part numbers, manufacturers, packages, quantity per board, approved alternates, and which parts you will supply yourself versus turnkey sourcing.
- [ ] **Pick-and-place data** — centroid X/Y, rotation, board side, and reference designators that match the BOM, plus the origin point used.
- [ ] **Quantity and schedule** — prototype quantity, expected production quantity (price breaks matter), panelization preference if any, and your target delivery date.
- [ ] **Test requirements** — electrical test, AOI, X-ray, functional test, bend or flex-cycle testing, acceptance criteria, and any certificates or test reports you need with the shipment.

## Details that often move the price

- Smallest trace width and spacing, and smallest hole or via size
- Static bend versus dynamic flexing, and the minimum bend radius
- Tight thickness or impedance tolerances
- Special processes: blind/buried vias, selective gold, carbon printing, shielding film, assembled stiffeners

## Before you send it

Zip the Gerbers, drawings (a PDF fabrication drawing helps a lot), BOM, and pick-and-place file into one package, named with the project and revision. If something on this list does not apply to your board, just note that — "no assembly, bare FPC only" is useful information too.

## Links

- Request a quote: https://fpcfab.com/request-a-quote/
- Background reading: [FPC stack-up design guide](https://fpcfab.com/fpc-stack-up-design-guide/)
