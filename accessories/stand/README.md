# Stand (optional, experimental)

An adjustable stand for the OpenFlight unit. Four locking legs set the height, a bullseye level shows when it's level, and an optional bracket holds a laser pointer for aiming. The legs have a height scale, and with the IWR legs it reads your **IWR radar height** directly, ready to enter in your config.

Fits every `v1` shell, with or without feet: the feet drop through four round holes in the deck, so the case sits directly on the deck and the leg scale reads the same either way.

![Front render](renders/front.png)
![Rear render](renders/rear.png)

## What to print

| Part | File | Qty |
| --- | --- | --- |
| Deck | [`deck/Stand-Deck.stl`](deck/Stand-Deck.stl) | 1 |
| Lock shoe | [`lock-shoe/Stand-Lock-Shoe.stl`](lock-shoe/Stand-Lock-Shoe.stl) | 4 (+2 spares) |
| Legs | one file from [`legs/`](legs/), see below | 4 |
| Laser bracket (optional) | [`laser-bracket/Stand-Laser-Bracket.stl`](laser-bracket/Stand-Laser-Bracket.stl) | 1 |

### Choosing legs

Every leg has a height scale marked along it. There are three sets, and they differ only in what the scale measures:

- **`iwr-exp-front/`**: the scale reads the IWR radar height, for the experimental radar front ([`stls/radar/experimental/`](../../stls/radar/experimental/)).
- **`iwr-std-front/`**: the scale reads the IWR radar height, for the standard radar front ([`stls/radar/v1/`](../../stls/radar/v1/)).
- **`deck-height/`**: the scale reads the height of the top of the deck (where the unit sits).

If you have an IWR, pick the set for the radar front you printed. Each set comes with short or long legs and with the scale in millimetres (`-mm`) or inches (`-in`). The ranges below are the **numbers on the scale**, not the length of the leg, so choose short or long by the height you want:

| Set | Scale on short legs | Scale on long legs |
| --- | --- | --- |
| [`iwr-exp-front/`](legs/iwr-exp-front/) | 60–125 mm (2 3/8–4 7/8 in) | 125–195 mm (4 7/8–7 5/8 in) |
| [`iwr-std-front/`](legs/iwr-std-front/) | 64–129 mm (2 5/8–5 in) | 129–199 mm (5–7 3/4 in) |
| [`deck-height/`](legs/deck-height/) | 15–80 mm (5/8–3 1/8 in) | 80–150 mm (3 1/8–5 7/8 in) |

## How to print

PETG, 0.4 mm nozzle, Bambu Studio's default settings (the 0.20 mm Standard profile), or your slicer's standard profile, with the changes below. The files load in their print orientation, so print them as loaded.

| Part | Notes |
| --- | --- |
| Deck | No supports. **Set the brim to None**: with one it won't fit on a 256 mm (10 in) bed, and the leg scale is read against the bottom edges of the sleeves. It's 248 × 173 mm (9.8 × 6.8 in) and needs a bed of at least 250 × 210 mm (9.8 × 8.3 in); keep it centred |
| Legs | Standing on the round pad, no supports. **3 walls and 20% infill**, so the legs are strong enough to carry the unit |
| Lock shoes | No supports |
| Laser bracket | Ring face down. **Tree supports** |

The holes are sized for M3 heat-set inserts 4 mm long × 5 mm across. Leave hole/XY compensation at 0 and don't drill them out.

## Hardware

| Qty | Item |
| --- | --- |
| 4 (+7 with the laser bracket) | M3 brass heat-set inserts, 4 mm long × 5 mm across |
| 4 (+7 with the laser bracket) | M3 × 12 mm knurled thumb screws |
| 1 | 1-1/4 in (32 mm) round bubble spirit level |
| 1 (optional) | Class 2 (≤1 mW) laser pointer, 10–24 mm (3/8–15/16 in) across |

## Assembly

1. Heat-set an insert in the outside face of each leg sleeve. For the laser bracket, also put one in the block between the two left-hand sleeves and six in the bracket rings.
2. Drop a **lock shoe into the cut-out in each sleeve**, teeth facing the leg, and screw a thumb screw in until it just touches the shoe.

   ![Lock shoe (orange) in its sleeve, between the thumb-screw hole and the leg (stand shown see-through)](renders/assy-lock-shoe.png)

3. Press the bubble level into the round pocket at the back of the deck. Use superglue or similar to glue it in place.
4. Slide the legs in from below, set all four to the same number on the scale, and tighten the thumb screws.

## Use

**Levelling:** put the unit on the stand. Loosen one or two legs at a time, raise or lower them until the bubble is centred, then tighten their screws.

**Reading the scale:** read the number that lines up with the **bottom edge of the sleeve**. On the IWR legs, that's your radar height (floor to the centre of the IWR antenna): enter it as `--iwr6843-radar-height-m`, in metres (mm ÷ 1000, or inches × 0.0254).

The reading is from the floor the stand is on. If the ball sits on a hitting mat, set `--iwr6843-ball-height-m` from that same floor: mat thickness + 21 mm (0.83 in).

**Laser:** screw the bracket onto its block and put the pointer in the rings. Aim the unit at your target once using the camera, then adjust the ring screws until the dot sits on the target. From then on, aim the unit by putting the dot on the target.
