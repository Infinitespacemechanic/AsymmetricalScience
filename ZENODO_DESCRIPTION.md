# Zenodo Description

## Asymmetrical Science - Stick Theory

Lean source for an additive, mass-first account of the Stick Theory definitions: 
`N + 0.0472`, `pi/3 = 1.0472`, `lean 0.0472`, `mass first`, and zero as closure.

The repository contains Lean 4 source files for a 3-point stick, additive breathing, 60-degree
hex lock, 720-degree closure, free fall, matter-first ordering, and light at a due point. The
mathematics uses rational constants where exact checks are required:

- `wiggle = 472 / 10000 = 0.0472`
- `pi/3 = 31416 / 30000 = 1.0472`
- `stack(n) = 3n + n * 0.0472`
- `breathing(n) = n * 0.0472`
- `free_fall_energy(n) = n * 0.0472`
- `gravity(mass) = mass + mass * 0.0472`
- `spark(mass1, mass2) = (mass1 + mass2) * 0.0472`

Lean checks in `Chain.lean` cover the 1440 half-degree positions in 720 degrees, the 120 hex
periods in 720 degrees, additive values, and the closure rule that 360 degrees does not close
while 720 degrees and 1440 degrees do. `zero as closure` remains the closure state: 360 is open,
720 is zero modulo 720, and 1440 is zero modulo 720. Terms are kept in additive form.

The source files define only the repository's own constants and checks. They keep the additive
terms and do not introduce tensor framing.

## Included files

- `lakefile.lean`: Lake package definition.
- `Wiggle.lean`: Stick, wiggle, and additive stack definitions.
- `FreeFall.lean`: Free-fall, drift, gravity, and rest definitions.
- `MatterFirst.lean`: Matter-first statements and matter-to-mass-to-light mapping.
- `Chain.lean`: Rational constants, additive stack proofs, hex counts, and closure checks.
- `Light.lean`: Matter-to-light chain and due-point spark definitions.
- `README.md`: Repository overview and chapter map.

## Keywords

1.0472, 0.0472, 60-degree lock, 720-degree closure, additive stack, mass first, free fall,
hex anchor, Lean 4, Stick Theory
