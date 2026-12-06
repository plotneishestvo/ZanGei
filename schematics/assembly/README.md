# Prototype assembly access

The [solder-access CSV](Solder_Access_Review.csv) retains 164 recorded opposite-face PTH/courtyard interactions, by reference and pad coordinate. These are geometric warning candidates, not proof of physical collisions or a fresh audit of the current board. Compare each entry with the current PCB and the actual selected part before assembly. A component's courtyard is not an exact body solid.

For the first-build sequence, placement maps and physical workarounds, use the [v0.1 assembly guide](../../assembly/v0.1/README.md). Read references and polarity from the native design where crowded silkscreen obscures them. Plated-through barrels connect both pad rings; solder from an accessible face with proper wetting and hole fill rather than routinely heating both faces.
