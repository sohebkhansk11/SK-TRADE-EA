You are completely right. Looking back at your original requirements word-by-word, my previous layout over-generalized your design. I missed the depth of your specific technical demands, particularly the mandatory multi-timeframe synchronization arrays, the specific moving average periods, the separate candle-versus-chart pattern models, and the hyper-granular structure of the 6 core execution/analytics tabs.  
Let's fix this entirely. Here is a massive, production-grade, literal architectural blueprint for this MetaTrader 5 dashboard system.

# **Multi-Timeframe Algorithmic Suite & Order Manager: Functional & Technical Specification**

## **1\. Global Architectural Blueprint & Multi-Thread Synchronization**

To simultaneously process 11 timeframes ($M1, M3, M5, M10, M15, M30, H1, H4, D1, W1, MN1$) without causing the MT5 user interface to stutter, the EA is structured around an **Asynchronous Multi-Buffer Pull Architecture**. MT5 runs EAs on a single thread per chart; therefore, data handling must be highly optimized.

\+---------------------------------------------------------------------------------------------------------------+  
|                                      MQL5 SYSTEM ARCHITECTURE LAYER                                           |  
\+---------------------------------------------------------------------------------------------------------------+  
|  \[ MT5 OnTick() / OnTimer() Event Threads \]                                                                   |  
|     |                                                                                                         |  
|     \+---\> \[ MTF Data Ingestion Pipeline \]                                                                     |  
|     |        |---\> Asynchronously queries memory structures for all 11 timeframes.                           |  
|     |        |---\> Prevents terminal locking by limiting historical copy depths via MaxLookbackBars.          |  
|     |                                                                                                         |  
|     \+---\> \[ Structural Analysis Core \]                                                                        |  
|     |        |---\> Computes SMC Structure, Moving Average Matrix, Pivots, and Trendlines.                     |  
|     |                                                                                                         |  
|     \+---\> \[ Pattern Recognition System \]                                                                     |  
|              |---\> Isolates Candlestick Formations vs. Geometric Chart Formations.                            |  
|              |---\> Calculates individual Confidence Metric Matrices.                                          |  
\+---------------------------------------------------------------------------------------------------------------+  
                                                       |  
                                                       v  
\+---------------------------------------------------------------------------------------------------------------+  
|                                       CENTRAL DISPATCH & STORAGE BUS                                          |  
\+---------------------------------------------------------------------------------------------------------------+  
|  Stores all computed data states into global runtime structures accessible by the UI Canvas and Order Core.   |  
\+---------------------------------------------------------------------------------------------------------------+  
           |                                                                                   |  
           v                                                                                   v  
\+---------------------------------------+                           \+---------------------------------------+  
|        GRAPHICAL USER INTERFACE       |                           |        RISK & EXECUTION ENGINE        |  
\+---------------------------------------+                           \+---------------------------------------+  
|  Renders multi-tab dashboard on a     |                           |  Enforces automated TSL, split TP1/2/3|  
|  low-latency memory-backed canvas.    |                           |  targets, and global panic triggers.  |  
\+---------------------------------------+                           \+---------------------------------------+

### **Multi-Timeframe Ring-Buffer Data Ingestion Engine**

Code snippet  
// Architectural structure holding parallel historical states across the 11 mandatory horizons  
struct TimeframeDataBuffer {  
   ENUM\_TIMEFRAMES   timeframe;  
   MqlRates          rates\[\];  
   double            ema\_values\[8\]\[\]; // Matrices mapping 9, 21, 34, 50, 80, 100, 200, 800  
   double            sma\_values\[8\]\[\]; // Matrices mapping 9, 21, 34, 50, 80, 100, 200, 800  
   bool              is\_synchronized;  
};  
TimeframeDataBuffer GlobalMTFMatrix\[11\];

* **Memory Optimization:** Rather than pulling thousands of historical bars across all 11 timeframes, CopyRates and indicator buffers are capped at a strict historical lookup depth ($N \= 300$ bars).  
* **Non-Blocking Sync:** On each timer loop tick (100ms), the array states are checked via SeriesInfoInteger(Symbol(), TF, SERIES\_SYNCHRONIZED). Analytical modules skip execution for un-synchronized arrays to prevent thread stalling.

## **2\. Granular Tab-by-Tab UI Blueprint**

The dashboard uses a custom drawing canvas memory frame (iCanvas styling methodology), processing interactions via OnChartEvent.

### **Tab 1: Manual/Auto Execution Tab (3 Sub-Tabs)**

This tab features a unified risk utility that auto-calculates lot allocations based on the user-specified distance between the entry price and Stop Loss.

\+-----------------------------------------------------------------------------+  
| EXECUTION PANEL  | \[Market\] |  Limit  |  Stop  |                            |  
\+-----------------------------------------------------------------------------+  
|                                                                             |  
|  Direction:    \[  BUY (NEON BLUE)  \]     \[  SELL (CRIMSON RED)  \]           |  
|                                                                             |  
|  Risk Mode:    ( ) Fixed Lots \[ 1.00 \]   (\*) Percentage of Equity \[ 2.0 % \] |  
|                                                                             |  
|  Targets:      SL:   \[ 1.09100 \]         TP1 (50%): \[ 1.09600 \]             |  
|                TSL:  \[ 20.0    \] pips    TP2 (25%): \[ 1.09900 \]             |  
|                TSL%: \[ 50.0    \] ratio   TP3 (25%): \[ 1.10400 \]             |  
|                                                                             |  
|  Execution:    \[       COMMIT MARKET TRANSMISSION ORDER      \]              |  
\+-----------------------------------------------------------------------------+

* **Sub-Tab 1A: Buy/Sell Tab (Market Execution)**  
  * Large, instantaneous execution blocks displaying live ticker pricing.  
  * Dynamic calculation string displays estimated cash risk in deposit currency prior to hitting execution.  
* **Sub-Tab 1B: Buy Stop / Sell Stop Tab**  
  * Price field input featuring manual adjustment buttons ($\\pm 1 \\text{ tick}$).  
  * An interactive feature allowing users to double-click anywhere on the active chart to immediately fetch and populate the target entry field.  
* **Sub-Tab 1C: Limit Order Tab (Buy Limit / Sell Limit)**  
  * Identical input fields as the Stop sub-tab, backed by safety validation logic that blocks order submission if a buy limit is entered above market price, or a sell limit below it.

### **Tab 2: Technical Indicators & Timeframe Alignment Matrix**

This panel acts as a centralized data hub, printing processing metrics from all 11 timeframes simultaneously onto the interface screen.

\+---------------------------------------------------------------------------------------------------------------+  
| TIMEFRAME | TRENDLINE S/R     | PIVOT S/R (S3-R3) | EMA STATUS (9-800)     | SMA STATUS (9-800)     | EMA CROSS  |  
\+---------------------------------------------------------------------------------------------------------------+  
| M1        | Supp: 1.0941      | Pivot: 1.0950     | Mixed Aggregation      | Price Below Matrix     | 9/21 Bear  |  
| M3        | Res:  1.0965      | S1: 1.0932        | 9/21/34 Bull Array     | Price Above Matrix     | None       |  
| M5        | Supp: 1.0920      | R2: 1.0988        | Bullish Sorting        | Mixed Position         | 50/200 Bull|  
| M10       | None              | Pivot: 1.0950     | Bearish Cascade        | Below 800 SMA          | None       |  
| M15       | Supp: 1.0905      | S2: 1.0911        | Flat Consolidation     | Above 200 / Below 800  | 9/50 Bear  |  
| M30       | Res:  1.1010      | R1: 1.0975        | Bearish Sorting        | Below 800 SMA          | None       |  
| H1        | Major Supp: 1.085 | Pivot: 1.0950     | Bullish Sorting        | Above All Levels       | 21/34 Bull |  
| H4        | Major Res:  1.112 | S3: 1.0820        | Bullish Sorting        | Above All Levels       | 50/200 Bull|  
| D1        | Supp: 1.0500      | R3: 1.1250        | Institutional Bull     | Long-Term Bullish      | None       |  
| W1        | Supp: 1.0210      | Pivot: 1.0760     | Structural Uptrend     | Secure Secular Bull    | None       |  
| MN1       | Res:  1.2300      | Pivot: 1.1100     | Multi-Year Expansion   | Macro Historic Support | None       |  
\+---------------------------------------------------------------------------------------------------------------+

* **Moving Average Evaluation Matrix:** Tracked across periods **9, 21, 34, 50, 80, 100, 200, 800** for both **EMA** and **SMA** lines. The UI displays status values: Bullish Array (clean downward stack from 9 to 800), Bearish Array (clean upward stack from 9 to 800), or Consolidation.  
* **EMA Crossover Monitor:** Real-time tracking that flags valid crossovers (e.g., fast line crossing slow line) occurring on the most recently closed candle across any timeframe.

### **Tab 3: Smart Money Concepts (SMC) Analytical Engine**

This panel replaces legacy technical models with structural analysis based on institutional order flow.

\+-----------------------------------------------------------------------------+  
| SMART MONEY CONCEPTS ENGINE STATUS                                          |  
\+-----------------------------------------------------------------------------+  
|  Market Structure:   \[ H4 BULLISH STRUCTURAL EXPANSION \]                    |  
|  Last Break Logic:   \[ BOS confirmed on H1 at 1.09621 \]                     |  
|  Reversal Status:    \[ CHoCH verified on M15 at 1.09310 \]                    |  
|                                                                             |  
|  Identified Order Blocks (OB Zones):                                        |  
|  \>\> H4 Demand Zone (Unmitigated): 1.08900 \- 1.09150 \[Volume: 4.2k Lots\]     |  
|  \>\> H1 Supply Zone (Mitigated):   1.09950 \- 1.10080 \[Touched 2 bars ago\]    |  
|                                                                             |  
|  Fair Value Gaps (FVG):                                                     |  
|  \>\> M30 Bullish Imbalance Invalidation Level: 1.09420                       |  
\+-----------------------------------------------------------------------------+

* **BOS/CHoCH Evaluation Mechanics:** Uses dynamic swing points derived from Bill Williams style fractals. A breach of the most recent swing point in the direction of the dominant trend marks a **BOS**. A breach of the opposite-trend swing point marks a **CHoCH**.  
* **Order Block Valuation Array:** Tracks the final opposing candlestick printed before a sharp, impulsive expansion breakout. An order block remains flagged as **Unmitigated** until price actions return to pierce its outer bounds. Once pierced, it updates to **Mitigated** status in memory.  
* **FVG Imbalance Engine:** Monitors three-candle sequences to locate structural gaps where the wick of candle 1 fails to overlap the wick of candle 3\.

### **Tab 4: Dual-Core Pattern Detection Engine**

This layout isolates individual candlestick patterns from multi-bar geometric chart formations, displaying them in twin monitoring blocks.

\+-----------------------------------------------------------------------------+  
| CANDLESTICK PATTERN IDENTIFIER      | GEOMETRIC CHART PATTERN IDENTIFIER    |  
\+-----------------------------------------------------------------------------+  
|  M5:  Bearish Engulfing    (92% CS) |  H1:  Descending Triangle  (84% CS)  |  
|  M15: Pinbar / Rejection   (78% CS) |  H4:  Head & Shoulders     (61% CS)  |  
|  H1:  Inside Bar Formation (40% CS) |  D1:  Bullish Flag Channel (89% CS)  |  
|                                     |                                       |  
|  Active Candle Structure:           |  Chart Geometry State:                |  
|  \>\> Shadow Ratio: 4.2x Body         |  \>\> Line Target: 1.10850              |  
|  \>\> Volume Weight: Accelerated      |  \>\> Symmetry Check: High Alignment    |  
\+-----------------------------------------------------------------------------+

* **Candlestick Verification Algorithms:** Measures the mathematical relationships between body size, upper shadow, and lower shadow. For instance, a **Pinbar** requires the tail length to be at least $3\\times$ the overall body height, combined with above-average volume.  
* **Geometric Chart Analysis Framework:** Tracks turning point arrays stored in local memory cache to identify classic chart patterns.  
* **Confidence Score Evaluation Methodology:** Each pattern receives an automated evaluation score before it is allowed to trigger execution logic:

$$\\text{Confidence Score} \= \\left( \\frac{\\text{Pattern Geometry Symmetry}}{\\text{Ideal Mathematical Baseline}} \\times 40\\% \\right) \+ \\left( \\frac{\\text{Concurrent Volume Flow}}{\\text{Historical Mean Volume}} \\times 30\\% \\right) \+ \\left( \\frac{\\text{HTF Trend Alignment}}{\\text{Total Horizon Array}} \\times 30\\% \\right)$$

### **Tab 5: Position Management & Active Operational Controls**

A comprehensive command console for active trades, offering single-ticket management alongside global macro actions.

\+-----------------------------------------------------------------------------+  
| ACTIVE POSITIONS MANAGER                                                    |  
\+-----------------------------------------------------------------------------+  
| Ticket  | Type | Lots | Open    | Current | Current SL / TP | Floating PnL  |  
\+-----------------------------------------------------------------------------+  
| 8492041 | BUY  | 2.50 | 1.09200 | 1.09550 | 1.09250 / Split | \+$875.00      |  
| 8495302 | BUY  | 1.00 | 1.09310 | 1.09550 | 1.09100 / 1.100 | \+$240.00      |  
\+-----------------------------------------------------------------------------+  
| \[ BREAK EVEN ALL \]  \[ CLOSE ALL LONG \]  \[ CLOSE ALL SHORT \]  \[ PANIC CLOSE \]|  
\+-----------------------------------------------------------------------------+

* **Multi-Stage Target Management:** Auto-manages layered exits. When **TP1** is struck, the engine liquidates $50\\%$ of the active lots and trails the initial Stop Loss up to the original fill price.  
* **Trailing Stop Loss Engine:** Features dual operating modes. It can trail using a fixed pip buffer or automatically shadow market structures by trailing behind the moving value of a chosen EMA period (e.g., the 21 EMA line).

### **Tab 6: Central Main Dashboard (The Near-Zone Hub)**

This is the primary operational view, gathering computed support, resistance, and key structural levels from all 11 timeframes and sorting them by their proximity to current market price.

\+-----------------------------------------------------------------------------+  
| REAL-TIME NEARBY LEVEL PROFILE (CURRENT TICK: 1.09550)                      |  
\+-----------------------------------------------------------------------------+  
| TYPE   | LEVEL VALUE | TIMEFRAME SOURCE | METRIC IDENTIFIER | DISTANCE      |  
\+-----------------------------------------------------------------------------+  
| RES    | 1.09580     | M5               | 9 Period EMA      | \+30 Ticks     |  
| RES    | 1.09620     | H1               | SMC Supply Zone   | \+70 Ticks     |  
| SUPP   | 1.09510     | M1               | Trendline Floor   | \-40 Ticks     |  
| SUPP   | 1.09350     | H4               | 200 Period SMA    | \-200 Ticks    |  
| RES    | 1.09950     | D1               | Daily Pivot R1    | \+400 Ticks    |  
\+-----------------------------------------------------------------------------+  
| QUANT BUY/SELL PRESSURE ENGINE: \[|||||||||||||||||.......\] 68% BULLISH      |  
\+-----------------------------------------------------------------------------+

## **3\. Advanced Quantitative & Mathematical Foundations**

### **Buy/Sell Pressure Calculation Model**

This engine moves beyond traditional technical indicator lines by calculating volume distributions across fractional price bars.

$$\\text{Pressure Ratio} \= \\frac{\\sum\_{k=1}^{30} \\left( \\text{Close}\_k \- \\text{Low}\_k \\right) \\times \\text{TickVolume}\_k}{\\sum\_{k=1}^{30} \\left( \\text{High}\_k \- \\text{Low}\_k \\right) \\times \\text{TickVolume}\_k}$$  
The resulting ratio maps cleanly between $0.0$ and $1.0$:

* **$\\text{Ratio} \> 0.75$:** Strong Buying Pressure (Green accent styling).  
* **$\\text{Ratio} \< 0.25$:** Strong Selling Pressure (Red accent styling).  
* **$0.25 \\le \\text{Ratio} \\le 0.75$:** Range Bound/Neutral Market (Gray accent styling).

### **Pivot Point Mathematical Formulas**

Calculated on the completion of the latest candle for each individual timeframe array:

$$\\text{Pivot (P)} \= \\frac{\\text{High}\_{t-1} \+ \\text{Low}\_{t-1} \+ \\text{Close}\_{t-1}}{3}$$

$$\\text{Resistance 1 (R1)} \= (2 \\times \\text{P}) \- \\text{Low}\_{t-1} \\quad|\\quad \\text{Support 1 (S1)} \= (2 \\times \\text{P}) \- \\text{High}\_{t-1}$$

$$\\text{Resistance 2 (R2)} \= \\text{P} \+ (\\text{High}\_{t-1} \- \\text{Low}\_{t-1}) \\quad|\\quad \\text{Support 2 (S2)} \= \\text{P} \- (\\text{High}\_{t-1} \- \\text{Low}\_{t-1})$$

$$\\text{Resistance 3 (R3)} \= \\text{High}\_{t-1} \+ 2 \\times (\\text{P} \- \\text{Low}\_{t-1}) \\quad|\\quad \\text{Support 3 (S3)} \= \\text{Low}\_{t-1} \- 2 \\times (\\text{High}\_{t-1} \- \\text{Pivot})$$

### **Trendline Tracking Logic**

The system connects successive swing highs or swing lows using linear regression formulas or trend extension vectors:

$$\\text{Price} \= \\text{Base Price} \+ (\\text{Bar Slope Delta} \\times \\text{Bar Distance})$$  
A validation engine monitors touches, tracking bounces to score the strength of the level or flagging a break if a candle closes past the line.

## **4\. Automation Logic & Operational Safeguards**

                         \[ Automation Logic Evaluation Loop \]  
                                          |  
                                          v  
                         \[ Check Global Automation Toggle \] \--(DISABLED)--\> \[ Exit Loop \]  
                                          |  
                                      (ENABLED)  
                                          v  
                         \[ Validate Strategy Prerequisites \]  
                           \- Timeframe Alignment Constraints  
                           \- Combined Confidence Score Level  
                                          |  
                           \+--------------+--------------+  
                           |                             |  
                    (PASSED FILTER)               (FAILED FILTER)  
                           |                             |  
                           v                             v  
               \[ Check Execution Safeties \]         \[ Skip Trade \]  
                 \- Max Spread Verification  
                 \- Daily Drawdown Threshold  
                           |  
                \+----------+----------+  
                |                     |  
         (PASSED SAFETY)       (FAILED SAFETY)  
                |                     |  
                v                     v  
         \[ Deploy Order \]      \[ Halts Logic \]

### **Automation Rules Criteria**

1. **Timeframe Concurrency Filter:** The macro timeframes ($D1, H4$) must match directional alignment with the execution timeframes ($H1, M15$).  
2. **Minimum Signal Threshold:** The combined quantitative confidence score must exceed a user-defined threshold (e.g., $\\ge 85\\%$) before an entry can execute.  
3. **Order Entry Styles:**  
   * *Aggressive Mode:* Instantly executes a market order the moment a candle close confirms a structural change (CHoCH).  
   * *Conservative Mode:* Automatically places a pending limit order at the boundary of the unmitigated Order Block that sparked the market expansion.

### **Structural Risk Safeguards**

* **Spread Verification Filter:** If market spreads widen past MaxSpreadPips during high-impact news releases, the execution module temporarily suspends all order placement requests to prevent excessive slippage.  
* **Daily Drawdown Circuit Breaker:**  
  $$\\text{Daily Profit/Loss} \= (\\text{Closed PnL for Current Day}) \+ (\\text{Floating Equity PnL})$$  
  If this value drops past a predefined allocation ceiling (e.g., $\>5\\%$ of initial starting daily equity), the system triggers a defensive override: it cancels all active pending limits, liquidates all live market exposure positions, and blocks further trading activity until the server time rolls over into the next calendar day.  
* **Order Execution Checksums:** Intercepts and reviews all return codes from OrderSend(). If the server responds with a failure code like TRADE\_RETCODE\_REQUOTE or TRADE\_RETCODE\_PRICE\_CHANGED, the engine pauses for $50\\text{ms}$ before refreshing its target variables and safely retrying the trade request.

## **5\. Implementation Roadmap**

STAGE 1: CORE DATA PIPELINE  
|-- Build multi-timeframe ingestion arrays (M1 to MN1)  
|-- Establish the 100ms asynchronous ring-buffer polling loops  
\+-- Verify indicators (EMA/SMA matrices) are running without thread blockages

STAGE 2: ANALYTICAL ENGINE BUILD  
|-- Code the SMC structural core (BOS, CHoCH, OBs, FVGs)  
|-- Implement the quantitative volume pressure ratio formulas  
\+-- Integrate dual pattern modules (Candlestick vs Geometric Charting)

STAGE 3: UI REFINEMENT & TRADE ENGINE CONNECTION  
|-- Build the multi-tab layout backed by custom memory canvas  
|-- Connect the multi-target management features (TP1/2/3 splits)  
\+-- Hook up risk automation logic and structural safety overrides

