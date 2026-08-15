# Pandemic Command

**A desktop strategy game where you play WHO Director-General and stop a global pandemic. Built in pure Python (Tkinter) — no installs needed.**

You take charge of the world's response to a new virus. Set global health policy, fund the science, manage a limited budget, and watch the outbreak spread across a live world map — all while keeping your approval rating high enough to keep your job. Move too slowly and the virus wins; overspend and your agency goes broke. Save humanity *and* your career.

![Pandemic Command gameplay](screenshots/gameplay.png)

## How to run

You only need Python 3 (which ships with Tkinter on Windows and macOS):

```bash
python pandemic_command.py
```

No `pip install`, no dependencies, no setup. Everything — including the world map — is embedded in the single file.

> On some Linux distributions Tkinter is a separate package: `sudo apt install python3-tk`.

## How to play

Each turn is one week. Use the policy buttons to respond, then click **Advance Week** to see what happens.

- **Lockdown, Masks, Travel Bans, Testing & Tracing** — non-pharmaceutical measures that slow transmission (but cost you economy and approval).
- **Fund Vaccine R&D** — start research; it takes several weeks to finish, then rolls out and ends the pandemic if you can hold the line.
- **Build Hospitals** — raise treatment capacity so overwhelmed hospitals stop driving up the death rate.
- **PR Campaign** — spend to recover approval and public trust.
- **Quarantine Hotspot** — clamp down on the worst-hit region.
- **Request Funding** — take an emergency loan for fast cash, but it comes with escalating approval costs and interest-bearing debt (and lenders eventually cut you off).

You **win** by driving active infections down to near-zero, and **lose** if your approval hits 0% (you're fired), if deaths spiral out of control, or if a year passes with the virus still raging. The outbreak's origin is randomized every game.

## What this project demonstrates

- **Python fundamentals** — clean class-based design, state management, and an event loop, all in the standard library.
- **Epidemic modeling** — a discrete **SIR (Susceptible–Infected–Recovered)** model across six world regions, with inter-region travel seeding, R₀/case-fatality dynamics, and hospital-capacity overload feedback.
- **Data visualization** — a live infection map where each continent is tinted from amber to deep red in proportion to its infection rate, plus real-time meters for approval, economy, and public trust.
- **GUI development** — a custom dark-themed Tkinter interface with a canvas-rendered world map, stacked image overlays for the heat coloring, and modal dialogs.
- **Zero-dependency packaging** — the world map is processed and base64-embedded directly in the source, so the game runs anywhere Python does with nothing to install.

## Under the hood

The simulation runs a per-region SIR update each week:

```
new infections = β · S · I / N   (β = R₀ · γ), plus imported cases from other regions
removed        = γ · I
deaths         = removed · CFR · overload_factor
```

Policies scale the transmission multiplier, hospital overload raises the effective death rate, and a small event system injects mutations, super-spreader events, misinformation, funding summits, and treatment breakthroughs to keep each playthrough different.

## Author

**Ditlum Bajrami**

---

*Team and country names refer to real regions, but all epidemiological figures are simulated for gameplay — this is an educational strategy game, not a forecasting tool.*
