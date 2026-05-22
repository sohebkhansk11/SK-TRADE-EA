Reading a few more sections of the reference files to understand the glassmorphism treatment precisely:

Now I have everything I need. Here is the complete **SK TRADE EA — Dashboard Prototype v2.1**.

---

# SK TRADE EA — Dashboard Prototype v2.1
### Merged: SK Stop Bot Glassmorphism + SK V8 Premium Real-time + All New Requirements

---

## ▌ DESIGN SYSTEM — Glassmorphism Token Stack

```
 LAYER DEPTH MODEL (bottom → top, each layer lighter/brighter):
 ┌─────────────────────────────────────────────────────────────┐
 │  L0  CANVAS BG      C'8,12,20'     #08 0C 14  Deep void     │
 │  L1  PANEL BG       C'14,20,36'    #0E 14 24  Dark navy     │
 │  L2  GLASS PANEL    C'20,32,58'    #14 20 3A  Blue glass    │
 │  L3  GLASS INNER    C'28,44,76'    #1C 2C 4C  Frosted edge  │
 │  L4  BORDER BASE    C'38,58,96'    #26 3A 60  Steel blue    │
 │  L5  BORDER ACCENT  C'55,115,210'  #37 73 D2  Electric blue │
 │  L6  BORDER GLOW    C'80,150,255'  #50 96 FF  Hot glow      │
 └─────────────────────────────────────────────────────────────┘

 SEMANTIC COLORS:
 ● BUY/BULL    C'48,195,255'    bright cyan-blue  ● Inline spark
 ● SELL/BEAR   C'255,75,115'    hot crimson       ● Inline spark  
 ● OK/PROFIT   C'45,215,100'    neon green
 ● WARN        C'255,190,48'    amber
 ● DANGER      C'255,100,48'    orange-red
 ● CRIT        C'255,48,48'     hard red
 ● NEUTRAL     C'140,160,200'   steel grey
 ● HEDGE       C'175,110,255'   purple
 ● TEXT        C'215,228,255'   cool white
 ● DIM         C'72,95,138'     dim blue-grey
 ● TITLE       C'255,255,255'   pure white
 ● GLOW_BUY    C'0,220,255'     neon buy
 ● GLOW_SELL   C'255,0,100'     neon sell

 FONTS:
   Primary: "Consolas"  size 9  (monospace — perfect column alignment)
   Header:  "Consolas"  size 10 (section titles)
   Accent:  "Consolas"  size 8  (dim labels, sub-rows)
   Btn:     "Consolas"  size 9  bold weight = DS_COL_TITLE

 RENDERING:   OBJ_RECTANGLE_LABEL + OBJ_LABEL + OBJ_BUTTON
              (object-based — no CCanvas, no freeze, instant update)
 ANCHOR:      CORNER_LEFT_UPPER
 CANVAS:      960 × 700 px
```

---

## ▌ GLOBAL LAYOUT — 960 × 700 px

```
┌════════════════════════════════════════════════════════════════════════════════════════════┐ ← 960px
║  SK TRADE EA  │  XAUUSD.  │  BID ●4530.80  │  ASK ●4531.14  │  SPR 34pts  │  P&L +$0.00 │ TF 15/15 ●  ║  28px header
╠══════╦══════╦═══════╦════════╦═══════╦═══════╦══════════╦══════╦══════════╣
║⚡EXEC║📐STOP║🎯LIMIT║📊MAHUB ║📈INDIC║🏛️ SMC║💡SIGNALS ║📁POS ║ ⚙️ DASH  ║  34px tab bar
╠══════╩══════╩═══════╩════════╩═══════╩═══════╩══════════╩══════╩══════════╣
║                                                                            ║
║                       CONTENT AREA  960 × 638 px                          ║  638px content
║                                                                            ║
╚════════════════════════════════════════════════════════════════════════════╝
```

**Tab widths**: 960 ÷ 9 = 106px each  
**Content Y start**: 62px (28 header + 34 tabs)  
**Glass panel pattern**: every panel = outer dark rect + inner lighter rect + top accent line (3px electric blue when active section)

---

## ▌ TAB 1 — ⚡ EXECUTE

```
╔══════════════════════════════════════════════════════════════════════════════════════════╗
║  Sub-tabs → [ MARKET ORDER ●●● ]  [ ORDER CONFIG ]                                      ║  22px sub-bar
╠════════════════════════════════════════════════════════════════════════════════════════╣

  ── Sub-tab A: MARKET ORDER ──────────────────────────────────────────────────────

  ╔═══════════════════════════════════╗  ╔═══════════════════════════════════╗
  ║  ████████  BUY MARKET  ████████   ║  ║  ████████  SELL MARKET ████████   ║  50px
  ║      ASK: ●4531.14                ║  ║      BID:  ●4530.80               ║
  ╚═══════════════════════════════════╝  ╚═══════════════════════════════════╝
  [cyan blue glow border]                [hot crimson glow border]

  ╔─ STOP LOSS ────────────────────────────────────────────────────────────────────╗
  ║  [■ ON ]  [● PRICE ○ PIPS]    Price: [ 4510.00 ][−][+]   =  20.14 pips down  ║  26px
  ╚────────────────────────────────────────────────────────────────────────────────╝
  ╔─ TAKE PROFIT 1 ─────────────────────────────────────────────────────────────────╗
  ║  [■ ON ]  [● PRICE ○ PIPS]    Price: [ 4560.00 ][−][+]   =  29.86 pips up    ║  26px
  ╚─────────────────────────────────────────────────────────────────────────────────╝
  ╔─ TAKE PROFIT 2 ─────────────────────────────────────────────────────────────────╗
  ║  [□ OFF]  [○ PRICE ● PIPS]    Pips:  [    60   ][−][+]   (disabled — greyed)  ║  26px
  ╚─────────────────────────────────────────────────────────────────────────────────╝
  ╔─ TRAILING STOP ─────────────────────────────────────────────────────────────────╗
  ║  [■ ON ]  [● FIXED PIPS ○ EMA SHADOW]   Distance: [ 20 pips ][−][+]           ║  26px
  ╚─────────────────────────────────────────────────────────────────────────────────╝

  ╔─ RISK & LOT ────────────────────────────────────────────────────────────────────╗
  ║  Mode: [● EQUITY %]  [○ FIXED LOTS]      Risk: [ 1.0 % ][−][+]                ║  26px
  ║  Calc Lots: 0.05  │  Risk $: $50.00  │  Margin Req: $88.62  │  Free: $4,911   ║  18px
  ╚─────────────────────────────────────────────────────────────────────────────────╝

  [ ════════════════  COMMIT BUY  ════════════════ ]  [ ════ COMMIT SELL ════ ]  36px

  ── Sub-tab B: ORDER CONFIG ──────────────────────────────────────────────────────
  (Persistent default settings for SL/TP/TSL saved across sessions)
  ╔─ SAVED DEFAULTS ────────────────────────────────────────────────────────────────╗
  ║  Default SL:   [ 20 pips ]  │  Default TP1: [ 30 pips ]  │  TP2: [ 60 pips ] ║
  ║  Default TSL:  [ 15 pips ]  │  TSL Mode: [● FIXED ○ EMA]                      ║
  ║  Entry Mode:   [● CONSERVATIVE ○ AGGRESSIVE]                                   ║
  ║  Auto SL from: [○ ATR ○ OB EDGE ● MANUAL]                                     ║
  ╚─────────────────────────────────────────────────────────────────────────────────╝
```

**Toggle visual spec:**
```
  [■ ON ]  = glass button: accent border C'55,115,210', bg C'28,44,76', text TITLE white
  [□ OFF]  = glass button: dim border C'38,58,96',     bg C'14,20,36', text DIM grey
  [● ○  ]  = radio pair: active = bright accent fill, inactive = dim border only
```

---

## ▌ TAB 2 — 📐 STOP ORDERS (Level Tree)

```
╔═══════════════════════════════════════════════════════════════════════════════════════╗
║  [■ BUY STOP ●●●]  [□ SELL STOP]    Max Levels (input): 10    Active: 3 pending     ║  28px top bar
╠═══════════════════════════════════════════════════════════════════════════════════════╣

╔─ GLOBAL TREE SETTINGS ─────────────────────────────────────────────────────────────────╗
║  Level Spacing:  [● PIPS ○ PRICE]  [ 20 pips ][−][+]   from anchor price             ║
║  Auto-Align ON → L(n) Entry = L(n-1) TP1 price  [■ AUTO-ALIGN ON ]                   ║
║  Anchor:  [ ASK ● ]  [ BID ]    Base: 4531.14   → L1=4551.14, L2=4571.14...          ║
╚─────────────────────────────────────────────────────────────────────────────────────────╝

╔─ LEVEL TREE ─────────────────────────────────────────────────────────────────────────────────────────────────╗
║  №   │  ENTRY PRICE  │  SL                       │  TP 1                     │  TP 2           │  TSL         ║
║ ─────┼───────────────┼───────────────────────────┼───────────────────────────┼─────────────────┼──────────── ║
║  L1  │  4551.14      │ [■ON][●PIP][−][ 20][+]    │ [■ON][●PIP][−][ 30][+]   │ [□OFF]---       │[■ON][15][+] ║
║  L2  │  4571.14  ←★  │ [■ON][●PIP][−][ 20][+]    │ [■ON][●PIP][−][ 30][+]   │ [■ON][PIP][60]  │[■ON][15][+] ║
║  L3  │  4591.14  ←★  │ [■ON][PRC][4571.00]       │ [■ON][PRC][4625.00]       │ [□OFF]---       │[■ON][15][+] ║
║ ─────┴───────────────┴───────────────────────────┴───────────────────────────┴─────────────────┴──────────── ║
║  ★ = Auto-Aligned (prev TP → this entry)                                                                      ║
╠──────────────────────────────────────────────────────────────────────────────────────────────────────────────╣
║  [+ ADD LEVEL]   [− REMOVE LAST]   [ ▶ PLACE ALL (3) ]   [ ✕ CANCEL ALL ]   [⟳ RESET DEFAULTS]             ║
╚──────────────────────────────────────────────────────────────────────────────────────────────────────────────╝

  STATUS FOOTER: L1 PENDING │ L2 PENDING │ L3 PENDING
```

**Row color coding:**
- Row background: L1 = glass panel L1, L2 = slightly brighter (alternate depth)
- Active/filled level: left accent stripe = `C'45,215,100'` (green)
- Cancelled level: left stripe = `C'255,48,48'` (red)
- Pending level: left stripe = `C'255,190,48'` (amber)

---

## ▌ TAB 3 — 🎯 LIMIT ORDERS

```
(Identical structure to Tab 2 — Stop Orders)

╔══════════════════════════════════════════════════════════════════════════╗
║  [■ BUY LIMIT ●●●]  [□ SELL LIMIT]    Max Levels (input): 10            ║
╠══════════════════════════════════════════════════════════════════════════╣
╔─ GLOBAL SETTINGS ──────────────────────────────────────────────────────────╗
║  Spacing: [● PIPS ○ PRICE] [ 20 ][−][+]  below current BID for Buy Limit  ║
║  Auto-Align: [■ ON]   Anchor: BID 4530.80 → L1=4510.80, L2=4490.80...      ║
╚────────────────────────────────────────────────────────────────────────────╝

╔─ LEVEL TREE ─────────────────────────────────────────────────────────────────╗
║  №  │ ENTRY     │ SL                 │ TP1                │ TP2       │ TSL  ║
║ ────┼───────────┼────────────────────┼────────────────────┼───────────┼──── ║
║  L1 │ 4510.80   │ [■ON][PIP][ 20][+] │ [■ON][PIP][ 40][+] │ [□OFF]    │[■15]║
║  L2 │ 4490.80 ★ │ [■ON][PIP][ 20][+] │ [■ON][PIP][ 40][+] │ [■ON][80] │[■15]║
║ ────┴───────────┴────────────────────┴────────────────────┴───────────┴──── ║
║  [+ ADD]  [− REM]   [ ▶ PLACE ALL ]   [ ✕ CANCEL ALL ]   [⟳ RESET]         ║
╚──────────────────────────────────────────────────────────────────────────────╝
```

---

## ▌ TAB 4 — 📊 MA HUB (Real-time EMA & SMA Matrix)

**15 Timeframes** — M1 M3 M5 M6 M10 M15 M30 H1 H2 H4 H8 H12 D1 W1 MN1  
*(M6, H2, H8, H12 are new — DataEngine will be extended from 11→15 TFs)*

```
Sub-tabs: [ EMA LIVE ●●● ]  [ SMA LIVE ]

  ╔─ EMA LIVE — Real-time values (Consolas 9, right-aligned in cells) ──────────────────────────────────────────────────╗
  ║       TF  │   EMA 9   │  EMA 21   │  EMA 34   │  EMA 50   │  EMA 80   │  EMA 100  │  EMA 200  │  EMA 800           ║  ← header
  ║ ──────────┼───────────┼───────────┼───────────┼───────────┼───────────┼───────────┼───────────┼──────────           ║
  ║    M1  ▲  │ 4529.45 ↑ │ 4527.83 ↑ │ 4525.12 ↑ │ 4520.88 ↑ │ 4515.33 ↑ │ 4512.67 ↑ │ 4498.22 ↑ │ 4380.45 ↑       ║  BULL row = subtle green tint
  ║    M3  ▲  │ 4530.11   │ 4528.44   │ 4526.80   │ 4522.10   │ 4516.88   │ 4514.22   │ 4499.44   │ 4381.20           ║
  ║    M5  ─  │ 4529.88   │ 4529.21   │ 4528.05   │ 4525.40   │ 4520.12   │ 4517.88   │ 4502.50   │ 4384.30           ║
  ║    M6  ─  │  ...                                                                                                     ║  ← NEW TF
  ║   M10  ▼  │  (red tint when EMA9 < EMA21 < EMA34 = bearish array)                                                  ║
  ║   M15  ▼  │  ...                                                                                                     ║
  ║   M30  ─  │  ...                                                                                                     ║
  ║    H1  ▲  │  ...                                                                                                     ║
  ║    H2  ▲  │  ...                                                                                                     ║  ← NEW TF
  ║    H4  ▲  │  ...                                                                                                     ║
  ║    H8  ─  │  ...                                                                                                     ║  ← NEW TF
  ║   H12  ─  │  ...                                                                                                     ║  ← NEW TF
  ║    D1  ▲  │  ...                                                                                                     ║
  ║    W1  ▲  │  ...                                                                                                     ║
  ║   MN1  ▲  │  ...                                                                                                     ║
  ╚─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╝

  TREND LEGEND:  ▲ = Bullish Array (row bg: subtle green tint)
                 ▼ = Bearish Array (row bg: subtle red tint)
                 ─ = Mixed/Consolidation (row bg: neutral)
                 ↑ = price above this EMA     ↓ = price below
  CELL COLORS:   EMA value > price = dim red   EMA value < price = dim green
                 Current price reference line shown as horizontal rule mid-table
```

---

## ▌ TAB 5 — 📈 INDICATORS (MTF Technical Grid)

```
╔─ MTF INDICATOR MATRIX ─────────────────────────────────────────────────────────────────────────────────╗
║  TF  │ TL Support │ TL Resist │  EMA Alignment  │  SMA Alignment  │  EMA Cross  │ Pivot P  │ Conf%   ║
║ ─────┼────────────┼───────────┼─────────────────┼─────────────────┼─────────────┼──────────┼──────── ║
║  M1  │ 4521.30 ↗  │ 4548.60 ↘ │ ●Bullish Array  │ ○Mixed          │ 9/21 BULL   │ 4530.11  │  72%   ║
║  M3  │ 4519.80 ↗  │ 4550.10 ↘ │ ●Bullish Array  │ ●Bullish Array  │    ---      │ 4528.40  │  68%   ║
║  M5  │ Syncing... │           │                  │                  │             │          │        ║
║  M6  │ [NEW TF]   │           │                  │                  │             │          │        ║
║  ... │ 15 rows...                                                                                      ║
╚────────────────────────────────────────────────────────────────────────────────────────────────────────╝

  ↗ = ascending trendline slope    ↘ = descending    ─ = flat
  Column widths: TF=42, TL×2=100each, EMA/SMA align=150each, Cross=90, Pivot=90, Conf=55
```

---

## ▌ TAB 6 — 🏛️ SMC (Smart Money Concepts)

```
╔─ SMART MONEY STRUCTURE ────────────────────────────────────────────────────────────────────────────────────╗
║  TF   │  Structure  │  Last BOS/CHoCH  │  Demand OB (Unmitigated)  │  Supply OB (Unmitigated)  │ FVG │ CHoCH ║
║ ──────┼─────────────┼──────────────────┼───────────────────────────┼───────────────────────────┼─────┼───── ║
║   M1  │ ●BULLISH ↑  │ BOS 4530.11      │ 4518.00 – 4522.50         │      ---                  │  2  │  YES ║
║   M3  │ ●BULLISH ↑  │ CHoCH 4525.80    │ 4515.00 – 4520.10         │ 4548.80 – 4552.00         │  1  │   No ║
║   H1  │ ●BEARISH ↓  │ BOS 4560.30      │      ---                  │ 4558.00 – 4562.00         │  3  │  YES ║
║  ... 15 rows ...                                                                                            ║
╚────────────────────────────────────────────────────────────────────────────────────────────────────────────╝
  ●BULLISH = green pill  ●BEARISH = red pill  ●NEUTRAL = grey
  FVG count = yellow if >0  CHoCH YES = neon green
```

---

## ▌ TAB 7 — 💡 SIGNALS (Trade Signal Engine + Snapshot)

```
╔══════════════════════════════════════════════════════════════════════════════════════════╗
║  Sub-tabs: [ ALL ●●● ] [ SMC ] [ CANDLE ] [ CHART ] [ TRENDLINE ] [ PIVOT ]            ║  22px sub-bar
╠═══════════════════════════════════════════════════════════════════════════════════════╣

╔─ SIGNAL MATRIX — ALL sources combined ──────────────────────────────────────────────────────────────────────────────────╗
║  TF  │ SOURCE        │ DIR  │ TYPE            │ ENTRY     │    SL     │   TP1     │   TP2     │ CONF │ AGE   │ ACTION  ║
║ ─────┼───────────────┼──────┼─────────────────┼───────────┼───────────┼───────────┼───────────┼──────┼───────┼─────── ║
║  M1  │ SMC-CHoCH     │ ▲BUY │ CHoCH + OB      │ 4531.14   │ 4518.50   │ 4548.60   │ 4565.00   │  78% │ 2m ago│[📷][▶]║
║  M5  │ CANDLE        │ ▲BUY │ Engulfing Bull  │ 4530.80   │ 4520.00   │ 4555.00   │    ---    │  65% │ 5m ago│[📷][▶]║
║  H1  │ TRENDLINE     │ ▼SELL│ TL Resistance   │ 4560.00   │ 4572.00   │ 4535.00   │ 4510.00   │  82% │ 1h ago│[📷][▶]║
║  H4  │ PIVOT         │ ▲BUY │ Pivot S1 Hold   │ 4518.00   │ 4504.00   │ 4548.00   │    ---    │  71% │ 4h ago│[📷][▶]║
║  D1  │ CHART-PAT     │ ▲BUY │ Double Bottom   │ 4490.00   │ 4465.00   │ 4550.00   │ 4610.00   │  88% │ 1d ago│[📷][▶]║
║  ... up to 20 rows, newest first ...                                                                                    ║
╚─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╝

╔─ SNAPSHOT VIEWER (appears when [📷] clicked — floats over right half) ────────────────────────────────────╗
║  ┌── SIGNAL SNAPSHOT — M1 / SMC-CHoCH / BUY ──────────────────────────────────────────────────────────┐  ║
║  │  Captured:  2026-05-21 15:35:22                                                                      │  ║
║  │  ─────────────────────────────────────────────────────────────────────────────────────────────────  │  ║
║  │  SOURCE:    SMC Change of Character (CHoCH) + Unmitigated Demand OB                                  │  ║
║  │  DETECTION: CHoCH confirmed at 4530.11 — prior bearish swing high broken bullish                     │  ║
║  │             Demand OB: 4518.00–4522.50 (unmitigated, 2 touches, H1 origin)                          │  ║
║  │  ─────────────────────────────────────────────────────────────────────────────────────────────────  │  ║
║  │  LEVELS AT DETECTION:                                                                                 │  ║
║  │    Entry:  4531.14  │  SL: 4518.50 (-12.64 pips)  │  TP1: 4548.60 (+17.46p)  │  TP2: 4565.00        │  ║
║  │    R:R  =  1 : 1.38 (TP1) │  1 : 2.65 (TP2)                                                         │  ║
║  │    Confidence: 78%  │  Pressure ratio at detection: 68.4% BULLISH                                    │  ║
║  │  ─────────────────────────────────────────────────────────────────────────────────────────────────  │  ║
║  │  ACTUAL vs DETECTED:                                                                                  │  ║
║  │    Price now:  4530.80    Signal dir: ▲BUY                                                           │  ║
║  │    From entry: −0.34 pips   │   TP1 distance: 17.80p remaining                                       │  ║
║  │    Status: ●● SIGNAL OPEN — price hasn't moved decisively yet                                        │  ║
║  │  ─────────────────────────────────────────────────────────────────────────────────────────────────  │  ║
║  │   [ ▶ EXECUTE THIS SIGNAL ]    [ ✕ DISMISS SNAPSHOT ]    [ 🗑 DELETE ]                              │  ║
║  └─────────────────────────────────────────────────────────────────────────────────────────────────────┘  ║
╚────────────────────────────────────────────────────────────────────────────────────────────────────────────╝

  SNAPSHOT JOURNAL BAR (bottom of tab, always visible):
  ┌ 📋 SNAPSHOTS: [M1-CHoCH-BUY 15:35] [H1-TL-SELL 14:00] [D1-DBOT-BUY 09:00] ... (max 20 stored) ──── [CLEAR ALL] ┐
  └───────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘

  SIGNAL TYPES per sub-tab:
    [SMC]      CHoCH+OB, BOS retest, SBR/RBS, Liquidity Sweep
    [CANDLE]   Engulfing, Pin Bar, Marubozu, Morning/Evening Star, Inside Bar
    [CHART]    H&S, Inv H&S, Double Top/Bottom, Triangles, Flags
    [TRENDLINE] TL Support Bounce, TL Resistance Rejection, TL Break + Retest
    [PIVOT]    Pivot P hold, R1/S1 rejection, R2/S2 extended target
```

---

## ▌ TAB 8 — 📁 POSITIONS

```
╔─ OPEN POSITIONS ─────────────────────────────────────────────────────────────────────────────────────╗
║  Ticket  │ Type │ Lots │  Open    │  Current │    SL    │  TP1      │  TP2     │ Float P&L │ BE │TSL ║
║ ─────────┼──────┼──────┼──────────┼──────────┼──────────┼───────────┼──────────┼───────────┼────┼── ║
║  #123456 │ ▲BUY │ 0.05 │ 4520.10  │ 4530.80  │ 4500.00  │ 4560.00   │    ---   │ +$53.50   │ YES│ ON║
║  (No active positions)                                                                               ║
╠──────────────────────────────────────────────────────────────────────────────────────────────────────╣
║  Floating P&L: +$53.50  │  Open lots: 0.05  │  Positions: 1                                        ║
╠──────────────────────────────────────────────────────────────────────────────────────────────────────╣
║  [ BREAK EVEN ALL ]   [ CLOSE ALL BUY ]   [ CLOSE ALL SELL ]   [ !! PANIC CLOSE ALL !! ]           ║
╚──────────────────────────────────────────────────────────────────────────────────────────────────────╝
```

---

## ▌ TAB 9 — ⚙️ DASHBOARD (Control Hub)

```
╔─ LIVE PRICE HUB ────────────────────────────────────────────────────────────────────╗
║  ●BID 4530.80  ●ASK 4531.14  SPR 34pts  TF: M1  [AUTO-TRADE: OFF]  CB: ●CLEAR    ║  24px
╠─ TICK PRESSURE ENGINE ──────────────────────────────────────────────────────────────╣
║  Buy: 847  │  Sell: 391  │  Ratio: 68.4%  │  BIAS: ●●BULLISH  │  Sample: Valid  ║
║  ██████████████████████████████░░░░░░░░░░░░░░░  68%  BULLISH                       ║
╠─ NEARBY KEY LEVELS ─────────────────────────────────────────────────────────────────╣
║  DIR  │   PRICE   │  TF  │  SOURCE               │  DISTANCE                       ║
║ ──────┼───────────┼──────┼───────────────────────┼────────────────                 ║
║  RES  │  4548.60  │  H1  │  TL Resistance  ↘     │  +17.80 pips ↑                 ║
║  SUP  │  4521.30  │  M15 │  TL Support     ↗     │   −9.50 pips ↓                 ║
║  RES  │  4558.00  │  H4  │  Supply OB            │  +27.20 pips ↑                 ║
║  SUP  │  4518.00  │  H1  │  Demand OB            │  −12.80 pips ↓                 ║
║  RES  │  4560.30  │  H1  │  Last BOS Level       │  +29.50 pips ↑                 ║
║  (up to 10 rows — sorted by distance, closest first)                                ║
╠─ QUANT CONFIDENCE ──────────────────────────────────────────────────────────────────╣
║  Score: 71%  │  Signal: ●BUY  │  Pressure: 68%  │  Pattern: 74%  │  HTF: 70%     ║
║  ████████████████████████████████░░░░░░░░░  71%                                     ║
╠─ DAILY STATS ───────────────────────────────────────────────────────────────────────╣
║  Day P&L: +$0.00  │  Trades: 0  │  Win: --  │  Balance: $5,000  │  Equity: $5,000 ║
╚─────────────────────────────────────────────────────────────────────────────────────╝
```

---

## ▌ INPUT PARAMETERS (new additions)

```
input group "=== Order Tree Settings ==="
input int  InpMaxStopLevels  = 5;    // Max levels: Stop Order tree  (1-10)
input int  InpMaxLimitLevels = 5;    // Max levels: Limit Order tree (1-10)

input group "=== Dashboard Position ==="
input int  InpDashX = 10;            // Panel X from left
input int  InpDashY = 28;            // Panel Y from top
```

---

## ▌ GLASS PANEL ANATOMY (implementation guide)

```
 Every panel uses 3 stacked RECTANGLE_LABEL objects:
 
  ┌──────────────────────────────────┐  ← OUTER BORDER  C'38,58,96'  1px flat border
  │ ┌────────────────────────────┐   │  ← INNER BG      C'14,20,36'  panel fill
  │ │ ┌──────────────────────┐   │   │  ← TITLE BAR     C'20,32,58'  top section
  │ │ │ PANEL TITLE      ≡   │   │   │     top 3px line = C'55,115,210' accent (active)
  │ │ └──────────────────────┘   │   │     or C'38,58,96' (inactive)
  │ │   Row data here            │   │
  │ └────────────────────────────┘   │
  └──────────────────────────────────┘

 Hover/active glow: border changes C'38,58,96' → C'80,150,255'
 Pressed button:    bg C'14,20,36' → C'28,44,76' + border C'80,150,255'
```

---

## ▌ SUMMARY TABLE — What Gets Built

| # | Tab | Sub-tabs | Key Feature |
|---|-----|----------|-------------|
| 1 | ⚡ EXECUTE | MARKET / CONFIG | TP/SL/TSL ON-OFF + PRICE/PIP toggles |
| 2 | 📐 STOP | — | Buy/Sell Stop level tree L1..Ln, auto-align |
| 3 | 🎯 LIMIT | — | Buy/Sell Limit level tree L1..Ln, auto-align |
| 4 | 📊 MA HUB | EMA / SMA | 15 TFs × 8 periods real-time matrix |
| 5 | 📈 INDIC | — | MTF TL+trend+cross+pivot+conf grid |
| 6 | 🏛️ SMC | — | Structure+BOS+OB+FVG+CHoCH per TF |
| 7 | 💡 SIGNALS | ALL/SMC/CANDLE/CHART/TL/PIVOT | Signal engine + snapshot journal |
| 8 | 📁 POS | — | Open trades + BE/close buttons |
| 9 | ⚙️ DASH | — | Pressure + nearby levels + confidence hub |

**DataEngine**: extend from 11 → **15 TFs** (add M6, H2, H8, H12)  
**Rendering**: OBJ_LABEL + OBJ_RECTANGLE_LABEL (no CCanvas)  
**Signals snapshot**: max 20 stored, `SnapshotRecord` struct array  
**Level tree**: up to `InpMaxStopLevels` / `InpMaxLimitLevels` rows (input param, 1–10)

---

**Please confirm or request changes on:**

1. **Tab 4 MA HUB** — EMA values only show current-bar price? Or show `EMA9 vs current price` delta pips too?
2. **Signals tab** — Should the `[▶]` execute button directly place a trade from the signal's detected levels?
3. **Snapshot** — Should it store text-only (as designed) OR also mark the signal on the chart with arrows/labels?
4. **Level tree** — When AUTO-ALIGN is ON and user places all levels, should TP of each level auto-update when the order fills at a different price than planned?
5. Anything missing from any tab?

Once you confirm, I will start coding — **SK TRADE EA folder only**, no MetaQuotes folder touched.