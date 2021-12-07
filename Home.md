# *DPS Formulas*

## *Dungeon/FreePlay*

Taken from https://www.reddit.com/r/lostidols/comments/m8bquf/dps_needed_dungeon_and_freeplay/

### Presumably Most Accurate

```
DPS Needed = 1.56^(x*y+z)*(53*1.9) where x=1, z=0, y=area
```

"x is for difficulty multiplier (t6 event are usually a three while fp and dungeons are a one) and z is the offset (most objectives are a 10 but it varies. If using Oona then take her area reduction off the area you input"

### Simpler

```
DPS eFactor = Approximate_Area * Difficulty_Multiplier / 5.18
```

"Approximation Area reached * Difficulty multiplier = DPS e Factor * 5,18

Assuming your multiplier is 1:

If you have a DPS of e400, you can reach area 400*5.18 = 2072 area

Or if you want to reach area 1500, you need a DPS of 1500/5,18 = around e290

For the math geeks out there, the 5,18 factor comes from the formula simplification when you apply LOG10 on both sides of the equation. You get eventually a factor of 1 / log10(1,56) which equals 5,178"
