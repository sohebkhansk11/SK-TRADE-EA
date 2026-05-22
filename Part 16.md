Here are all 4 prototypes before any code is written:

---

```
╔══════════════════════════════════════════════════════════════════════════════════════╗
║          SK TRADE EA ——  PROTOTYPE v2.2  ——  FEATURE EXPANSION PACK                 ║
║  PROTO-1: 📊 MA HUB Delta Pips   PROTO-2: 🚨 Signal Execute Popup                  ║
║  PROTO-3: 📸 Snapshot+ System    PROTO-4: 🔗 Level Tree Auto-Align Cascade          ║
╚══════════════════════════════════════════════════════════════════════════════════════╝
```

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## PROTO-1 │ 📊 MA HUB — EMA/SMA MATRIX + DELTA PIPS
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**Design:** 3 sub-tabs inside MA HUB. Column pager for MATRIX view (FAST → SLOW groups). DELTA MAP shows all 15×8 in one compact heatmap.

### SUB-TAB A — 📊 EMA MATRIX  (default, FAST page)
```
┌──────────────────────────────────────────────────────────────────────────────────────┐
│ 📊 MA HUB                                          ● XAUUSD  2,341.50  🟢 LIVE      │
├──────────────────────────────────────────────────────────────────────────────────────┤
│  [📊 EMA MATRIX ●]   [📊 SMA MATRIX]   [🔥 DELTA MAP]         [◀ FAST] [SLOW ▶]    │
├──────┬──────────────┬──────────────┬──────────────┬──────────────┬───────────────────┤
│  TF  │    EMA  9    │    EMA 21    │    EMA 34    │    EMA 50    │  BIAS  (MAs ▲/▼) │
│      │    Δ pips    │    Δ pips    │    Δ pips    │    Δ pips    │                   │
├──────┼──────────────┼──────────────┼──────────────┼──────────────┼───────────────────┤
│ 🕐M1 │  2,341.82    │  2,341.20    │  2,340.45    │  2,339.10    │ 🟢🟢🟢🟢  3/4 ▲  │
│      │ 🔴 ▼ 0.32p  │ 🟢 ▲ 0.30p  │ 🟢 ▲ 1.05p  │ 🟢 ▲ 2.40p  │                   │
├──────┼──────────────┼──────────────┼──────────────┼──────────────┼───────────────────┤
│ 🕐M3 │  2,341.50    │  2,341.10    │  2,340.30    │  2,338.90    │ ⚪🟢🟢🟢  3/4 ▲  │
│      │ ⚪  ─ 0.00p  │ 🟢 ▲ 0.40p  │ 🟢 ▲ 1.20p  │ 🟢 ▲ 2.60p  │                   │
├──────┼──────────────┼──────────────┼──────────────┼──────────────┼───────────────────┤
│ 🕐M5 │  2,340.80    │  2,340.20    │  2,339.20    │  2,337.50    │ 🟢🟢🟢🟢  4/4 ▲  │
│      │ 🟢 ▲ 0.70p  │ 🟢 ▲ 1.30p  │ 🟢 ▲ 2.30p  │ 🟢 ▲ 4.00p  │                   │
├──────┼──────────────┼──────────────┼──────────────┼──────────────┼───────────────────┤
│ 🕐M6 │  2,340.60    │  2,339.90    │  2,338.80    │  2,336.80    │ 🟢🟢🟢🟢  4/4 ▲  │
│      │ 🟢 ▲ 0.90p  │ 🟢 ▲ 1.60p  │ 🟢 ▲ 2.70p  │ 🟢 ▲ 4.70p  │                   │
├──────┼──────────────┼──────────────┼──────────────┼──────────────┼───────────────────┤
│ 🕐M10│  2,340.30    │  2,339.50    │  2,338.10    │  2,335.80    │ 🟢🟢🟢🟢  4/4 ▲  │
│      │ 🟢 ▲ 1.20p  │ 🟢 ▲ 2.00p  │ 🟢 ▲ 3.40p  │ 🟢 ▲ 5.70p  │                   │
├──────┼──────────────┼──────────────┼──────────────┼──────────────┼───────────────────┤
│ 🕐M15│  2,339.80    │  2,338.80    │  2,337.00    │  2,334.20    │ 🟢🟢🟢🟢  4/4 ▲  │
│      │ 🟢 ▲ 1.70p  │ 🟢 ▲ 2.70p  │ 🟢 ▲ 4.50p  │ 🟢 ▲ 7.30p  │                   │
├──────┼──────────────┼──────────────┼──────────────┼──────────────┼───────────────────┤
│ 🕐M30│  2,338.20    │  2,336.50    │  2,333.80    │  2,329.90    │ 🟢🟢🟢🟢  4/4 ▲  │
│      │ 🟢 ▲ 3.30p  │ 🟢 ▲ 5.00p  │ 🟢 ▲ 7.70p  │ 🟢 ▲11.60p  │                   │
├──────┼──────────────┼──────────────┼──────────────┼──────────────┼───────────────────┤
│ 🕐H1 │  2,335.60    │  2,332.40    │  2,327.80    │  2,321.50    │ 🟢🟢🟢🟢  4/4 ▲  │
│      │ 🟢 ▲ 5.90p  │ 🟢 ▲ 9.10p  │ 🟢 ▲13.70p  │ 🟢 ▲20.00p  │                   │
├──────┼──────────────┼──────────────┼──────────────┼──────────────┼───────────────────┤
│ 🕐H2 │  2,332.40    │  2,328.10    │  2,321.90    │  2,313.40    │ 🟢🟢🟢🟢  4/4 ▲  │
│      │ 🟢 ▲ 9.10p  │ 🟢 ▲13.40p  │ 🟢 ▲19.60p  │ 🟢 ▲28.10p  │                   │
├──────┼──────────────┼──────────────┼──────────────┼──────────────┼───────────────────┤
│ 🕐H4 │  2,326.80    │  2,319.20    │  2,309.40    │  2,296.70    │ 🟢🟢🟢🟢  4/4 ▲  │
│      │ 🟢 ▲14.70p  │ 🟢 ▲22.30p  │ 🟢 ▲32.10p  │ 🟢 ▲44.80p  │                   │
├──────┼──────────────┼──────────────┼──────────────┼──────────────┼───────────────────┤
│ 🕐H8 │  2,318.20    │  2,306.40    │  2,290.80    │  2,271.30    │ 🟢🟢🟢🟢  4/4 ▲  │
│      │ 🟢 ▲23.30p  │ 🟢 ▲35.10p  │ 🟢 ▲50.70p  │ 🟢 ▲70.20p  │                   │
├──────┼──────────────┼──────────────┼──────────────┼──────────────┼───────────────────┤
│ 🕐H12│  2,311.40    │  2,296.80    │  2,277.40    │  2,253.20    │ 🟢🟢🟢🟢  4/4 ▲  │
│      │ 🟢 ▲30.10p  │ 🟢 ▲44.70p  │ 🟢 ▲64.10p  │ 🟢 ▲88.30p  │                   │
├──────┼──────────────┼──────────────┼──────────────┼──────────────┼───────────────────┤
│ 📅D1 │  2,298.60    │  2,276.40    │  2,248.20    │  2,214.80    │ 🟢🟢🟢🟢  4/4 ▲  │
│      │ 🟢 ▲42.90p  │ 🟢 ▲65.10p  │ 🟢 ▲93.30p  │ 🟢 ▲126.7p  │                   │
├──────┼──────────────┼──────────────┼──────────────┼──────────────┼───────────────────┤
│ 📅W1 │  2,243.80    │  2,198.20    │  2,143.60    │  2,081.40    │ 🟢🟢🟢🟢  4/4 ▲  │
│      │ 🟢 ▲97.70p  │ 🟢 ▲143.3p  │ 🟢 ▲197.9p  │ 🟢 ▲260.1p  │                   │
├──────┼──────────────┼──────────────┼──────────────┼──────────────┼───────────────────┤
│ 📅MN │  2,098.40    │  2,018.60    │  1,923.80    │  1,821.40    │ 🟢🟢🟢🟢  4/4 ▲  │
│      │ 🟢 ▲243.1p  │ 🟢 ▲322.9p  │ 🟢 ▲417.7p  │ 🟢 ▲520.1p  │                   │
├──────┴──────────────┴──────────────┴──────────────┴──────────────┴───────────────────┤
│  🟢 Above EMA  🔴 Below EMA  ⚪ At EMA (±0.1p)    ⏱ Updated: 250ms  Consolas font   │
└──────────────────────────────────────────────────────────────────────────────────────┘

[◀ FAST]  →  Shows EMA 9 / 21 / 34 / 50
[SLOW ▶]  →  Shows EMA 80 / 100 / 200 / 800   (same layout, different columns)
```

---

### SUB-TAB C — 🔥 DELTA MAP  (bird's-eye heatmap, all 15×8 at once)
```
┌──────────────────────────────────────────────────────────────────────────────────────┐
│ 🔥 DELTA MAP — Pip distance: Current 2,341.50 vs all EMAs   🟢 Price ABOVE  🔴 BELOW │
├────────┬───────┬───────┬───────┬───────┬───────┬───────┬───────┬──────────────────┤
│   TF   │ EMA9  │ EMA21 │ EMA34 │ EMA50 │ EMA80 │EMA100 │EMA200 │    EMA 800       │
├────────┼───────┼───────┼───────┼───────┼───────┼───────┼───────┼──────────────────┤
│ 🕐  M1 │ ▼0.3  │ ▲0.3  │ ▲1.1  │ ▲2.4  │ ▲3.8  │ ▲4.7  │ ▲11   │     ▲45         │
│ 🕐  M3 │  ─    │ ▲0.4  │ ▲1.2  │ ▲2.6  │ ▲5.1  │ ▲6.3  │ ▲13   │     ▲52         │
│ 🕐  M5 │ ▲0.7  │ ▲1.3  │ ▲2.3  │ ▲4.0  │ ▲6.2  │ ▲8.0  │ ▲18   │     ▲67         │
│ 🕐  M6 │ ▲0.9  │ ▲1.6  │ ▲2.7  │ ▲4.7  │ ▲7.4  │ ▲9.4  │ ▲21   │     ▲73         │
│ 🕐 M10 │ ▲1.2  │ ▲2.0  │ ▲3.4  │ ▲5.7  │ ▲8.9  │ ▲10.9 │ ▲25   │     ▲84         │
│ 🕐 M15 │ ▲1.7  │ ▲2.7  │ ▲4.5  │ ▲7.3  │ ▲11.4 │ ▲13.0 │ ▲31   │     ▲99         │
│ 🕐 M30 │ ▲3.3  │ ▲5.0  │ ▲7.7  │ ▲11.6 │ ▲17.8 │ ▲20.1 │ ▲47   │    ▲124         │
│ 🕐  H1 │ ▲5.9  │ ▲9.1  │ ▲13.7 │ ▲20.0 │ ▲30.4 │ ▲33.3 │ ▲74   │    ▲189         │
│ 🕐  H2 │ ▲9.1  │ ▲13.4 │ ▲19.6 │ ▲28.1 │ ▲41.8 │ ▲44.7 │ ▲96   │    ▲234         │
│ 🕐  H4 │ ▲14.7 │ ▲22.3 │ ▲32.1 │ ▲44.8 │ ▲63.7 │ ▲69.2 │ ▲148  │    ▲367         │
│ 🕐  H8 │ ▲23.3 │ ▲35.1 │ ▲50.7 │ ▲70.2 │ ▲98.6 │ ▲107  │ ▲228  │    ▲534         │
│ 🕐 H12 │ ▲30.1 │ ▲44.7 │ ▲64.1 │ ▲88.3 │ ▲124  │ ▲133  │ ▲283  │    ▲648         │
│ 📅  D1 │ ▲42.9 │ ▲65.1 │ ▲93.3 │ ▲127  │ ▲174  │ ▲188  │ ▲398  │    ▲891         │
│ 📅  W1 │ ▲97.7 │ ▲143  │ ▲198  │ ▲260  │ ▲347  │ ▲363  │ ▲783  │   ▲1,542        │
│ 📅  MN │ ▲243  │ ▲323  │ ▲418  │ ▲520  │ ▲680  │ ▲687  │▲1,384 │   ▲2,891        │
├────────┴───────┴───────┴───────┴───────┴───────┴───────┴───────┴──────────────────┤
│ CELL BG:  ██ DK RED > 20p below  │  █ RED ≤ 20p below  │  GRAY at  │               │
│           █ GREEN ≤ 20p above     │  ██ BRIGHT GREEN > 20p above    │  ▼ below ▲ above │
└──────────────────────────────────────────────────────────────────────────────────────┘
```

> **BIAS column** (rightmost in MATRIX): counts how many of the 8 EMA columns price is above → `6/8 ▲` = bullish, colored proportionally.  
> **DELTA MAP cell colors**: 5-tier intensity — deep red → light red → neutral → light green → bright green.  
> **Page toggle**: [◀ FAST] / [SLOW ▶] shown top-right of sub-tab bar, swaps EMA9–50 ↔ EMA80–800. SMA MATRIX sub-tab is identical layout using SMA values.

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## PROTO-2 │ 🚨 SIGNAL EXECUTE — DOUBLE-CONFIRM POPUP
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**Design:** Modal glassmorphism overlay centered over the panel. Appears when [▶ EXEC] is clicked in Signals tab. Darkens the rest of the panel (frosted overlay). Cannot dismiss by clicking outside — must use CONFIRM or CANCEL.

```
                     ┌───────────────────────────────────────────────┐
                     │  🚨  CONFIRM TRADE EXECUTION                  │  ← Accent header
                     │     Signal ID: #0023  ·  20:41:35             │     (colored by direction)
                     ├───────────────────────────────────────────────┤
                     │                                               │
                     │  Source  │ 🏛️ SMC — CHoCH + OB Demand        │
                     │  TF      │ 🕐 H1  (14:00 candle)              │
                     │  Type    │ STRUCTURE + ORDER BLOCK             │
                     │                                               │
                     │  Direction  ┌─────────────────────────────┐   │
                     │             │  🟢  B U Y  (LONG)          │   │  ← colored panel
                     │             └─────────────────────────────┘   │
                     │                                               │
                     │  Confidence  ████████████░░░░  87%  🔥        │  ← confidence bar
                     │                                               │
                     ├───────────────────────────────────────────────┤
                     │  📍 TRADE LEVELS                              │
                     ├──────────────┬────────────────┬──────────────┤
                     │  Entry       │  2,341.50       │  MARKET      │
                     │  🛑 Stop Loss│  2,335.20       │  ▼ 6.30 p   │
                     │  🎯 TP 1     │  2,347.80       │  ▲ 6.30 p   │  ← 1:1 RR
                     │  🎯 TP 2     │  2,354.40       │  ▲12.90 p   │  ← 2:1 RR
                     ├──────────────┴────────────────┴──────────────┤
                     │  💰 RISK BREAKDOWN                            │
                     ├──────────────┬────────────────┬──────────────┤
                     │  Risk %      │  [  1.50 % ▲▼] │  ← editable  │
                     │  Risk $      │  $ 150.00       │  (auto calc) │
                     │  Lot Size    │  0.12 lots      │  (auto calc) │
                     │  R:R Ratio   │  1 : 2.05       │  🟢 Good     │
                     ├──────────────┴────────────────┴──────────────┤
                     │                                               │
                     │  ⚠️  Market order · Execution at live price   │
                     │     Slippage possible. Confirm to proceed.    │
                     │                                               │
                     ├────────────────────┬──────────────────────────┤
                     │  [✅ CONFIRM BUY ] │  [❌  CANCEL ]           │
                     │  (bright green btn)│  (gray btn)              │
                     └────────────────────┴──────────────────────────┘

```

> **If SELL signal** → header and CONFIRM button turn red `🔴 SELL (SHORT)`.  
> **Risk % field** is editable via up/down arrows → lot size and $ recalculate live.  
> **Confidence bar**: `< 60%` = red, `60–79%` = yellow, `80%+` = neon green with 🔥.  
> **Dismiss**: only CONFIRM or CANCEL — clicking outside does nothing (intentional safety).  
> **After CONFIRM**: popup closes → order fires → Positions tab auto-activates.

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## PROTO-3 │ 📸 SNAPSHOT+ SYSTEM — TEXT + CHART MARKS + SCREENSHOT
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**Design:** Each snapshot has 3 independent components. Stored list shows status per component. Chart marks appear directly on the MT5 chart (not in panel). Screenshots saved to `MQL5/Files/SK_Snapshots/`.

### PART A — Snapshot List Panel (inside Signals tab)
```
┌─────────────────────────────────────────────────────────────────────────────────────┐
│ 💡 SIGNALS  ·  📸 SNAPSHOT JOURNAL (3 / 20 slots used)    [📍 SHOW ALL] [🗑 CLEAR ALL]│
├─────┬─────────────────────────┬──────┬──────┬────────────────┬──────────────────────┤
│  #  │  Signal                 │ 📝   │ 📍   │ 📸             │  Actions             │
├─────┼─────────────────────────┼──────┼──────┼────────────────┼──────────────────────┤
│ #03 │ 🟢 BUY  H1  SMC CHoCH  │  ✅  │  ✅  │ ✅ snap_03.png │ [👁 VIEW] [⚖ COMP] [🗑]│
│     │ 2341.50  20:41  87%     │      │      │                │                      │
├─────┼─────────────────────────┼──────┼──────┼────────────────┼──────────────────────┤
│ #02 │ 🔴 SELL M30 CANDLE ENG  │  ✅  │  ✅  │ ⚠️ saving…     │ [👁 VIEW] [⚖ COMP] [🗑]│
│     │ 2344.20  19:30  73%     │      │      │                │                      │
├─────┼─────────────────────────┼──────┼──────┼────────────────┼──────────────────────┤
│ #01 │ 🟢 BUY  D1  PIVOT S1   │  ✅  │  ❌  │ ✅ snap_01.png │ [👁 VIEW] [⚖ COMP] [🗑]│
│     │ 2318.40  09:00  61%     │      │      │                │                      │
└─────┴─────────────────────────┴──────┴──────┴────────────────┴──────────────────────┘
  📝 Text record   📍 Chart mark on MT5   📸 Screenshot PNG file
```

### PART B — What chart marks look like on the MT5 chart
```
  ┌────────────────────────────────────────────────────────────────────────┐
  │  MT5 CHART (XAUUSD H1)  — objects placed directly on price chart       │
  │                                                                         │
  │          2354.40 ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─  [🎯 TP2 · #03]  dashed  │
  │          2347.80 ───────────────────────────  [🎯 TP1 · #03]  solid   │
  │                          ↑                                             │
  │                     [🟢 BUY #03]                                       │
  │                    SMC CHoCH H1                                        │
  │          2341.50 ───────────────────────────  [📍 Entry · #03]        │
  │                       🕯🕯│🕯🕯                                       │
  │                          ▲  (OBJ_ARROW_UP in green, size 2)           │
  │          2335.20 ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─  [🛑 SL · #03]  dashed  │
  │                                                                         │
  └────────────────────────────────────────────────────────────────────────┘

  Objects placed per snapshot:
  ├─ OBJ_ARROW_UP / OBJ_ARROW_DOWN  at signal bar (time, entry price)
  ├─ OBJ_TEXT  label: "🟢 BUY #03 · SMC · 87% · H1"  (Consolas, size 8)
  ├─ OBJ_HLINE  at Entry price  (solid, semi-transparent)
  ├─ OBJ_HLINE  at SL price     (dashed, red)
  ├─ OBJ_HLINE  at TP1 price    (dashed, green)
  └─ OBJ_HLINE  at TP2 price    (dashed, green, lighter)
  All objects prefixed:  "SK_SNAP_03_"  for easy group delete
```

### PART C — ACTUAL vs DETECTED comparison  ([⚖ COMP] button)
```
  ┌─────────────────────────────────────────────────────────────────────────┐
  │ ⚖️  SNAPSHOT COMPARISON  #03  —  🟢 BUY H1 SMC CHoCH                   │
  ├───────────────────────────────┬─────────────────────────────────────────┤
  │  📡 DETECTED (at signal time) │  📊 ACTUAL (outcome, updated live)      │
  ├───────────────────────────────┼─────────────────────────────────────────┤
  │  Entry:    2,341.50           │  Fill Price:   2,341.62  (+0.12p slip)  │
  │  Stop Loss:2,335.20           │  SL Hit?       ❌ No                    │
  │  TP1:      2,347.80           │  TP1 Hit?      ✅ Yes  (2,347.80)       │
  │  TP2:      2,354.40           │  TP2 Hit?      🔄 In progress...        │
  │  Confidence:   87% 🔥         │  Outcome:      🟢 WINNING               │
  │  R:R expected: 1:2.05         │  R:R actual:   1:1.00 (TP1 only)        │
  ├───────────────────────────────┴─────────────────────────────────────────┤
  │  📸 Screenshot:  SK_Snapshots/snap_20260521_2041_XAUUSD_H1_BUY_03.png  │
  │  [🖼 OPEN IMAGE]                                                          │
  └─────────────────────────────────────────────────────────────────────────┘
```

> **Screenshot**: uses `ChartScreenShot(chart_id, filename, w, h)` → saved in `MQL5/Files/SK_Snapshots/`.  
> **Naming convention**: `snap_YYYYMMDD_HHMM_SYMBOL_TF_DIR_##.png`.  
> **[📍 SHOW ALL]** button toggles visibility of ALL chart mark objects on/off at once.  
> **[🗑 DELETE]** removes text record + all chart objects for that snapshot + optionally deletes PNG.  
> **Outcome tracking**: comparison panel updates live as price moves (TP hit / SL hit / in-progress).

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## PROTO-4 │ 🔗 LEVEL TREE — AUTO-ALIGN CASCADE ON FILL
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**Design:** When L(n) fills at a different price than planned, the system applies `Δ = fill_actual − fill_planned` to ALL downstream linked levels (entry, SL, TP1, TP2). Per-level 🔒 lock toggle prevents a level from being updated.

### BEFORE FILL — Planned tree (AUTO-ALIGN ON)
```
  ┌──────────────────────────────────────────────────────────────────────────────┐
  │ 📐 STOP  ·  BUY STOP TREE   AUTO-ALIGN [ON ●]   Levels: 3 / 5              │
  ├──────┬───────────┬──────────┬──────────┬───────────────────────────────────┤
  │  LVL │  ENTRY    │    SL    │   TP 1   │   TP 2    │ LOCK │ STATUS         │
  ├──────┼───────────┼──────────┼──────────┼───────────┼──────┼────────────────┤
  │  L1  │ 2,340.00  │ 2,334.00 │ 2,346.00 │ 2,352.00  │  🔓  │ 🟡 PENDING     │
  │  L2  │ 2,346.00  │ 2,340.00 │ 2,352.00 │ 2,358.00  │  🔓  │ ⏳ WAITING L1  │
  │      │ ← L1 TP1 │ ← L1 TP1 │          │           │      │                │
  │      │  linked  │ -6p      │ +6p      │ +12p      │      │                │
  │  L3  │ 2,352.00  │ 2,346.00 │ 2,358.00 │ 2,364.00  │  🔒  │ ⏳ WAITING L2  │
  │      │ ← L2 TP1 │          │          │           │      │ 🔒 LOCKED       │
  └──────┴───────────┴──────────┴──────────┴───────────┴──────┴────────────────┘
```

### FILL EVENT — L1 fills at 2,341.20 (planned was 2,340.00 → Δ = +1.20)
```
  ╔══════════════════════════════════════════════════════════════════════════════╗
  ║  ⚡ FILL DETECTED  —  L1 Buy Stop filled                                    ║
  ║  Planned Entry:  2,340.00                                                   ║
  ║  Actual Fill:    2,341.20   →   Δ  = +1.20p  (slippage)                    ║
  ║  AUTO-ALIGN: Cascading +1.20p to all unlocked downstream levels...          ║
  ╚══════════════════════════════════════════════════════════════════════════════╝
```

### AFTER FILL — Auto-updated tree
```
  ┌──────────────────────────────────────────────────────────────────────────────┐
  │ 📐 STOP  ·  BUY STOP TREE   AUTO-ALIGN [ON ●]   ⚡ Δ +1.20p applied        │
  ├──────┬───────────┬──────────┬──────────┬───────────┬──────┬────────────────┤
  │  LVL │  ENTRY    │    SL    │   TP 1   │   TP 2    │ LOCK │ STATUS         │
  ├──────┼───────────┼──────────┼──────────┼───────────┼──────┼────────────────┤
  │  L1  │ 2,341.20  │ 2,335.20 │ 2,347.20 │ 2,353.20  │  🔓  │ ✅ FILLED      │
  │      │ (was 2340)│ (was 2334│(was 2346)│(was 2352) │      │ fill: 2341.20  │
  ├──────┼───────────┼──────────┼──────────┼───────────┼──────┼────────────────┤
  │  L2  │ 2,347.20  │ 2,341.20 │ 2,353.20 │ 2,359.20  │  🔓  │ ⚡ UPDATED     │
  │      │ ⚡+1.20   │ ⚡+1.20  │ ⚡+1.20  │ ⚡+1.20   │      │ 🟡 PENDING     │
  │      │ (was 2346)│(was 2340)│(was 2352)│(was 2358) │      │                │
  ├──────┼───────────┼──────────┼──────────┼───────────┼──────┼────────────────┤
  │  L3  │ 2,352.00  │ 2,346.00 │ 2,358.00 │ 2,364.00  │  🔒  │ 🔒 LOCKED      │
  │      │ NO CHANGE │ NO CHANGE│ NO CHANGE│ NO CHANGE │      │ (not updated)  │
  └──────┴───────────┴──────────┴──────────┴───────────┴──────┴────────────────┘

  ⚡ Flash animation on updated cells (fades after 2 seconds)
  🔒 L3 was locked → cascade STOPS at L2, L3 keeps original planned prices
  ⚠️  Yellow tooltip on L3: "L3 LOCKED — not updated. Δ +1.20p was not applied."
```

### Lock toggle behavior + cascade rules
```
  LOCK RULES:
  ┌─────────────────────────────────────────────────────────────────────────┐
  │  🔓 UNLOCKED   →  Level receives cascade Δ on upstream fill             │
  │  🔒 LOCKED     →  Level is frozen — no auto-update on any fill          │
  │                                                                          │
  │  CASCADE STOPS at first locked level (does not skip past it)            │
  │  Example:  L1→fills, L2=unlocked→updated, L3=locked→STOP, L4=unlocked  │
  │            L4 does NOT get updated because L3 blocked the chain         │
  │                                                                          │
  │  FORMULA:  new_price = old_price + Δ    (absolute shift, all fields)    │
  │  Δ = actual_fill_price − planned_entry_price                            │
  │  Applied to: Entry, SL, TP1, TP2  of all downstream unlocked levels     │
  └─────────────────────────────────────────────────────────────────────────┘
```

---

## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
## SUMMARY — APPROVE / MODIFY BEFORE CODING
## ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| # | Feature | Key Design Decision to Confirm |
|---|---------|-------------------------------|
| 1 | 📊 MA HUB | 3 sub-tabs (EMA MATRIX / SMA MATRIX / DELTA MAP). Column pager FAST↔SLOW. BIAS score column. |
| 2 | 🚨 Execute Popup | Modal overlay, editable Risk%, auto-calc lots, direction-colored confirm button. Cannot dismiss by clicking outside. |
| 3 | 📸 Snapshot+ | 3 components (text + chart objects + PNG file). All chart marks prefixed `SK_SNAP_##_` for group delete. ACTUAL vs DETECTED live comparison. |
| 4 | 🔗 Auto-Align | Absolute Δ shift (not proportional). Cascade STOPS at first locked level. ⚡ flash on updated cells. |

**Confirm or request changes → then full code execution begins.**