# Mech Boxing: project brief

Track: Unity. Platform: PICO OS 6, tested on the PICO Emulator. "Mech Boxing" is a working title.

Lines marked (proposed) are starting values suggested by Claude, not decisions by Pelin. Tune them in testing.

## One line
You sit in a mech's cockpit and box other mechs: your punches drive its huge arms, and damage breaks things inside the cockpit that you fix by hand while still guarding.

## Hook
The body is the game. When an arm jams, one hand pulls the reset lever while the other holds your guard alone. Mech boxing games exist (MECH LEAGUE Boxing, Underdogs on Quest); mid-fight cockpit repair is what sets this one apart, so build it early and show it early.

## Why a headset
The other mech towers over you, and the cockpit is within arm's reach.

## The one path to build and film
1. Power up the cockpit (teaches your hands).
2. The opponent appears, looming.
3. Read its wind-up, block or lean, then jab or hook.
4. A hit breaks something beside you. Fix it while guarding one-handed.
5. Land the knockout, then see a short result.

## Must have (smallest demo)
- One arena, one opponent, seated play.
- Jab, hook, block, lean.
- 3 clearly signalled opponent attacks.
- 2 cockpit faults: a jammed arm (pull a reset lever); (proposed) a tripped power breaker (flip it back up).
- Health for both mechs, win, loss, restart.
- Onboarding inside the cockpit, no text walls.

## Feel (proposed)
- Opponent wind-up of at least 0.9 s, with light and sound, to forgive tracking delay.
- The mech arm follows your hand with a little weight, then snaps on impact.
- Fight length about 90 seconds.
- No locomotion and no camera shake, to avoid discomfort.
- Readable HUD on cockpit instruments, not floating menus.

## Not doing
Multiplayer, upgrades, several opponents, story, locomotion.

## Done when
- The one path works from start to result five times in a row on the emulator.
- At least 8 of 10 deliberate punches register, with few false ones (proposed).
- A new player wins or loses without outside help.

## Biggest risk: test before anything else
Fast punches may not track through a webcam. Build a test scene that shows tracked hands and logs speed, direction and tracking loss. Try 30 jabs and 30 hooks.
- If it works: continue with hands.
- If slow, short pushes work: design around "heavy mech, deliberate punches".
- If neither works: stop and ask Pelin. Controller or mouse input loses the point of the game.

## Art and sound
Original mech design, chunky and readable, one strong colour per mech. Weight comes from sound: servo whine, metal impacts, cockpit alarms. Only assets and music with licences that allow this use.

## Demo video (under 3 minutes)
Open on the towering opponent, show the repair-while-guarding moment in the first 30 seconds, then the knockout. Show a person's real arms next to the captured emulator view, plus a simple control diagram. Do not use generated footage.
