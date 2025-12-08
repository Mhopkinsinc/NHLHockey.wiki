# NHL Hockey - Master Animation Reference

## Frame Definitions (SPF = Sprite Frame)

These define the starting frame index for each animation type in Sprites.anim.
Frame indices are 1-based in the source (subtract 1 for 0-based).

| Animation | Start Frame | Frame Count | Description |
|-----------|-------------|-------------|-------------|
| SPFskatewp | 1 | 40 | Skating with puck (8 dirs × 5 frames) |
| SPFskate | 41 | 40 | Skating without puck (8 dirs × 5 frames) |
| SPFturnl | 81 | 8 | Turn left (8 directions) |
| SPFturnr | 89 | 8 | Turn right (8 directions) |
| SPFswing | 97 | 48 | Stick swing/shot |
| SPFstop | 145 | 16 | Stop/brake |
| SPFskateb | 161 | 24 | Skating backwards |
| SPFcelebrate | 185 | 16 | Celebration (8 dirs × 2 frames) |
| SPFpump | 201 | 16 | Fist pump (8 dirs × 2 frames) |
| SPFcup | 217 | 8 | Stanley Cup raise (8 directions) |
| SPFhipl | 225 | 8 | Hip check left |
| SPFhipr | 233 | 8 | Hip check right |
| SPFshoulderl | 241 | 8 | Shoulder check left |
| SPFshoulderr | 249 | 8 | Shoulder check right |
| SPFsweep | 257 | 16 | Poke check/sweep |
| SPFfallback | 273 | 32 | Fall backward (8 dirs × 4 frames) |
| SPFfallfwd | 305 | 32 | Fall forward (8 dirs × 4 frames) |
| SPFduck | 337 | 8 | Duck/crouch (8 directions) |
| SPFHold | 345 | 8 | Hold position |
| SPFgloves | 353 | 1 | Gloves (single frame) |
| SPFfight | 354 | 17 | Fighting frames |
| SPFPen | 371 | 7 | Penalty box animations |
| SPFarrow | 378 | 6 | Arrow indicator |
| SPFpad | 384 | 3 | Goalie pad |
| SPFpuck | 387 | 11 | Puck animations |
| SPFgoal | 398 | 2 | Goal indicator |
| SPFGoalie | 400 | 112 | Goalie animations (80 + 32) |
| SPFLogos | 512 | 24 | Team logos |
| SPFSiren | 536 | 14 | Goal siren animation |

**Total: 549 frames**

---

## Animation Sequences (SPA = Sprite Animation)

These define how frames are played back with timing. Each animation has 8 directions (0-7).

### Goalie Animations

| Animation | Description | Frames Used |
|-----------|-------------|-------------|
| SPAgready | Goalie ready stance | SPFGoalie + dir×3 |
| SPAgglover | Glove save right | SPFGoalie+1 + dir×3 |
| SPAgglovel | Glove save left | SPFGoalie+2 + dir×3 |
| SPAgstickr | Stick save right | SPFGoalie+64 + dir×2 |
| SPAgstickl | Stick save left | SPFGoalie+65 + dir×2 |
| SPAgstackr | Stack pads right | SPFGoalie+40 + dir×2 |
| SPAgstackl | Stack pads left | SPFGoalie+52 + dir×2 |
| SPAgswing | Goalie pass/clear | SPFGoalie+24 + dir×2 |
| SPAgskate | Goalie skating | SPFGoalie+80 + dir×4 |

### Player Skating

| Animation | Description | Frames Used |
|-----------|-------------|-------------|
| SPAglide | Gliding (stick down) | SPFskatewp + dir×5 (single frame) |
| SPAskatewp | Skating with puck | SPFskatewp + dir×5 (5 frame cycle) |
| SPAskate | Skating without puck | SPFskate + dir×5 (5 frame cycle) |
| SPAturnl | Turn left | SPFturnl + dir |
| SPAturnr | Turn right | SPFturnr + dir |
| SPAstop | Stop/brake | SPFstop + dir×2 |

### Player Actions

| Animation | Description | Frames Used |
|-----------|-------------|-------------|
| SPAswingf | Forehand swing | SPFswing + dir×6 |
| SPAswingb | Backhand swing | SPFswing + dir×6 |
| SPAskateb | Skate backwards | SPFskateb + dir×3 |
| SPAcelebrate | Celebration | SPFcelebrate + dir×2 |
| SPApump | Fist pump | SPFpump + dir×2 |
| SPAstanley | Carry Stanley Cup | SPFcup + dir |

### Checks & Falls

| Animation | Description | Frames Used |
|-----------|-------------|-------------|
| SPAhipl | Hip check left | SPFhipl + dir |
| SPAhipr | Hip check right | SPFhipr + dir |
| SPAshoulderl | Shoulder check left | SPFshoulderl + dir |
| SPAshoulderr | Shoulder check right | SPFshoulderr + dir |
| SPAsweep | Poke check | SPFsweep + dir×2 |
| SPAfallfwd | Fall forward | SPFfallfwd + dir×4 |
| SPAfallback | Fall backward | SPFfallback + dir×4 |

### Fighting

| Animation | Description | Frames Used |
|-----------|-------------|-------------|
| SPAfight | Drop gloves | SPFfight |
| SPAfgrab | Grab opponent | SPFfight+3 |
| SPAfheld | Being held | SPFfight+3 |
| SPAfhigh | High punch | SPFfight+3 |
| SPAflow | Low punch | SPFfight+3 |
| SPAfhith | Hit by high punch | SPFfight+14 |
| SPAfhitl | Hit by low punch | SPFfight+13 |
| SPAffall | Fall down (KO) | SPFfight+14 |

### Misc

| Animation | Description | Frames Used |
|-----------|-------------|-------------|
| SPAwallright | Jump over boards (right) | SPFpen |
| SPAwallleft | Jump over boards (left) | SPFpen |
| SPAfaceoff | Faceoff stick check | SPFsweep |
| SPAfaceoffr | Faceoff ready | SPFskatewp |
| SPApflip | Puck spinning | SPFpuck+1 |
| SPAsiren | Goal siren | SPFsiren |

---

## Direction Mapping

All 8-direction animations use this mapping:

| Direction | Index | Description |
|-----------|-------|-------------|
| North | 0 | Player facing away (back visible) |
| Northeast | 1 | Diagonal up-right |
| East | 2 | Player facing right |
| Southeast | 3 | Diagonal down-right |
| South | 4 | Player facing camera (front visible) |
| Southwest | 5 | Diagonal down-left |
| West | 6 | Player facing left |
| Northwest | 7 | Diagonal up-left |

---

## Animation Timing

Timing values in the animation data:
- Positive value = display for N ticks, then advance
- Negative value = display for |N| ticks, then loop/end
- Special: -$1000 = hold indefinitely

Example from SPAskatewp:
```
dc.w .a+1,10,.a+2,10,.a+3,10,.a+4,10,.a,-15
```
Shows frames 1,2,3,4 for 10 ticks each, then frame 0 for 15 ticks and loops.

---

## Frame Layout Summary

```
Frames 0-39:     Skating with puck (8 directions × 5 frames)
Frames 40-79:    Skating without puck (8 directions × 5 frames)
Frames 80-96:    Turns (left + right)
Frames 97-144:   Swings/shots
Frames 145-160:  Stops
Frames 161-184:  Skating backwards
Frames 185-216:  Celebrations & pumps
Frames 217-224:  Stanley Cup
Frames 225-256:  Hip/shoulder checks
Frames 257-272:  Sweeps/poke checks
Frames 273-336:  Falls (forward + backward)
Frames 337-352:  Duck/hold
Frames 353-370:  Fighting
Frames 371-377:  Penalty box
Frames 378-397:  Misc (arrow, pad, puck, goal)
Frames 398-511:  Goalie (ready, saves, skate)
Frames 512-535:  Team logos
Frames 536-549:  Siren
```
