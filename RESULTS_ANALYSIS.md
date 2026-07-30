# 2021 Fantasy Football — Preseason Rankings vs. Actual Finish

This document analyzes the data in this repository and compares it against how
players and teams **actually finished the 2021 NFL season**.

## What this repo actually contains

Everything in the repo is **preseason** material — projections and rankings
built to prepare for the 2021 draft. There is no end-of-season "actuals" file,
so the comparison below is drawn against the real 2021 fantasy results.

| Source | Files | What it is |
|--------|-------|------------|
| **FantasyPros (FP)** | `FP/analysis/*.csv`, `FP/rankings/Aug_15.csv`, `Aug_24.csv` | Preseason Expert Consensus Rankings (ECR), split by position, with Tier / Strength-of-Schedule / Bye / ECR-vs-ADP |
| **DraftSharks (DS)** | `DS/full_ppr.csv`, `half_ppr.csv`, `standard_ppr.csv` | Preseason projected point totals + ADP for Standard / Half / Full PPR |
| **Personal** | `DS/Yash_Rankings.xlsx` | Personal re-rank workbook (no readable sheet data in the file) |
| **In-season** | `Weekly Rankings/` | Half-PPR FLEX weekly rankings, **Weeks 2–11 only** (season stops at Wk 11) |
| **Notebooks** | `Draft Shark.ipynb`, `ESPN Stats.ipynb`, `Fantasy Pros.ipynb` | ETL/cleanup scripts that produced the CSVs above |

The FP consensus is the cleanest ranking to grade, so the position tables below
use the FP overall rank (`RK`) and derived positional rank as the "preseason"
column. Actual columns reflect final 2021 fantasy production (Half-PPR framing).

---

## The headline: where the preseason board was most wrong

Fantasy 2021 was defined by a handful of league-winning values that the
consensus (this repo included) buried, and a cluster of top-of-the-board picks
that were wiped out by injury or circumstance.

### 🏆 Biggest steals (ranked far too low)

| Player | Pos | Preseason (FP) | Actual 2021 finish | Miss |
|--------|-----|----------------|--------------------|------|
| **Cooper Kupp** | WR | WR19 / #45 overall | **WR1** — Triple Crown (145-1947-16) | ~+18 WR spots; league-winner |
| **Ja'Marr Chase** | WR | WR28 / #70 | **WR5** (rookie, 1,455 yds, 13 TD) | ~+23 WR spots |
| **Deebo Samuel** | WR | WR35 / #88 | **top-5 WR** (WR/RB hybrid, 1,405 yds + 8 rush TD) | ~+30 WR spots |
| **Jonathan Taylor** | RB | RB9 / #12 | **RB1 & overall #1** (2,171 total yds, 20 TD) | consensus RB1 by a mile |
| **James Conner** | RB | outside top-30 RB / late ADP | **RB4-ish** (18 TD) | undrafted-tier → elite |
| **Leonard Fournette** | RB | outside top-30 RB | **top-6 RB** ("Lombardi Lenny") | waiver-tier → RB1 |
| **Mark Andrews** | TE | TE4 / #54 | **TE1** (107-1361-9) | best TE in football |
| **Cordarrelle Patterson** | RB/WR | unranked tier | **top-12 RB** (18 total TD) | pure waiver gold |
| **Amon-Ra St. Brown** | WR | unranked tier | **top-12 WR** down the stretch | late-season league-winner |
| **Dalton Schultz** | TE | unranked in TE list | **top-4 TE** | free TE1 production |

### 💥 Biggest busts (ranked far too high)

| Player | Pos | Preseason (FP) | What happened |
|--------|-----|----------------|---------------|
| **Christian McCaffrey** | RB | **RB1 / #1 overall** | Hamstring/ankle — played only **7 games** |
| **Calvin Ridley** | WR | WR4 / #15 | Stepped away for mental health — **5 games** |
| **DeAndre Hopkins** | WR | WR5 / #16 | Knee/hamstring — ~10 games, career-low |
| **J.K. Dobbins** | RB | RB15 / #30 | **Torn ACL in preseason — missed the entire year** |
| **Chris Carson** | RB | RB16 / #31 | Neck injury — done after 4 games |
| **Clyde Edwards-Helaire** | RB | RB14 / #25 | Injuries + committee — quiet bust |
| **Darren Waller** | TE | TE2 / #24 | Injuries — well short of expectation |
| **Saquon Barkley** | RB | RB7 / #8 | Post-ACL, disappointing (~RB20) |
| **Robert Woods** | WR | WR14 / #36 | Torn ACL midseason (opened the door for Kupp) |
| **Allen Robinson** | WR | WR10 / #26 | Bears QB carousel — total bust |
| **Julio Jones** | WR | WR17 / #43 | Hamstring, faded in Tennessee |
| **Russell Wilson** | QB | QB6 / #66 | Finger surgery — missed 3 games, down year |

---

## Position-by-position grade

### Quarterback

The repo's top of the QB board largely held, and its **relative** ordering aged well.

| Preseason FP QB rank | Player | Actual 2021 QB finish | Verdict |
|---|---|---|---|
| QB1 | Patrick Mahomes | QB4 | ✅ solid |
| QB2 | Josh Allen | **QB1** | ✅ nailed |
| QB3 | Kyler Murray | QB7 (missed 3 gm) | ✅ good per-game |
| QB4 | Lamar Jackson | ~QB14 (injured late) | ⚠️ hurt |
| QB5 | Dak Prescott | QB7 | ✅ |
| QB6 | Russell Wilson | ~QB18 | ❌ bust |
| QB7 | Aaron Rodgers | QB6 (NFL MVP) | ✅ |
| QB8 | Justin Herbert | **QB2** | ✅ great value |
| — | Tom Brady (QB10 pre) | **QB3** | ✅ value |
| — | Jalen Hurts (QB12 pre) | QB9-10 (rushing) | ✅ value |
| — | Joe Burrow (QB13 pre) | QB9 | ✅ value |

**Grade: B+.** Allen/Herbert/Brady were correctly valued relative to ADP, and
the only real miss at the top was Russell Wilson.

### Running Back

The single messiest position. The preseason elite tier was gutted by injury
(McCaffrey, Dobbins, Carson), while the actual RB1 overall (Jonathan Taylor)
and multiple every-week starters (Conner, Fournette, Patterson, Mitchell) came
from the mid-to-late rounds or the waiver wire.

- **Hits:** Taylor (RB9→RB1), Ekeler (RB10→top-3), Mixon (RB12→top-4),
  Najee Harris (RB13→top-3), Nick Chubb (RB8→top-6), Antonio Gibson
  (RB11→RB10-12). The board was directionally right that this group was startable.
- **Misses:** McCaffrey (RB1), Dobbins (torn ACL), Carson, CEH, Saquon,
  Miles Sanders (0 rushing TDs).

**Grade: C.** Great on the mid-tier RBs it liked, but the top of the board and
the biggest league-winners were badly mispriced — mostly unavoidable injury luck.

### Wide Receiver

Where championships were won and lost. The three biggest league-winning WRs of
2021 — **Kupp, Chase, Deebo** — were all ranked outside the WR18 range here,
while the expensive early-round WRs (Ridley, Hopkins, A-Rob, Woods, Julio) were
a minefield.

- **Nailed:** Davante Adams (WR1→WR2), Justin Jefferson (WR8→WR3),
  Tyreek Hill, Stefon Diggs, Keenan Allen, CeeDee Lamb, Mike Evans, Diontae Johnson.
- **Missed low (steals):** Kupp, Chase, Deebo, plus late risers Hunter Renfrow,
  Jaylen Waddle, Amon-Ra St. Brown.
- **Missed high (busts):** Ridley, Hopkins, Allen Robinson, Robert Woods,
  Julio Jones, Kenny Golladay, Chase Claypool, Antonio Brown, Will Fuller.

**Grade: C+.** Strong on the safe veterans, but it whiffed on essentially every
season-defining breakout and over-trusted the fragile early-round WRs.

### Tight End

- **Kelce** (TE1→TE2) and **Kittle** (TE3→TE3) were priced correctly.
- **Mark Andrews** (TE4/#54) was the steal of the position — he finished TE1.
- **Kyle Pitts** (TE6/#56) hit ~1,000 yards as a rookie — good value.
- **Waller** (TE2) was the main bust; **Tonyan** (torn ACL) and **Logan Thomas**
  (injured) also missed. **Dalton Schultz** was a free top-4 TE the board ignored.

**Grade: B.** The consensus correctly identified the Kelce/Andrews/Kittle/Pitts
core; the only expensive miss was Waller.

### Defense / Special Teams

The repo's top DST tier was **Rams, Steelers, Ravens, Washington, 49ers, Bucs,
Colts, Patriots, Bills**.

- **Nailed as sleepers:** Bills (DST9 here → elite), Patriots (DST8 → elite),
  Colts (DST7 → top-5). Streaming these late worked.
- **The big miss:** The **Dallas Cowboys** were the **#1 fantasy DST** (Trevon
  Diggs' 11 INTs, Micah Parsons) and were **not** in the repo's ranked DST tier.
- **Faded:** Steelers, Ravens (injuries), Washington were ranked ahead of where
  they finished.

**Grade: B–.** Good on the Bills/Patriots/Colts sleepers, but missed the #1 unit entirely.

---

## Teams: strength-of-schedule expectations vs. actual season

The FP files carry a preseason **SOS SEASON** grade per team. A few of the
narratives the board implied did not survive contact with the season:

| Team | Preseason read | Actual 2021 | 
|------|----------------|-------------|
| **LA Rams** | Playoff-caliber, top DST | **Super Bowl champions** ✅ |
| **Cincinnati** | Rebuilding (Burrow QB13, Chase WR27) | **AFC champions** — biggest surprise ❌ underrated |
| **Tennessee** | Contender, Henry RB4 | **#1 AFC seed** despite Henry missing 8+ games |
| **Green Bay** | Contender | 13-4, #1 NFC seed, Rodgers MVP ✅ |
| **Tampa Bay** | Contender | 13-4, Brady led NFL in passing ✅ |
| **Dallas** | Bounce-back | 12-5, top offense + #1 DST ✅ (DST underrated) |
| **Cleveland** | Ascending, strong roster | **Missed playoffs** — QB/health issues ❌ |
| **Baltimore** | Contender, top DST | **Collapsed** on a historic injury run ❌ |
| **Seattle** | Solid (Wilson QB6, Metcalf WR6) | **7-10**, Wilson hurt ❌ |
| **Minnesota** | Playoff hopeful | **8-9**, missed playoffs |

**Takeaway:** The biggest team-level intelligence failure was **Cincinnati** —
the board treated the Bengals as a rebuild and buried Burrow and Chase, and both
the player values and the team outcome (a Super Bowl run) blew past that.

---

## Bottom-line scorecard

| Position | Grade | One-line summary |
|----------|:-----:|------------------|
| QB | **B+** | Allen/Herbert/Brady correctly valued; only Wilson busted |
| RB | **C** | Loved the right mid-tier RBs; top of board wrecked by injury, Taylor undervalued |
| WR | **C+** | Great on veterans; missed Kupp/Chase/Deebo and over-trusted fragile early WRs |
| TE | **B** | Kelce/Andrews/Kittle/Pitts core nailed; Waller the lone expensive miss |
| DST | **B–** | Bills/Patriots/Colts sleepers hit; missed the #1 Cowboys unit |
| Teams | **C+** | Rams/GB/TB/Dallas right; badly underrated Cincinnati, overrated CLE/BAL/SEA |

**Overall, the preseason board was a good "chalk" board and a poor "edge" board.**
It ranked the safe, established producers in roughly the right order, but the
2021 season — like most fantasy seasons — was decided by the players it missed in
both directions: the league-winning late values (Kupp, Chase, Deebo, Taylor,
Andrews, Conner) and the early-round injuries/busts (McCaffrey, Ridley, Hopkins,
Dobbins, Waller). Drafting strictly to this board would have gotten a competitive
core but would have needed aggressive in-season waiver work to actually win.

---

*Analysis compares the preseason FantasyPros/DraftSharks rankings stored in this
repository against final 2021 NFL/fantasy production. Actual finishes are
end-of-season fantasy results (Half-PPR framing); positional ranks are rounded to
tier level where exact points aren't reconstructable from the repo's files.*
