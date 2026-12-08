# Interception Chain

A single-file browser game about defending a point asset against UAV swarm raids —
and, at the same time, a working port of a research model. Every detection roll, every
interceptor shot and every reload in this game is resolved by the same stage equations
as the companion preprint, so the numbers you produce by playing are the numbers the
paper reports.

Open `index.html` in any modern browser. No build step, no dependencies, no server.

![screenshot](screenshot.png)

## The idea

A point-defense engagement is a **series system**: Find → Fix → Track → Target →
Engage → Assess. If any stage fails, the interception fails — no matter how good the
other stages are. The game makes you feel that structure directly:

- you cannot even *see* an aircraft until the radar finds it (detection probability
  falls off with the fourth power of range, and low-altitude targets hide in clutter);
- a contact has to hold a track window before you may engage it;
- each interceptor occupies a launch resource for its reload time, and the stock is
  finite — every wasted shot is gone;
- the single-shot kill probability follows a range-dependent curve. Firing at the edge
  of the envelope feels safe and wastes your ammunition.

## How to play

**Defense setup (left panel):** pick the number of interception resources (1/2/4/8),
the interceptor stock (12–48), the reload time, and the allocation policy:

- **Manual** — you are the fire-control officer. Click a *tracked* target to fire at
  it. Try to hold fire until the target is deep inside the envelope.
- **Unconstrained** — the battery fires at any tracked target in range, as soon as a
  resource is free.
- **Range-gated** — the battery only fires when the current single-shot kill
  probability is at least 0.5.

**Raid presets:** a single loitering munition, a single high-RCS TB2-class aircraft,
a saturation raid of ten straight-in attackers, or a coordinated raid
(2 scouts + 2 decoys + 5 attackers + 1 jammer). For the coordinated raid, the C slider
sets the attackers' internal communication reliability — the scouts discover the
defense and share it, and decoys deliberately soak up your interceptors while the
attack group detours around your envelope.

**The 200× experiment:** hit `RUN 200×` and the game plays out the current
configuration two hundred times headlessly and reports the mean interception rate
with a 95% confidence interval, next to the corresponding value from the paper.
The fun part: with an automatic policy you can reproduce the paper's tables in
seconds. For example, saturation raid, 4 resources, 24 interceptors, 15 s reload:

| policy | this game (200 runs) | paper |
|---|---|---|
| unconstrained | ~55% | 56.4% |
| range-gated | ~98% | 98.5% |

Channels help, channels hurt — it depends entirely on how you use them.

## Model notes

- The scenario is synthetic; all parameter magnitudes are open-textbook values and
  do not describe any specific fielded system.
- The two single-ship presets run the paper's legacy setup: one battery-wide reload
  clock and at most four engagements per raid.
- Runs are not seeded, so two batches will differ by a point or two — the confidence
  interval is the honest way to compare them.
- The standalone jammer in the coordinated raid stands off along the detour route and
  stays outside its own effective radius, so it never actually suppresses the radar —
  a faithful reproduction of the original model, decoys do the real work.

## Repository layout

```
index.html          the game (all of it)
paper/              preprint PDF
screenshot.png      the image above
```

## Citation

If you use this in teaching or research, cite the companion preprint:
*An F2T2EA Series-Reliability Framework for Evaluating Point-Defense Interception
Effectiveness against UAV Swarms*, DOI [10.5281/zenodo.24961365](https://doi.org/10.5281/zenodo.24961365)
([Zenodo record](https://zenodo.org/records/24961365)).


## License

MIT — see `LICENSE`.
