# Laminated Foil U-Winding Axial-Flux Motor — a public-domain design note

**Dedication:** This design note is released into the public domain (CC0).
Anyone may build, modify, or commercialise what is described here, for any
purpose, without permission or attribution. It is offered in the hope that it
is useful to someone. It is a design study, not a tested product — no
prototype has been built, and all performance figures are engineering
estimates. Build and operate at your own risk; the machine described
involves strong magnets, high currents, and fast-spinning steel.

— Robert Eklund, December 2026

---

## The core idea: a winding made of stamped foil U's

Instead of winding round wire, form each turn of the coil from a flat strip
of copper foil cut into a **U shape**, insulate it, and stack the U's so
their legs form the coil. The motivation is eddy-current loss: at the
electrical frequencies of a fast permanent-magnet machine (hundreds to
thousands of Hz), a solid or thick conductor wastes power on internal eddy
currents and its AC resistance climbs well above its DC resistance. Thin
foil layers keep AC resistance close to DC, and a flat stack achieves a
copper fill factor of roughly 60–80% of the winding window, versus 35–50%
for round wire.

Key practical points learned while working the idea through:

- **Wire the stack in series, not parallel** (serpentine): parallel layers
  share current unevenly and circulate currents between themselves.
- **Cut edges are bare copper** and will short layer-to-layer if you coat
  first and cut second. The fix is the manufacturing sequence below.
- **End connections dominate.** The tabs where U's join must be large-area
  joints — soldered, brazed, welded, or clamped with real contact pressure —
  or the joints become the hottest part of the machine.

## Manufacturing process: stamp → enamel → stack

1. **Stamp** (or laser/waterjet-cut, for prototypes) the copper foil into
   U shapes, with a tab at the end of each leg and a registration hole in
   each tab.
2. **Deburr and radius the edges** — sharp edges cut through enamel.
3. **Mask the tabs**, then **enamel** the rest (2–3 dip coats, ~60–100 µm
   build). Stamping before enamelling means the cut edges get coated,
   which is the whole point of the order.
4. **Stack** the U's on the registration holes, alternating tab ends so
   the stack naturally forms a series serpentine. Join the tabs — welded
   if possible; otherwise selectively tin- or silver-plate the tabs and
   bolt them with Belleville washers. A plain bolted bare-copper joint
   oxidises and becomes a maintenance item (1 mΩ at 120 A is a 14 W hot
   spot).

**Foil thickness** (at a fixed ~3 mm total stack height): 0.25 mm is the
recommended compromise (~10 layers, ~81% copper). Thinner foil (0.10 mm)
gives more turns (higher voltage constant, less current for the same
torque) but ~30% more copper loss and fragile handling; thicker (0.50 mm)
is easier to build and slightly lower-loss at DC but behaves worse at
high electrical frequency.

## The motor: dual-platter axial-flux layout

The winding concept applied to a motor, sized for an ordinary North
American wall outlet (115 V / 15 A):

- **Layout:** two 12-inch steel platter rotors, **6 mm thick**, magnets
  facing inward, with the foil stator potted in a rigid ring between
  them. Two airgaps of ~1 mm — keep them equal, or the large axial
  magnetic pull (~6,700 N per face at 0.6 T) stops cancelling and loads
  the bearings.
- **Magnets:** 30 pie-slice NdFeB magnets per platter, N/S alternating.
  They sit in shallow (~1.5 mm) locating recesses — *not* deep pockets:
  the return flux needs ~5 mm of steel behind the magnets, and a 6 mm
  platter cannot spare it. A thin non-magnetic face plate over the
  magnets is the primary retention. Tie the platters together at the rim
  with a spacer ring so the pair acts as a closed drum (a 6 mm disc has
  only ~0.42× the bending stiffness of an 8 mm one). Rotor total ≈ 6.9 kg.
- **Stator:** 36 foil pie-slice coils (legs radial, U-bend at the inner
  radius, joints at the rim), 12 per phase in series, 0.25 mm foil.
  One coil ≈ 200 mm of conductor, ≈ 1.1 mΩ; ≈ 13 mΩ per phase.
  Coil/pole combination: 36 coils / 30 poles.
- **Sensing:** Hall pickups on the stator edge. (Sensorless control does
  not work well here — see gotchas.)
- **Supply:** it will **not** run plugged straight into the wall. It needs
  a rectifier + 3-phase inverter (rectified 115 V ≈ 160 V DC bus) rated
  for the **phase current (45–90 A)**, not the 15 A wall current.

## Estimated performance (design point, unbuilt)

Outlet ceiling: 1,725 W in → ≈ 1,400 W (~1.9 hp) at the shaft, ≈ 1,100 W
continuous after the 80% circuit derating. Back-EMF constant ≈ 0.17 V per
rad/s; torque constant ≈ 0.17 N·m/A.

| Speed | Usable torque | Limited by |
|---|---|---|
| 2,650 rpm | ≈ 5 N·m (≈ 4 N·m continuous, ~30 A phase) | supply power |
| 3,600 rpm | ≈ 3.7 N·m | supply power |
| 4,500 rpm | ≈ 3.0 N·m | back-EMF headroom |
| 5,000 rpm | ≈ 1.5–2 N·m | back-EMF headroom |
| 5,300 rpm | 0 — no-load speed | back-EMF meets the bus |

Short bursts: ≈ 7.6 N·m at 45 A, ≈ 15 N·m at 90 A (starting / seconds).
The layout's torque capacity (~55+ N·m per airgap) is far above what a
wall outlet can feed, so the foil runs cool at working speeds. Sweet spot
as drawn: ≈ 3,600 rpm, ≈ 1.4 kW, ≈ 4 N·m. Electrical frequency is 450 Hz
at 1,800 rpm and ≈ 1,325 Hz at 5,300 rpm — inside the foil's comfort zone.

Mechanical ceilings are not the limit: disc stress at 5,300 rpm is
≈ 23 MPa against a 250–500 MPa yield, and burst territory is up around
15,000–20,000 rpm. Windage (~0.3–1 kW at 5,300 rpm) would eat the entire
outlet supply by ~8,000 rpm.

**Comparisons:** roughly 40× the shaft power of a typical 52″ ceiling fan
(~30 W shaft); in the power class of a performance e-bike motor
(1,000–1,500 W) but a fast spinner — through an 8:1 reduction it would
give ≈ 38 N·m at ≈ 330 wheel rpm (~26 mph on a 26″ wheel). At 10–13 kg
for the whole machine it suits stationary use, not a bicycle.

## Drive gotchas (read before choosing a controller)

- **Very low inductance** → PWM current ripple is enormous unless the
  drive switches fast (~100 kHz class) or series inductance is added.
  Cheap e-bike/RC controllers will overheat or current-limit badly.
- **Low back-EMF at low speed** makes sensorless controllers nearly blind
  at startup. Use the Hall sensors.
- The U's are grouped into **three phases** offset 120° electrical,
  driven as a BLDC — not a single loop fed DC.

## Variants worth knowing about

- **Rewire option:** each phase as two parallel paths of 6 coils halves
  the back-EMF per rpm and doubles the speed ceiling to ≈ 10,500 rpm,
  at half the torque per amp. Windage makes most of that range unusable
  on wall power.
- **Single-platter variant:** one 12 mm platter with a stator on each
  side (magnets as through-pairs). Same rotor weight, ~3.4× stiffer
  disc, stators bolt to the housing (easier wiring, cooling, shimming) —
  but the housing must resist ~6.7 kN of pull per side, and torque per
  amp drops ~10–30% unless laminated back-iron rings are added behind
  the foil. A 180° electrical stagger (6° mechanical) between the two
  stators smooths torque ripple; swap two leads on the staggered stator.
- **Scaling:** torque scales roughly with diameter³ and the speed ceiling
  with 1/diameter. A 16″ version would give ≈ 2.4× the torque and
  ≈ 4,000 rpm no-load; 18″, ≈ 3.4× and ≈ 3,500 rpm — with much heavier
  rotors. On wall power the outlet, not the iron, caps the output.
- **Higher-voltage supply:** on a ~400 V DC bus the same machine's
  back-EMF ceiling rises to ≈ 13,000 rpm (usable ≈ 10,000 rpm, limited
  by windage and rotor stress), with ≈ 8–10 kW continuous / ≈ 24–26 kW
  bursts *if* the stator is water-cooled — a water-cooled rim ring
  clamping the stator's outer edge roughly doubles continuous current
  (≈ 60 A → ≈ 120 A) and continuous torque (≈ 10 → ≈ 20 N·m).

## Assumptions (change these and the numbers move)

Gap flux ≈ 0.6 T; magnets ≈ 4–5 mm thick NdFeB (grade not specified);
36 U's total (12 per phase in series); two 1 mm airgaps. This note
summarises a December 2026 design session; a dimensioned schematic
(axial-flux-motor-schematic.svg) accompanies it.
