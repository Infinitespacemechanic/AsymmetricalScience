# Asymmetrical Science - Stick Theory

> **It's not a boat or engine. It's a stick.**

This repo is the Lean backup for the posters. 3 points hidden in one stick, stacked additively.

## Table of Contents

- [The Core - N + 0.0472](#the-core---n--00472)
- [Lean Source Map](#lean-source-map)
  - [lakefile.lean](#lakefilelean)
  - [Wiggle.lean](#wigglelean)
  - [FreeFall.lean](#freefalllean)
  - [MatterFirst.lean](#matterfirstlean)
  - [Chain.lean](#chainlean)
  - [Light.lean](#lightlean)
- [Chapter 0: The +0.0472 Wiggle - Stick Theory](#chapter-0-the-00472-wiggle---stick-theory)
- [Chapter 1.5: Chain as Twisted Planes - 720 Twist](#chapter-15-chain-as-twisted-planes---720-twist)
- [Chapter 1: Free Fall is Default](#chapter-1-free-fall-is-default)
- [Chapter 2-3: Matter First - Toward Light](#chapter-2-3-matter-first---toward-light)
- [Chapter 3: Light is Spark - Due Point](#chapter-3-light-is-spark---due-point)
- [What This Is Not](#what-this-is-not)
- [Leans](#leans)
- [Zenodo Description](ZENODO_DESCRIPTION.md)
- [License](#license)

## Lean Source Map

| File | What it defines | Core constant | What it proves/checks | Mechanic sentence |
|---|---|---|---|---|
| [`lakefile.lean`](lakefile.lean) | A Lake package named `AsymmetricalScience`. | No numeric core constant. | Defines the Lean build package; it provides the package configuration used to compile the Lean sources. | "Set up the bench so the Lean pieces have one package to build." |
| [`Wiggle.lean`](Wiggle.lean) | `stick_points = 3`, `wiggle = 0.0472`, `pi_over_three = 1.0472`, `straight_fall = 1.0`, and additive `stack` and `effective` functions. | `wiggle = 0.0472`; `pi_over_three = 1.0472 = 1.0 + 0.0472`. | Defines `stack(n) = 3n + n*0.0472` and `effective(n) = 3n + n*0.0472`; no Lean theorem or runtime check is declared. | "The stick has three points, and each N gets its own 0.0472 instead of multiplying the whole stack." |
| [`FreeFall.lean`](FreeFall.lean) | Free fall as `down_is_free = 1.0`, `geodesic_down = 1.0472`, `free_fall_drift = 0.0472`, and functions for energy, gravity, and stable stacking. | `down_is_free = 1.0`; `free_fall_drift = 0.0472`; `geodesic_down = 1.0472`. | Defines `free_fall_energy(n) = n*0.0472`, `gravity(mass) = mass + mass*0.0472`, `stable(n) = 3n + n*0.0472`, and the boolean/lock statements `no_mass_no_gravity_but_free_fall_persists` and `rest_is_mass_locked`; no theorem or proof is declared. | "Down is free at 1.0, and the 0.0472 stays on the mass all through the fall." |
| [`MatterFirst.lean`](MatterFirst.lean) | A mass-first, no-Big-Bang ordering; matter, mass, light, and time statements; light bending and drift; and `deltaP(mass_per_sq_in) = mass_per_sq_in`. | `light_drift = 0.0472`; `time_tied_to_mass = 1.0`. | Checks the stated booleans and strings: matter comes first, no Big Bang is needed, matter leads to mass and light, light bending is free fall plus drift, and matter is required for light and time. No theorem or proof is declared. | "Start with the matter, because without mass in the way there is no pressure and no light." |
| [`Chain.lean`](Chain.lean) | Rational constants, additive breathing and stack functions, 720-degree closure checks, and definitions for hex, positions, and the twisted-chain statement. | `wiggle_q = 472/10000 = 0.0472`; `pi_over_three_q = 31416/30000 = 1.0472`. | Proves by `rfl` or `trivial` the 720-position and hex counts, additive breathing values, additive stack formulas, and closure at 720 and 1440 but not 360; checks that 720 is divisible by 6 and that the chain needs hex stability plus twist. | "Keep the 360 open, close the full 720, and count every half degree without dropping the 0.0472." |
| [`Light.lean`](Light.lean) | Matter-to-light chain, due-point pressure/geometry/motion strings, 60-degree lock, and additive spark output. | `light_lock = 1.0472`; `light_bending_drift = 0.0472`. | Defines and types the matter chain and booleans; checks alignment definitions and mass-collision spark `spark(mass1, mass2) = (mass1 + mass2)*0.0472`. No theorem or proof is declared. | "When mass meets at the exact pressure, geometry, and motion lock, it strikes the 0.0472 spark." |

### The Core - N + 0.0472

**Stick = 3 points - two ends + one middle hidden**
**Stack = N + 0.0472 - life is additive. Stack one with another.**

- `wiggle = Pi/3 - 1.0 = 0.0472` - inherent asymmetry, 4.72% drift
- `Pi/3 = 1.0472` - 60° LOCK, hexagon root, brachistochrone fastest time
- `1.0 = straight fall` - shortest distance, slowest time
- `effective = 3n + n*wiggle` - stays additive instead of Euler *1.0472 exploding

Inherent asymmetry compounds forever. Plus one theory - life is additive.

### Chapter 0: The +0.0472 Wiggle - Stick Theory
[Wiggle - Stick Theory](posters/01_Wiggle_Stick_Theory.jpg)

- `stick_points = 3` - two ends + one middle
- `stack n = 3*n + n*0.0472` - LaT x N + 0.0472
- Poster provenance: First math, 2024. Green streak vs blue slow bands, Fin 720 catching every 0.5°.

### Chapter 1.5: Chain as Twisted Planes - 720 Twist
[Chain - Hex Anchor to Mobius](posters/03_Chain_Hex_Mobius.jpg)

- `hex_anchor = 6` - stable 6-link ring, 60° LOCK, periodic node/joint
- `fin_720 = 720` - catches every 0.5°, 1440 positions, double loop
- `chain_link = stick` - discrete rigid segments, 2 ends + 1 middle hidden
- `mobius_twist = 0.0472` - single half-twist, single-sided continuous strip
- `chain = stripe of twisted planes` - hex provides stability, twist creates Mobius
- `hex_per_720 = 120` - 720° / 6, breathing `n * 0.0472` not exploding
- Goes nice with Wiggle: inherent asymmetry compounds forever

### Chapter 1: Free Fall is Default
*Free fall persists at 1 s/s. Δt/Δt = 1. Time unique to each mass.*

- `down_is_free = 1.0` - axiom: down is free
- `geodesic_down = 1.0472` - aim high by 4.72%
- `free_fall_energy n = n * 0.0472` - vacuum never zero, always on
- `gravity mass = mass + mass*0.0472` - ΔP = mass/sq in, gravity only where mass stacks
- `rest_is_mass_locked = true` - rest is co-fall with local mass, not absence of motion

> No mass -> no gravity, but free fall persists.

### Chapter 2-3: Matter First - Toward Light
[Matter First](posters/03_Matter_First_No_Big_Bang.jpg)
[Toward Light](posters/02_Toward_Light_Matters_Wiggle.jpg)

> **We started with matter. Nothing comes from nothing.**
> **Time never changes 1 s/s - tied to mass.**
> **Big Bang? Nah - we started with matter stacking.**
> **No power needed. Light is power unleashed when mass collides. Without matter, no light, no time.**
> **Matter -> Mass -> Light**

Chain:
```
Matter -> Particles -> Atoms -> Mass -> Light
```

- Light bending is the same 4.72% drift: light falls at 1 s/s too through ΔP
- Due point = Exact pressure, geometry, & motion alignment for discharge = SPARKS
- Light = spark at 1.0472-60° LOCK where pressure and free-fall balance

### Chapter 3: Light is Spark - Due Point
[Matter First - Toward Light](posters/03_Matter_First_No_Big_Bang.jpg)

- `Matter was always there` - Nothing comes from nothing
- `Chain: Matter -> Particles -> Atoms -> Mass -> Light`
- `light = spark` - power unleashed when mass collides, no power needed until collision
- `due_point = pressure + geometry + motion = SPARKS` - exact alignment for discharge
- `light_lock = 1.0472` - 60° LOCK, same as hex anchor
- `light_bending = 0.0472` - light falls at 1 s/s too through ΔP, same drift as matter
- `spark mass1 mass2 = (mass1+mass2)*0.0472` - two hex anchors collide = 0.5664 light
- `no_matter_no_light` - without matter, no light, no time

### What This Is Not

This is a **personal mapping of Pi/3 onto gravity**, not standard F=mg or the GR geodesic equation. It compiles as an alternative substrate where free fall is axiomatic.

Standard: Nothing -> Big Bang -> Light -> Matter
Asymmetrical: Matter was always there -> Stack -> Mass -> Light when mass collides

### Leans

- `lakefile.lean` - Lake package configuration
- `Wiggle.lean` - stick with 3 points and `N + 0.0472`
- `FreeFall.lean` - straight 1.0, geodesic 1.0472, and free-fall drift
- `MatterFirst.lean` - matter first, mass, and light
- `Chain.lean` - rational additive stack and 720-degree closure checks
- `Light.lean` - due-point spark from mass collision

All additive: `3n + n*wiggle` - breathes, doesn't explode.

### License

MIT - stack one with another.

---
*Plus one theory - life is additive. Stick one with another.*
