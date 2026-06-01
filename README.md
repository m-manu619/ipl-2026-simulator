# 🏏 IPL 2026 Simulator — Pro Engine v12.0

A **fully self-contained, single-file** interactive simulator for the Indian Premier League 2026 season. Built entirely in HTML + CSS + JavaScript — no backend, no build step, no dependencies. Open the file in any browser and it works instantly.

> 🏆 **Season Complete** — Royal Challengers Bengaluru are IPL 2026 Champions, winning the Final vs Gujarat Titans by 5 wickets at Narendra Modi Stadium.

---

## 📸 Features at a Glance

| Feature | Details |
|---|---|
| **All 70 league matches** | Full scorelines, venues, dates, wickets, overs |
| **4 playoff matches** | Q1 · Eliminator · Q2 · Final — with actual scores |
| **Live standings** | NRR calculated to 3 decimal places, ICC all-out rule applied |
| **Monte Carlo simulation** | 5 000 iterations, 53 % home-advantage model |
| **Points race chart** | SVG polyline chart of every team's cumulative points |
| **NRR impact calculator** | See how any margin shifts NRR; reverse-solver for target NRR |
| **Qualification matrix** | All 2ⁿ outcomes when ≤ 5 matches remain |
| **Team profile modal** | Head-to-head record, form, NRR, season journey |
| **Keyboard shortcuts** | 1–4 tabs, A (auto-simulate), T (theme), ? (help), Esc |
| **Swipe gestures** | Mobile swipe between tabs |
| **Dark / Light theme** | Persisted in localStorage |
| **Champion celebration** | Confetti, trophy animation, full playoff journey |
| **Copy season summary** | One-click clipboard export of the complete season |

---

## 🗂️ Project Structure

```
IPL Simulator/
└── IPL Simulator.html   ← entire app in one file (~3 900 lines)
```

Everything — HTML, CSS, JavaScript, data — lives in a single HTML file. No npm install, no server, no external CDN calls.

---

## 🚀 Getting Started

1. Clone or download this repo
2. Open `IPL Simulator.html` in any modern browser (Chrome, Firefox, Edge, Safari)
3. That's it — the season is fully loaded

```bash
git clone https://github.com/m-manu619/ipl-2026-simulator.git
cd ipl-2026-simulator
# Open IPL Simulator.html in your browser
```

---

## 📊 Final League Standings (after 70 matches)

| # | Team | P | W | L | NR | Pts | NRR |
|---|------|---|---|---|----|-----|-----|
| 1 | Royal Challengers Bengaluru | 14 | 9 | 5 | 0 | 18 | +0.78x |
| 2 | Gujarat Titans | 14 | 9 | 5 | 0 | 18 | +0.69x |
| 3 | Sunrisers Hyderabad | 14 | 9 | 5 | 0 | 18 | +0.52x |
| 4 | Rajasthan Royals | 14 | 8 | 6 | 0 | 16 | +0.19x |
| 5 | Punjab Kings | 14 | 7 | 6 | 1 | 15 | — |
| 6 | Delhi Capitals | 14 | 7 | 7 | 0 | 14 | — |
| 7 | Kolkata Knight Riders | 14 | 6 | 7 | 1 | 13 | — |
| 8 | Chennai Super Kings | 14 | 6 | 8 | 0 | 12 | — |
| 9 | Mumbai Indians | 14 | 4 | 10 | 0 | 8 | — |
| 10 | Lucknow Super Giants | 14 | 4 | 10 | 0 | 8 | — |

---

## 🏆 Playoff Results

| Round | Date | Venue | Result |
|-------|------|-------|--------|
| **Qualifier 1** | 26 May | Ahmedabad | RCB 254/5 beat GT 162 by **92 runs** |
| **Eliminator** | 27 May | Eden Gardens | RR 243/8 beat SRH 196 by **47 runs** |
| **Qualifier 2** | 29 May | Chennai | GT 219/3 beat RR 214/6 by **7 wickets** |
| **🏆 Final** | 31 May | Narendra Modi Stadium | RCB 161/5 beat GT 155/8 by **5 wickets** |

---

## 🧮 NRR Calculation

The simulator implements the **ICC Net Run Rate formula** with the all-out rule:

```
NRR = (Runs For / (Balls Faced / 6)) − (Runs Against / (Balls Bowled / 6))
```

**All-out rule:** When a team is dismissed before completing their 20 overs, the full **120-ball** allocation is used in the denominator (not the actual balls faced), matching the official ICC method.

---

## ⚙️ Technical Details

### Architecture
- **Zero dependencies** — pure HTML5 + CSS3 + vanilla JavaScript (ES2020)
- **localStorage persistence** — predictions, playoff picks, and theme saved automatically
- **No build step** — edit and refresh; the file is production-ready as-is

### Key functions

| Function | Purpose |
|---|---|
| `getStandings(overridePreds?)` | Computes live standings from `baseStats` + match results; accepts optional prediction override for Monte Carlo |
| `runMonteCarlo(n = 5000)` | Simulates `n` seasons with 53 % home-advantage, returns per-team playoff probability |
| `renderPlayoffPulse()` | Updates the 4-card insight strip on the Standings tab |
| `renderSeasonStats()` | Season records: highest innings, biggest margin, 200+ scores, total runs |
| `renderPlayoffRecords()` | Shows actual Q1/Eliminator/Q2/Final scorecards in the Analysis tab |
| `renderPointsChart()` | SVG polyline chart of cumulative points per team across all matchdays |
| `renderReverseNrr()` | Binary-search solver: "what margin do I need to reach target NRR?" |
| `openTeamProfile(id)` | Team modal with season stats, form, NRR, and journey |
| `launchConfetti()` | CSS-animated confetti burst for champion celebration |
| `champJourneySteps(id)` | Builds the playoff journey cards for any team in the champion panel |

### Data format
Each match entry in the `matches` array:
```js
{
  n: 67,               // match number
  date: "22 May",
  venue: "Hyderabad",
  home: "SRH",
  away: "RCB",
  done: true,
  hw: 255,             // home team runs
  hw_w: 4,             // home team wickets lost
  hb: 120,             // home team balls (120 if all overs used, else actual)
  aw: 200,             // away team runs
  aw_w: 4,             // away team wickets lost
  ab: 120,             // away team balls (120 for ICC all-out rule)
  winner: "SRH"
}
```

### Storage keys
```js
ipl_sim_predictions_v11   // match outcome predictions
ipl_sim_playoffs_v11      // Q1 / Eliminator / Q2 / Final picks
ipl_sim_theme_v11         // "dark" | "light"
```

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `1` | Fixtures tab |
| `2` | Standings tab |
| `3` | Analysis tab |
| `4` | Finals tab |
| `A` | Auto-simulate all remaining matches |
| `T` | Toggle dark / light theme |
| `?` | Show shortcuts overlay |
| `Esc` | Close modal / overlay |

---

## 📱 Mobile Support

- Responsive layout down to 360 px wide
- Swipe left/right between the four tabs
- Touch-friendly match cards and team buttons

---

## 🔧 Customising / Extending

### Add a new season
1. Update `baseStats` with each team's starting stats
2. Replace the `matches` array with the new fixture list (all `done: false` initially)
3. Update `playoffMatches` once playoffs are played
4. Bump `STORAGE` key versions to clear stale localStorage

### Add real player data
The simulator works at team level. To add batting/bowling stats, extend each match object with a `players` array and create a new `renderPlayerStats()` function following the pattern of `renderFormGuideAll()`.

### Change the Monte Carlo model
Edit `runMonteCarlo()` — adjust the `0.53` home-advantage constant, the score distribution parameters, or the No-Result probability (`0.025`).

---

## 🤝 Contributing

Pull requests are welcome! Good first contributions:
- Add historical IPL seasons (2022, 2023, 2024)
- Add player-level batting / bowling stat tracking
- Add a share-as-image feature (html2canvas)
- Improve the points-race chart with interactive tooltips

---

## 📄 License

MIT — free to use, modify, and distribute.

---

*Built with ❤️ for IPL 2026. All match data is real — results sourced from official scorecards.*
