# Godzilla 89 — Roadmap to a Full-Fledged Game

Grounded in current state (verified Dec 2026): no enemies, no player damage, no lose
condition (win = all buildings destroyed), WebAudio synth sfx only (no music), no
persistence, score = building height x10 / cars 25, radiation meter (spiral 40%,
pulse 100%), FX present (embers, smoke, debris, shake), mobile touch + keyboard.

## Phase 1 — Core loop: give the game tension (biggest gap first)
1. **Military response + Godzilla HP** — escalating waves: tanks → helicopters →
   fighter jets → (late) nukes. Attacks damage Godzilla; HP bar in HUD. Nothing can
   currently threaten the player — this is the single biggest fix.
2. **Lose condition + game-over screen** — HP 0 → defeat screen with run stats and
   retry. Optional second fail state: radiation meltdown at 100%+ overcharge.
3. **Destruction-driven escalation** — the more you destroy, the faster/stronger the
   military responds. Creates the risk/reward curve: ramp harder vs. survive longer.
4. **Objectives instead of "flatten everything"** — district goals (blackout the
   power grid, topple the landmark, wipe the military base) leading to a final
   "city falls" win. Gives a 10-minute session pacing and variety.
5. **Rage mode** — below 30% HP: red eyes, +damage, faster regen drain. Turns the
   death spiral into a comeback mechanic.

## Phase 2 — Combat & move depth
6. **Chargeable atomic breath** — hold to charge, release for scaled damage/length.
7. **Ground-pound stomp** — jump-slam shockwave that stuns/destroys military in radius.
8. **Beam-environment interactions** — breath ignites gas leaks → chain explosions;
   spiral ray pierces a whole line of buildings.
9. **Tactical use of moves vs. military** — tail whips swat helicopters/missiles,
   leap dodges jet strafes (with visible attack warnings). Makes E/Q/R/T tactical,
   not just damage buttons.
10. **Radiation spend-for-power** — at 100% radiation, unlock a short sustained
    flight or an overcharged beam (Final Wars style), at the cost of the meter.

## Phase 3 — Reactive world
11. **Landmarks** — Tokyo-Tower-style structure + named skyscrapers with big HP
    pools and cinematic collapses; bonus score.
12. **Trains & highways** — elevated loop line + ground traffic; run them over for
    combo chains.
13. **Blackout system** — destroying power plants dims district windows progressively
    (window textures are already procedural — light them off).
14. **Fire spread** — burning buildings ignite neighbors; fires light the night city.
15. **Waterfront** — bay edge with ships to destroy; wading with wake/spray.

## Phase 4 — Feel & presentation
16. **Roar set** — layered roar variations (walk/angry/charging/victory), pitched by
    radiation level. sfxRoar exists — expand it.
17. **Procedural battle music** — WebAudio loop matching the existing synth approach;
    layers add as escalation rises.
18. **Slow-mo / hit-stop** — on landmark collapses, pulse fire, kill streaks.
19. **Haptics** — navigator.vibrate on impacts and destruction (mobile).
20. **Radiation atmosphere** — city tints Cherenkov blue as meter fills; Geiger
    click rate scales with radiation.

## Phase 5 — Meta & retention
21. **localStorage persistence** — best score, best destruction %, unlocks.
22. **Unlockable forms** — BioGoji default; Shin / GMK / SpaceGoji via milestones
    (fan game; fits the movie-research design approach).
23. **Achievements** — e.g. "Tail-Only Ten", "Spiral Surgeon" (5 buildings one
    spiral), "No Helicopter Left".
24. **End-of-run stats + grade** — buildings, cars, military killed, time → S/A/B/C.

## Phase 6 — Boss content (the full-fledged payoff)
25. **Biollante boss** — the '89 identity: vines, sap pools, spore clouds, phases.
26. **King Ghidorah '91 boss** — three heads to target separately, lightning, flight.
27. **New game+ city** — after Tokyo falls, a new map (different layout, daytime).

## Prerequisite (do alongside Phase 1–2)
**Mobile performance pass** — instanced meshes for buildings/cars/debris, object
pooling, LOD. Fire + military + particles will tank framerate on phones without it;
frame rate IS the quality ceiling on mobile.
