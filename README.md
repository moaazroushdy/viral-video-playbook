# The Viral Video Playbook

One self-contained page on how viral video actually works: the rules six of the biggest creator channels share, the six systems behind the 2026 Shorts algorithm, and the frame-by-frame rules we measured ourselves on real films.

**Live page:** https://moaazroushdy.github.io/viral-video-playbook/

## What is inside

- **Part I, the channels.** Six creator playbooks with their numbers, marked as their claims, not ours.
- **Part II, the machine.** The 2026 Shorts system as three gates and six modules, with live simulators you can drive.
- **Part III, what we measured.** Six rules from counting frames on ten films, plus three Arabic live-action shorts and one English talking head, with the source videos and view counts named.
- **The checklist.** Ten questions to run against a film before it goes out.
- **The line.** What the audience called out as dishonest, and the tactics that follow from it.

## How to read it

Two badges separate the two kinds of claim: `THEIR PLAYBOOK` marks material from the creator teardown decks (their claims, not independently verified), `MEASURED HERE` marks our own counts, each with the video it came from.

## Notes

- One HTML file. No fonts, scripts, images or trackers loaded from anywhere; it works offline.
- View counts in the table were read from YouTube on 11 December 2026 and drift daily. The video id is the permanent part.
- No private analytics appear anywhere on the page.

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill Climbing — every stage + final whole

Core: [skills/bounded-hill-climbing/SKILL.md](skills/bounded-hill-climbing/SKILL.md). This repo uses bounded
candidate tournaments at every meaningful stage and again on the final whole:
diverse candidates → frozen objective + hard gates → cheap screening → diverse
beam/Pareto → one-lever refinement → keep only measured improvement above noise →
ledger → final-whole climb. Micro budget = 3 candidates/beam 2/1+1 rounds.
Standard = 5–8 screened to beam 3, max 2 refinement rounds/stage + max 3 final
rounds. Deep only by explicit owner order. Stop on target, 2 no-keep rounds,
marginal gain/noise, evaluator disagreement, or cap — never very long loops.

- **Domain:** video
- **Stage map:** Stage 0 Viral Front Gate → idea → packaging → hook/script → visual → voice → edit → final whole → publish/measure
- **Every existing skill** carries a skill-specific Bounded Hill-Climb Contract.
- **Ledger:** `docs/hill-climb-ledger.md`.

**Stage 0 Viral Front Gate is mandatory before script/render:** seed viewer/persona,
demand evidence, one promise, packaging candidates, presentation/process opening,
hook, retention architecture, share/save/comment triggers, emotion arc, and
calibrated score/gate. No production before pass or logged owner override.
