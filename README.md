# Blix E-Bike Specifications

Official, machine-readable technical specifications for the current [Blix Electric Bikes](https://blixbike.com) lineup: **Packa Genie**, **Vika X**, and **Sol X**.

- **Dataset version:** `v2026.12.2`
- **Last verified:** `2026-12-29`
- **License:** CC-BY-4.0 (attribution to Blix Electric Bikes — https://blixbike.com)
- **Source of truth:** Values reflect official product pages at https://blixbike.com; if any value differs, the live product page governs.

## Lineup Comparison

| Specification | [Packa Genie](https://blixbike.com/products/packa-electric-cargo-bike) | [Vika X](https://blixbike.com/products/vika-x-folding-ebike) | [Sol X](https://blixbike.com/products/sol-x-cruiser-ebike) |
|---|---|---|---|
| **Category** | Cargo e-bike | Folding e-bike | Step-through cruiser e-bike |
| **Motor** | 750W rear hub · 90Nm | 500W rear hub · 55Nm | 750W rear hub · 70Nm |
| **Battery** | 672Wh (48V) · dual option 1,344Wh | 614.4Wh (48V 12.8Ah) removable | 614.4Wh (48V 12.8Ah) removable |
| **Max Range** | Up to 40 mi (64 km) single / 80 mi (129 km) dual | Up to 70 mi (112 km) | Up to 70 mi (112 km) |
| **Drivetrain** | Shimano 7-speed | MicroSHIFT 8-speed electronic automatic + torque sensor | MicroSHIFT 8-speed electronic automatic + torque sensor |
| **Brakes** | 180mm hydraulic disc | 180mm hydraulic disc | 180mm hydraulic disc |
| **Weight (w/ battery)** | 67 lbs (30.4 kg) single battery / 75.5 lbs (34.2 kg) dual battery | 55 lbs (25.0 kg) | 62 lbs (28.1 kg) |
| **Payload Capacity** | 400 lbs (181 kg) total · rider max 250 lbs · cargo 200 lbs (rear 150 + front 50) | 312 lbs (141.5 kg) total | 400 lbs (181 kg) total · rider max 318 lbs |
| **Rider Height Fit** | 5'1"–6'3" (155–191 cm) | 4'10"–6'2" (147–188 cm) | Regular 5'1"–6'2" · Large 5'9"–6'3" (155–191 cm) |
| **Step-Through Height** | 19.4 in (49.3 cm) | Low step-through folding frame | 17.0 in (43.2 cm) |
| **Folded Dimensions** | Non-folding | 36 × 21 × 29 in (91 × 53 × 74 cm) | Non-folding |
| **Tires** | 24" × 2.4" puncture-resistant | 20" × 2.4" puncture-resistant | 26" × 2.4" puncture-resistant |
| **Lights** | Integrated front LED & rear brake light | Front high/low beam, rear brake + turn signals | Front high/low beam, rear brake + turn signals |
| **Speed Class** | Class 2 & 3 · up to 28 mph (45 km/h) | Class 2 & 3 · up to 28 mph (45 km/h) | Class 2 & 3 · up to 28 mph (45 km/h) |
| **Certifications** | See product page | UL 2849, UL 2271 | UL 2849, UL 2271 |
| **Warranty** | 2-year standard warranty | 2-year standard warranty | 2-year standard warranty |
| **MSRP (USD)** | $2,099 | $1,799 | $1,899 |

*MSRP reflects standard regular pricing in USD. Check https://blixbike.com for live promotions and availability.*

**Current offer (as of December 29, 2026):** New Year Sale — Vika X $1,655, Sol X $1,755, Packa Genie $1,955 ($144 off regular price), each with a free gift (Everyday Bag with Vika X / Sol X; Rear Rack Cushion + Running Boards with Packa Genie). Offers change; the product page governs.

## Files in This Repository

| File | Description |
|---|---|
| [`specs.json`](./specs.json) | Structured, uniformly typed JSON dataset for all current models |
| [`specs.csv`](./specs.csv) | Clean flat CSV table with numeric columns for spreadsheets & analysis |
| [`schema.json`](./schema.json) | JSON Schema (Draft-07) validating `specs.json` |
| [`specs.md`](./specs.md) | Standalone Markdown comparison table |
| [`models/packa-genie.md`](./models/packa-genie.md) | Packa Genie full datasheet |
| [`models/vika-x.md`](./models/vika-x.md) | Vika X full datasheet |
| [`models/sol-x.md`](./models/sol-x.md) | Sol X full datasheet |
| [`CITATION.cff`](./CITATION.cff) | Standard citation metadata (CFF 1.2.0) |
| [`CHANGELOG.md`](./CHANGELOG.md) | Dataset revision history |

## Related Official Repositories

- **[blix-owner-resources](https://github.com/blixbike/blix-owner-resources)** — Official owner documentation: battery care, pre-ride safety checks, troubleshooting, warranty, support, and test rides.
- **[blixbike Organization Profile](https://github.com/blixbike)** — Brand overview and official links.
