<html>
<body>
<!--StartFragment--><html><head></head><body><h1>NHL Hockey - Master Animation Reference</h1>
<h2>Frame Definitions (SPF = Sprite Frame)</h2>
<p>These define the starting frame index for each animation type in Sprites.anim.
Frame indices are 1-based in the source (subtract 1 for 0-based).</p>

Animation | Start Frame | Frame Count | Description
-- | -- | -- | --
SPFskatewp | 1 | 40 | Skating with puck (8 dirs × 5 frames)
SPFskate | 41 | 40 | Skating without puck (8 dirs × 5 frames)
SPFturnl | 81 | 8 | Turn left (8 directions)
SPFturnr | 89 | 8 | Turn right (8 directions)
SPFswing | 97 | 48 | Stick swing/shot
SPFstop | 145 | 16 | Stop/brake
SPFskateb | 161 | 24 | Skating backwards
SPFcelebrate | 185 | 16 | Celebration (8 dirs × 2 frames)
SPFpump | 201 | 16 | Fist pump (8 dirs × 2 frames)
SPFcup | 217 | 8 | Stanley Cup raise (8 directions)
SPFhipl | 225 | 8 | Hip check left
SPFhipr | 233 | 8 | Hip check right
SPFshoulderl | 241 | 8 | Shoulder check left
SPFshoulderr | 249 | 8 | Shoulder check right
SPFsweep | 257 | 16 | Poke check/sweep
SPFfallback | 273 | 32 | Fall backward (8 dirs × 4 frames)
SPFfallfwd | 305 | 32 | Fall forward (8 dirs × 4 frames)
SPFduck | 337 | 8 | Duck/crouch (8 directions)
SPFHold | 345 | 8 | Hold position
SPFgloves | 353 | 1 | Gloves (single frame)
SPFfight | 354 | 17 | Fighting frames
SPFPen | 371 | 7 | Penalty box animations
SPFarrow | 378 | 6 | Arrow indicator
SPFpad | 384 | 3 | Goalie pad
SPFpuck | 387 | 11 | Puck animations
SPFgoal | 398 | 2 | Goal indicator
SPFGoalie | 400 | 112 | Goalie animations (80 + 32)
SPFLogos | 512 | 24 | Team logos
SPFSiren | 536 | 14 | Goal siren animation


<hr>
<h2>Animation Timing</h2>
<p>Timing values in the animation data:</p>
<ul>
<li>Positive value = display for N ticks, then advance</li>
<li>Negative value = display for |N| ticks, then loop/end</li>
<li>Special: -$1000 = hold indefinitely</li>
</ul>
<p>Example from SPAskatewp:</p>
<pre><code>dc.w .a+1,10,.a+2,10,.a+3,10,.a+4,10,.a,-15
</code></pre>
<p>Shows frames 1,2,3,4 for 10 ticks each, then frame 0 for 15 ticks and loops.</p>
<hr>
<h2>Frame Layout Summary</h2>
<pre><code>Frames 0-39:     Skating with puck (8 directions × 5 frames)
Frames 40-79:    Skating without puck (8 directions × 5 frames)
Frames 80-96:    Turns (left + right)
Frames 97-144:   Swings/shots
Frames 145-160:  Stops
Frames 161-184:  Skating backwards
Frames 185-216:  Celebrations &amp; pumps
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
</code></pre></body></html><!--EndFragment-->
</body>
</html>