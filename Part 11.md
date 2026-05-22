You have just diagnosed one of the most common causes of death for high-frequency trading bots. Yes, you should absolutely bypass the layered TP1/TP2/TP3 scaling for the HFT mode.  
When you are hunting micro-moves of $0.50 to $2.50 on XAU/USD, splitting targets is a mathematically and structurally flawed approach. Here is exactly why your instinct to switch to an "All-In, All-Out" liquidation model is correct, and how we should architect it.

### **The Structural Problem with Split-Targets in HFT**

* **The Latency Drag:** In MQL5, every partial close requires an asynchronous network request (OrderSend()) to the broker server. If you try to execute three separate partial closes during a 600-millisecond volatility spike, your TP2 and TP3 requests will almost certainly suffer from requotes or severe slippage.  
* **The Spread/Commission Penalty:** HFT margins are razor-thin. If you split a 1.0 lot trade into three parts, you are paying the spread/commission drag three times on the exit, eating directly into your $0.50 price delta profit.  
* **The Target Paradox:** In a $1.00 move, setting a TP1 at $0.30, TP2 at $0.60, and TP3 at $1.00 means your earliest targets are so close to the entry that normal market "breathing" (tick fluctuation) will prematurely trigger them, ruining your Risk-to-Reward ratio.

### **The "All-In, All-Out" HFT Liquidation Engine**

For the HFT engine to survive the chaotic microstructure of gold, we must manage the entire lot size under a single ticket and use a ruthless, dynamic liquidation mechanism.  
**1\. The Single-Ticket Execution**  
When the $M1$ gap is tight and the Tick Catcher registers a massive imbalance (e.g., $\>75\\%$ buying pressure), the bot fires a single, unified block order. There are no pending limit exits (TPs) sent to the broker.  
**2\. The Micro-Trailing Shadow (The Lock)**  
Instead of static targets, the bot engages an aggressive virtual trailing stop managed strictly in terminal memory (not on the broker's server, to hide your intent and reduce network lag).

* Once the trade pushes into profit by a micro-threshold (e.g., $+0.50$ on gold), the virtual SL instantly snaps to Entry \+ Commission Break-Even.  
* From there, it trails the price tick-by-tick at a violently tight distance (e.g., $0.25$ behind the Bid/Ask), locking in profit as the spike extends.

**3\. The Tick-Decay Panic Switch (The Eject Button)**  
This is where the engine becomes elite. Because we are tracking single-bar pressure, we don't even need to wait for price to hit the trailing stop.

* If the trade is live and floating in profit, the EA continuously monitors the active tick volume.  
* If the order flow suddenly dies—for example, Buying Pressure drops from $80\\%$ down to $40\\%$ in the span of 10 ticks—the engine recognizes the momentum is exhausted.  
* It triggers an **Instant Market Liquidation**, dumping the entire position at the current Bid/Ask before the price action even has a chance to reverse and hit the trailing stop.

### **Segregating the Logic**

This creates a beautiful, bifurcated execution desk within the code:

* **HFT Mode ($\\Delta \< 2.0 \\times M1 \\text{ ATR}$):** Single ticket. All-in, All-out. Managed purely by memory-based micro-trailing and tick-pressure decay. Focuses on execution speed and minimizing network calls.  
* **Scalp Mode ($\\Delta \\ge 2.0 \\times M5 \\text{ ATR}$):** Multi-ticket. TP1 / TP2 / TP3 scaling deployed. Focuses on capturing structure-to-structure swings, securing partial profits at MTF hurdles, and letting runners shadow the EMAs.

To build this "All-In, All-Out" trailing liquidation efficiently in MQL5, do you want the virtual trailing stop to follow a fixed micro-pip distance, or should it dynamically expand and contract based on the real-time volatility of the active $M1$ candle?