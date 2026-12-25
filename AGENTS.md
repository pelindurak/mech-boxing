# Agent instructions: Mech Boxing

Read BRIEF.md, HACKATHON.md and PICO-DEV.md first.

## Stack
- Unity 6 LTS (6000.0 or later, needed for Unity MCP), C#, URP, Android build target.
- PICO Unity SDK. Two official options: the PICO Unity Integration SDK (https://github.com/Pico-Developer/PICO-Unity-Integration-SDK) and the PICO Unity OpenXR SDK (https://github.com/Pico-Developer/PICO-Unity-OpenXR-SDK). Read both release notes and the official docs, pick the one that documents PICO OS 6 and emulator support, record why, and pin the version.
- `pico-cli project configure --platform unity` adds the agent skills. For Unity MCP, add the package `com.unity.ai.assistant`.

## Check first (all unverified)
1. An empty Unity APK installs and runs on the emulator, including which CPU architecture and graphics API it needs.
2. Webcam hand tracking data reaches Unity.
3. Punch test from BRIEF.md. Report numbers to Pelin and wait before building the game.

## Architecture
- `Input/`: hand and head poses behind one interface, with a recorded-input and a keyboard/mouse implementation for testing.
- `Combat/`: punch detection (hand velocity toward the opponent, with a re-arm distance), block, lean (head offset), damage. Pure C# where possible, with EditMode tests.
- `Opponent/`: a simple state machine: idle, wind-up, strike, recover, hurt.
- `Cockpit/`: faults, lever and breaker interactions.
- `Flow/`: onboarding, fight, result.

## Build order
1. The three checks above.
2. Greybox cockpit, your arms, one opponent attack, block.
3. Jab, hook, lean, health.
4. Jammed-arm repair while guarding.
5. Other attacks, second fault, onboarding.
6. Art, sound, effects. Then video capture.

## Rules
- Verify PICO APIs in the docs before using them.
- Never punish the player for lost tracking: pause the opponent and show it.
- Keep it light: few materials, baked lighting, pooled effects.
- Small commits. New repository created during the submission period.
- Log AI tools and models in AI_USAGE.md and assets with licences in CREDITS.md.
- Say what you have not tested.
