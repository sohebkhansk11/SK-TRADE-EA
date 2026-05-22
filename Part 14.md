Now I have the full picture of both reference designs. Before anything else, let me apply the **critical DataEngine bug** that explains why `TF 0/11` is frozen — then present the prototype.

## Critical Bug: DataEngine Deadlock

`SERIES_SYNCHRONIZED` returns `false` until `CopyRates` is called to *request* the data. The current code checks sync *before* calling `FetchRates`, so the request is never made — it's a deadlock. Fixing it now:

Good. That fix alone will make `TF 0/11` start counting up immediately on the next compile. Now here is the complete dashboard prototype for your review before any UI coding starts.

---

# SK TRADE EA — Dashboard Prototype v2.0
### Merged Design: SK Stop Bot + SK V8 Premium + New Requirements

---

## Architecture Decision

**Switching from CCanvas → Object-based rendering** (same as both reference EAs).  
Reason: CCanvas has persistent MT5 rendering bugs. Both your reference EAs use `OBJ_RECTANGLE_LABEL` + `OBJ_LABEL` objects — they update instantly, never freeze, and are proven in production.

---

## Global Layout — 880 × 660 px, upper-left anchor

```
┌─────────────────────────────────────────────────────────────────────────────────┐  ← 880px wide
│ SK TRADE EA  │  XAUUSD.  │  BID 4530.80  │  ASK 4531.14  │  SPR 34  │  P&L +0  │  TF 11/11 ●  │
├──────┬──────┬──────┬────────────┬──────────┬───────────┬──────────┤
│⚡EXEC│📐STOP│🎯LIMIT│📊INDICATORS│🔬SMC+PAT │📁POSITIONS│⚙️DASHBOARD│
├──────┴──────┴──────┴────────────┴──────────┴───────────┴──────────┤
│                                                                    │
│                    [TAB CONTENT — 600px tall]                      │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

- **Header**: 28px — live BID/ASK + spread + day P&L + `TF 11/11` sync counter (🔴→🟡→🟢)
- **Tab bar**: 34px — 7 tabs, active = bright blue accent top bar
- **Content**: 598px — switches per tab, panel-based

---

## Color Palette (merged DS tokens from SK Stop Bot)

| Token | Color | Use |
|-------|-------|-----|
| BG_PRIMARY | `C'12,16,26'` | Canvas background |
| BG_PANEL | `C'18,26,42'` | Panel backgrounds |
| BG_GLASS | `C'28,40,65'` | Elevated panels |
| BORDER | `C'38,58,90'` | Panel borders |
| ACCENT | `C'55,115,210'` | Active tab / highlights |
| TEXT | `C'218,228,255'` | Primary text |
| DIM | `C'72,92,130'` | Labels / headers |
| BUY | `C'48,178,255'` | Buy / bull |
| SELL | `C'255,78,118'` | Sell / bear |
| OK | `C'45,200,95'` | Good / profit |
| WARN | `C'255,188,48'` | Warning |
| DANGER | `C'255,98,48'` | Alert |
| CRIT | `C'255,48,48'` | Critical / loss |

---

## Tab 1 — ⚡ EXECUTE (Market Orders)

```
┌─ ORDER TYPE ──────────────────────────────────────────────────────┐
│  [ BUY MARKET ]   ASK: 4531.14          [ SELL MARKET ]  BID: 4530.80 │
└────────────────────────────────────────────────────────────────────┘

┌─ RISK MODE ─────────────────────────────────────────────────────────┐
│  [● EQUITY %]  [○ FIXED LOTS]     Risk: [  1.0 %  ][−][+]          │
│  Calc Lots: 0.05  |  Risk Cash: $50.00  |  Available: $5000         │
└─────────────────────────────────────────────────────────────────────┘

┌─ STOP LOSS ─────────────────────────────────┐  ┌─ TAKE PROFIT 1 ──┐
│  [ON ●] [● PRICE  ○ PIPS]                  │  │  [ON ●] [● PRICE] │
│  Price: [ 4510.00 ][−][+]  (20.14 pips)    │  │  [4561.00][−][+]  │
└─────────────────────────────────────────────┘  └──────────────────┘
┌─ TAKE PROFIT 2 ──────────────────┐  ┌─ TAKE PROFIT 3 ─────────────┐
│  [ON ●] [○ PRICE  ● PIPS]       │  │  [OFF ○] [● PRICE  ○ PIPS]  │
│  Pips: [  60  ][−][+]           │  │  (greyed out when OFF)       │
└──────────────────────────────────┘  └──────────────────────────────┘
┌─ TRAILING STOP ──────────────────────────────────────────────────────┐
│  [ON ●] [● FIXED PIPS  ○ EMA SHADOW]   Distance: [ 20 ][−][+]      │
└──────────────────────────────────────────────────────────────────────┘

  [ ██████████ COMMIT BUY ORDER ██████████ ]  [ ██ COMMIT SELL ORDER ██ ]
```

---

## Tab 2 — 📐 STOP ORDERS (Buy/Sell Stop Tree)

```
┌─ DIRECTION ─────┐  ┌─ GLOBAL DEFAULTS (apply to new levels) ──────────────────┐
│ [● BUY STOP ]   │  │  Level Distance: [  20 pips ][−][+]  [● PIPS  ○ PRICE]   │
│ [○ SELL STOP]   │  │  Auto-Align: Prev TP → Next Entry  [ON ●]                │
└─────────────────┘  └──────────────────────────────────────────────────────────┘

┌─ LEVEL TREE ─────────────────────────────────────────────────────────────────────────────────┐
│  #    ENTRY PRICE    SL              TP1             TP2             TSL         STATUS       │
│ ─────────────────────────────────────────────────────────────────────────────────────────── │
│  L1  [ 4540.00]    [ON●][PIP]  20  [ON●][PIP]  30  [OFF○] ---     [ON●][PIP] 15  [PENDING]  │
│  L2  [ 4560.00]    [ON●][PIP]  20  [ON●][PIP]  30  [ON●][PIP]60   [ON●][PIP] 15  [PENDING]  │
│  L3  [ 4580.00]    [ON●][PIP]  20  [ON●][PRICE]4620 [OFF○] ---    [ON●][PIP] 15  [PENDING]  │
│  L4  [ 4600.00]  ← auto = L3.TP1 (Auto-Align active)              ...                       │
│  ...                                                                                          │
│ ─────────────────────────────────────────────────────────────────────────────────────────── │
│  [+ ADD LEVEL]  [− REMOVE LAST]   [▶ PLACE ALL]  [✕ CANCEL ALL]  [⟳ RESET TO DEFAULTS]    │
└──────────────────────────────────────────────────────────────────────────────────────────────┘

Note: When AUTO-ALIGN is ON:
  L(n) Entry = L(n-1) TP1 price automatically
```

---

## Tab 3 — 🎯 LIMIT ORDERS (Buy/Sell Limit Tree)

```
┌─ DIRECTION ──────┐  ┌─ GLOBAL DEFAULTS ──────────────────────────────────────────────────┐
│ [● BUY LIMIT ]   │  │  Level Distance: [ 20 pips ][−][+]    Auto-Align: Prev TP → Entry  │
│ [○ SELL LIMIT]   │  │  [ON ●]  (limit orders placed below/above current price)            │
└──────────────────┘  └────────────────────────────────────────────────────────────────────┘

┌─ LEVEL TREE ─────────────────────────────────────────────────────────────────────────────────┐
│  #    ENTRY PRICE    SL              TP1             TP2             TSL         STATUS       │
│ ──────────────────────────────────────────────────────────────────────────────────────────  │
│  L1  [ 4510.00]    [ON●][PIP] 20   [ON●][PIP] 40  [OFF○] ---      [ON●][PIP]15   [PENDING] │
│  L2  [ 4490.00]    [ON●][PIP] 20   [ON●][PIP] 40  [ON●][PIP]80    [ON●][PIP]15   [PENDING] │
│  ...                                                                                         │
│ ──────────────────────────────────────────────────────────────────────────────────────────  │
│  [+ ADD]  [− REMOVE]   [▶ PLACE ALL]  [✕ CANCEL ALL]   [⟳ RESET]                          │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Tab 4 — 📊 INDICATORS (Multi-TF Matrix)

```
┌──┬──────────┬──────────┬────────────────┬────────────────┬───────────┬──────────┬──────┐
│TF│  TL Sup  │  TL Res  │  EMA Alignment │  SMA Alignment │ EMA Cross │ Pivot P  │Conf% │
├──┼──────────┼──────────┼────────────────┼────────────────┼───────────┼──────────┼──────┤
│M1│ 4521.30+ │ 4548.60- │ Bullish Array  │ Mixed          │ 9/21 BULL │ 4530.11  │ 72%  │
│M3│ 4519.80+ │ 4550.10- │ Bullish Array  │ Bullish Array  │ --        │ 4528.40  │ 68%  │
│M5│ Syncing  │          │                │                │           │          │      │
│  │  ...11 rows total...                                                               │
└──┴──────────┴──────────┴────────────────┴────────────────┴───────────┴──────────┴──────┘
```

---

## Tab 5 — 🔬 SMC + PATTERNS

```
LEFT HALF (440px) — SMC Structure per TF          RIGHT HALF (440px) — Patterns
┌──┬────────────┬─────────┬──────────────┬────────┐  ┌──┬──────────────────┬────────────────┐
│TF│ Structure  │ BOS/CHoCH│ Demand OB   │ FVGs   │  │TF│ Candle Pattern   │ Chart Pattern  │
├──┼────────────┼─────────┼──────────────┼────────┤  ├──┼──────────────────┼────────────────┤
│M1│ BULLISH ↑  │4530.11  │4518-4522     │ 2 unm  │  │M1│ Engulfing Bull   │ --             │
│H1│ BEARISH ↓  │4560.30  │--            │ 1 unm  │  │H1│ Pin Bar Bull 82% │ Flag Bull 71%  │
│  │  ...                                         │  │  │  ...                               │
└──┴────────────┴─────────┴──────────────┴────────┘  └──┴──────────────────┴────────────────┘
```

---

## Tab 6 — 📁 POSITIONS

```
┌────────┬──────┬──────┬──────────┬──────────┬──────────┬──────────┬──────────┬────┬─────┐
│ Ticket │ Type │ Lots │  Open    │ Current  │    SL    │    TP    │ Float PnL│ BE │ TSL │
├────────┼──────┼──────┼──────────┼──────────┼──────────┼──────────┼──────────┼────┼─────┤
│#123456 │ BUY  │ 0.05 │ 4520.10  │ 4530.80  │ 4500.00  │ 4560.00  │ +$53.50  │YES │ ON  │
│  No active positions (shown when empty)                                                  │
├────────┴──────┴──────┴──────────┴──────────┴──────────┴──────────┴──────────┴────┴─────┤
│  [ BREAK EVEN ALL ]   [ CLOSE ALL LONG ]   [ CLOSE ALL SHORT ]   [ !! PANIC CLOSE !! ]  │
└──────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Tab 7 — ⚙️ DASHBOARD (Control Hub)

```
┌─ LIVE PRICE HUB ──────────────────────────────────────────────────────────────────────────┐
│  BID: 4530.80  │  ASK: 4531.14  │  SPREAD: 34pts  │  TF: M1  │  TF SYNC: 11/11 ●        │
├─ TICK PRESSURE ───────────────────────────────────────────────────────────────────────────┤
│  Buy Ticks: 847  │  Sell Ticks: 391  │  Ratio: 68.4%  │  Bias: BULLISH                   │
│  [████████████████████████░░░░░░░░░░░░░░░░░░]  68%                                       │
├─ NEARBY KEY LEVELS ───────────────────────────────────────────────────────────────────────┤
│  DIR    PRICE      TF    SOURCE              DIST                                          │
│  RES    4548.60    H1    TL Resistance       +17.8 pips ↑                                 │
│  SUP    4521.30    M15   TL Support          -9.5 pips ↓                                  │
│  RES    4560.00    H4    Supply OB           +29.2 pips ↑                                 │
│  SUP    4518.20    H1    Demand OB           -12.6 pips ↓                                 │
│  ...up to 10 rows...                                                                       │
├─ QUANT CONFIDENCE ────────────────────────────────────────────────────────────────────────┤
│  Score: 71%  │  Signal: BUY  │  [████████████████████████░░░░░░░░░]  71%                 │
│  Auto-Trade: OFF  │  Circuit Breaker: CLEAR  │  Day P&L: +$0.00                           │
└───────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Toggle System Specification

Every TP/SL/TSL field follows this pattern:

```
  [ON ●] or [OFF ○]     [● PRICE  ○ PIPS]     [ value field ][−][+]
     ↑                         ↑                      ↑
  On/Off toggle          Mode toggle            Value with step buttons
  Click = flip           Click = flip           − = decrement, + = increment
```

**PRICE mode**: field shows decimal price (4 or 5 digits), step = 1 pip  
**PIPS mode**: field shows integer pips (e.g., "20"), step = 1 pip  
**OFF state**: all controls greyed out, dimmed text

---

## Level Tree Specification

```
  Global settings (apply to all new levels):
    Level Distance: [20] pips    — spacing between consecutive entry levels
    Auto-Align:  [ON ●]          — when ON: L(n) entry = L(n-1) TP1 price

  Per-level row:
    [Ln]  Entry:[price]  SL:[ON/OFF][PRICE/PIP][val]  TP1:[ON/OFF][PRICE/PIP][val]
          TP2:[ON/OFF][PRICE/PIP][val]  TP3:[ON/OFF][PRICE/PIP][val]
          TSL:[ON/OFF][FIXED/EMA][val]  │  Status:[PENDING/ACTIVE/HIT]
  
  Max levels: configurable (default Ln where n = 1..10)
  Buttons: [+ ADD LEVEL]  [− REMOVE LAST]  [▶ PLACE ALL]  [✕ CANCEL ALL]
```

---

## Questions for you to review before I code:

1. **Tab count**: 7 tabs (EXECUTE / STOP / LIMIT / INDICATORS / SMC+PAT / POSITIONS / DASHBOARD) — or should STOP + LIMIT be **sub-tabs inside one "ORDERS" tab** (keeping 6 total)?

2. **Panel side**: Current = left-upper. References use right-upper. Do you want it on the **right side** of the chart so it doesn't cover candles?

3. **Rendering engine**: I recommend switching to **object-based** (OBJ_LABEL + OBJ_RECTANGLE_LABEL, same as both references) — eliminates all CCanvas freezing issues permanently. Confirm?

4. **Level tree size**: Maximum how many levels (L1..Ln)? Suggest default 5, max 10.

5. **TP3**: Needed in level tree, or only TP1 + TP2?

Once you confirm the design, I will rebuild the complete UI from scratch in the `SK TRADE EA` folder only — no MetaQuotes folder will be touched.