# Awesome Trader™ — Risk Management Instructor Script

© 2026 Awesome Trader. All rights reserved.

Professional-coach English manuscript for **risk-management-slides.html**. Separate self-contained course; no earlier course is replaced or consolidated. **40 slides**. Titles, numbers, prompts, lab defaults and quiz keys below come from the final deck's actual slide data.

## Instructor preparation

Open the local HTML in a modern JavaScript-enabled browser. No internet, external assets or installation are required. Confirm the counter reads **1 / 40**. Keep this manuscript alongside the deck. Inspect labs on slides **6, 15, 28 and 35** and click **Reset lab** on each. Reset all five quizzes on slides **9, 17, 23, 30 and 38**. On slide **39**, keep **Show worked reasoning** closed until the independent attempt is complete.

Navigation: **Previous**, **Next**, the slide picker and seven module tabs. Outside buttons and form controls, Left / Right, Page Up / Page Down and Home / End navigate. **?** opens **How to use**; **Escape** closes it. Help contains keyboard focus until closed. Shortcuts pause in controls so values can be edited normally. **Fullscreen** depends on browser support and permission; if unavailable, an on-screen error directs the learner to the browser's fullscreen command. **Print all slides** prints every slide with default lab results, quiz keys and final worked reasoning. Do not distribute the print view as an unanswered assessment.

At narrow widths scroll vertically and scroll diagrams horizontally; focus a figure for keyboard scrolling. All diagrams are synthetic and unscaled. Notes, quiz answers and edited lab values remain only in this visit; reload loses them. Ask students to copy useful notes before closing. There is no save-notes or export-notes control. There are no live prices, orders, network requests or storage.

All figures are hypothetical. Do not solicit personal financial details or turn this workshop into an individual trading recommendation. Educational percentages are not prescriptions. Stop-market activation does not guarantee a fill; planned loss is not a hard maximum. Include spread, slippage, financing, commission and account-currency conversion when adapting a model. Verify actual platform trigger, contract and margin documentation separately. Do not imply coaching track records, guaranteed recovery or safe profits.

## Delivery guidance and timing

**Spoken script**, **Student prompt**, **Expected debrief** and **Transition** are spoken text. Timing, visual cues, run sheets and answer keys are instructor directions. Read naturally rather than reading every card mechanically. Coach time includes narration, demonstration and debrief; student time is additional, not double-counted. Timings are planning allowances, not recorded runtimes.

Coach delivery: **78.5 minutes**. Student activities: **63.25 minutes**. Teaching contact: **141.75 minutes**. Add **two 10-minute breaks**, after slides **17 and 30**. Total elapsed: **161.75 minutes**. Longer discussion may extend the session; module sittings can preserve the same slide order.

| Segment | Slides | Coach min | Student min | Contact min |
|---|---|---|---|---|
| Start | 1–2 | 3.5 | 1.5 | 5 |
| 01 · Understanding risk | 3–9 | 13.5 | 9.75 | 23.25 |
| 02 · Stops / trailing | 10–17 | 15.5 | 11.5 | 27 |
| 03 · Diversification | 18–23 | 11.5 | 6.75 | 18.25 |
| 04 · Risk / reward | 24–30 | 13.5 | 10.75 | 24.25 |
| 05 · Position sizing | 31–38 | 16.5 | 13.5 | 30 |
| Final rules | 39–40 | 4.5 | 9.5 | 14 |
| Breaks after 17 and 30 | — | — | — | 20 (not instruction) |

## Contents / slide index

1. Risk Management
2. How to Use This Workshop
3. Understanding Risk in Trading
4. Why Protecting Capital Is More Important Than Quick Profit
5. Drawdown and Recovery: Different Denominators
6. Lab · Drawdown Versus Recovery
7. Planned Loss Is Not a Hard Loss Cap
8. Write Rules Before the Outcome
9. Checkpoint · Understanding Risk
10. Stop Loss and Trailing Stop
11. Stop-Loss Placement by Volatility and Support/Resistance Levels
12. ATR: A Volatility Measure, Not a Direction Signal
13. Support and Resistance: State the Invalidation
14. Trailing Your Stop Loss to Lock In Profits
15. Lab · Long and Short Stop Paths
16. Stop Execution: Trigger, Order and Fill Are Different
17. Checkpoint · Stop Loss and Trailing Stop
18. Portfolio Diversification
19. Benefits of Diversification Across Asset Classes
20. Correlation and Shared Currency Exposure
21. Aggregate Stop Risk, Concentration and Leverage
22. The Disadvantages of Over-Diversification
23. Checkpoint · Portfolio Diversification
24. Risk-to-Reward Ratio (RRR)
25. How to Set Your Risk-to-Reward Ratio
26. Win Rate and Risk-to-Reward Ratio: How They Work Together
27. Cost-Aware Expectancy and Breakeven
28. Lab · Expectancy and Breakeven Win Rate
29. Realized RRR, Costs and Uncertain Estimates
30. Checkpoint · Risk-to-Reward Ratio
31. Position Size Calculation
32. Maximum Risk per Trade
33. How to Calculate the Right Position Size
34. Pips, Points, Ticks and Currency Conversion
35. Lab · Risk-Budget Lot-Size Calculator
36. Margin and Leverage Are Not Stop Risk
37. Rounding, Minimums and No-Trade Outcomes
38. Checkpoint · Position Size Calculation
39. Final Exercise · Write the Pre-Trade Rules
40. Close · Capital Before Profit

## Slide-by-slide manuscript

## 1. Risk Management

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 1. Point to “A discipline in its own right”, “Before every trade”, “Workshop, not advice”. 

**Spoken script**

“Welcome to Awesome Trader. Our subject is risk management as a discipline in its own right. A convincing market view does not decide how much capital should be exposed to it. That requires a separate process. We will begin with the nature of risk and the reason capital protection comes before quick profit. Then we will work through stop placement, trailing stops, diversification, reward relative to risk and position sizing. The sequence matters: the position size should follow the trade rationale and the chosen risk allowance, not the other way around. All examples are hypothetical and educational. Please do not disclose personal balances or open positions. Our objective is a set of rules applied before a trade, including the ability to reject a trade that does not fit those rules.”

**Student prompt**

“What decision must remain separate from confidence in an entry?”

**Expected debrief**

“The amount of capital exposed, the invalidation level and feasibility of the position size.”

**Transition**

“Next, we will connect this reasoning to how to use this workshop.”

## 2. How to Use This Workshop

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 1.5 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 2. Point to “Learn with four labs”, “Check understanding”, “Operate the deck”. 

**Spoken script**

“Treat this course as a decision workshop rather than a collection of preferred percentages. There is no universal risk percentage that makes every strategy appropriate. We will use numerical examples to make the mechanics visible, not to prescribe your allowance. The four labs are deliberately bounded: they do not model a broker account or place orders. We will change assumptions one at a time so that the effect is understandable. Module quizzes are learning checks, and their explanations matter more than a score. Your edited values and exercise notes remain only during this browser visit. Copy notes you want to retain. The print view includes worked examples and answer keys, so it is an instructor handout rather than a closed-book test. A browser can display a result precisely without making its assumptions realistic.”

**Student prompt**

“Name the order of the pre-trade decisions.”

**Expected debrief**

“State the trade invalidation, determine stop distance, apply a user-defined risk allowance, calculate size, then check execution and margin feasibility.”

**Transition**

“Next, we will connect this reasoning to understanding risk in trading.”

## 3. Understanding Risk in Trading

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 3. Point to “Market risk”, “Execution and liquidity”, “Behavior and exposure”. Describe the synthetic illustration as unscaled, not market data.

**Spoken script**

“When we say risk, do not picture only a red number beside one trade. Market movement is one source, but execution, liquidity and behavior can change the eventual result. A position may have a sensible stop level and still exit worse than planned after a gap. A trader may also increase exposure after a loss, making a sequence much more damaging than the original allowance suggested. Risk management therefore begins with identifying how loss can occur, not with claiming that every loss can be prevented. Think in layers: the trade hypothesis, the instrument specification, the portfolio context and the operating environment. Estimates should be treated as estimates. A historical range or win rate may be useful, but neither is a promise about the next observation or a crisis regime.”

**Student prompt**

“Give one risk that a chart stop alone cannot remove.”

**Expected debrief**

“Gap execution, liquidity, outages, correlated portfolio exposure or a behavioral rule violation.”

**Transition**

“Next, we will connect this reasoning to why protecting capital is more important than quick profit.”

## 4. Why Protecting Capital Is More Important Than Quick Profit

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 4. Point to “Opportunity requires capital”, “Losses compound asymmetrically”, “Protect the process”. 

**Spoken script**

“Capital is not merely a score. It is the resource that makes future decisions possible. The desire for a quick profit can tempt a trader to treat the next trade as a repair operation, but the market has no obligation to repair the account. A twenty percent decline leaves eighty percent of the starting balance. Returning to the starting balance then requires a twenty-five percent gain on what remains. We will calculate that relationship shortly. The practical lesson is not that every small loss is harmless or that every opportunity should be avoided. It is that risk should be chosen through a repeatable process before the emotional impact of an outcome. A loss does not justify enlarging the next position. Review the rationale, conditions and execution separately from the wish to get back to even.”

**Student prompt**

“Does losing 20% and then gaining 20% restore capital?”

**Expected debrief**

“No. A hypothetical $10,000 becomes $8,000 and then $9,600.”

**Transition**

“Next, we will connect this reasoning to drawdown and recovery: different denominators.”

## 5. Drawdown and Recovery: Different Denominators

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 5. Point to “Read the base”, “Percentage points versus percent”, “Boundary conditions”. 

**Spoken script**

“The recovery equation uses a loss fraction, so twenty-five percent becomes zero point two five. Divide that fraction by one minus itself. The result is one third, or approximately thirty-three point three three percent. Notice why: the dollar amount lost is unchanged, but the denominator for recovery is smaller. A move from a twenty percent loss to a twenty-five percent loss is five percentage points, not five percent relative growth in the loss measure. Those are different comparisons. At zero loss, the required recovery is zero. At a total loss, the denominator disappears because there is no remaining capital. We must not display a reassuring recovery percentage at that boundary. New funding would be a separate cash flow, not a return generated by the depleted balance.”

**Student prompt**

“Calculate recovery after a 50% loss and explain the denominator.”

**Expected debrief**

“100% on the remaining half; $5,000 must gain $5,000 to regain $10,000.”

**Transition**

“Next, we will connect this reasoning to lab · drawdown versus recovery.”

## 6. Lab · Drawdown Versus Recovery

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 3 min.

**Visual/demo cues:** Use Starting equity (USD) and Loss (%); click Reset lab. Demonstrate 0, 50, 90, 100 and blank input.

**Spoken script**

“Use the starting equity field and the loss percentage field. The defaults show ten thousand dollars and a twenty percent loss. We lose two thousand dollars, retain eight thousand and need a twenty-five percent gain on the remaining balance. Change the loss to fifty percent and observe the one hundred percent recovery requirement. Then try ninety percent: only one thousand dollars remains, so recovering nine thousand requires nine hundred percent. At one hundred percent the lab explicitly says that no finite recovery return exists without new capital. Reset the lab before the independent attempt. These values do not predict a future return or the time needed to recover. They simply show why the smaller base matters. Ask learners to explain the denominator aloud before they quote the recovery percentage.”

**Student prompt**

“Try 25%, then 100%, then blank the loss field.”

**Expected debrief**

“25% leaves $7,500 and requires 33.33%; 100% has no finite recovery; blank input must show an error.”

**Default control values**

- **Starting equity (USD):** 10000
- **Loss (%):** 20

**Default output:** Dollars lost: $2,000.00 · Remaining equity: $8,000.00 Required gain on remaining capital: 25.00%

**Transition**

“Next, we will connect this reasoning to planned loss is not a hard loss cap.”

## 7. Planned Loss Is Not a Hard Loss Cap

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 7. Point to “Planned stop loss”, “Residual risk”, “Risk allowance”. 

**Spoken script**

“We need a precise phrase throughout the course: planned stop loss. It is the monetary estimate produced by a chosen size, an assumed stop exit and modeled costs. It is not a hard cap on every possible loss. The difference is especially important around news, illiquid periods and gaps. A broker stop-market order becomes an instruction to execute after activation; it does not guarantee execution at the activation price. A stop-limit order adds a price constraint but may not execute at all. Neither label eliminates uncertainty. A slippage allowance can improve a plan without covering every event. We will let the user define the educational risk allowance and will reject infeasible sizes. That mechanical discipline is useful, but it does not certify the instrument or strategy as appropriate.”

**Student prompt**

“Why use the phrase planned maximum rather than guaranteed maximum?”

**Expected debrief**

“The modeled stop exit and costs may differ from actual execution; gaps and other residual risks remain.”

**Transition**

“Next, we will connect this reasoning to write rules before the outcome.”

## 8. Write Rules Before the Outcome

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 8. Point to “Three core rules”, “Optional broader constraints”, “After a loss”. 

**Spoken script**

“A rule is useful when it can guide a decision before the outcome is known. Write the risk allowance in both percentage and monetary terms. State why the stop level invalidates the trade or represents a chosen volatility allowance. Then derive the size from that distance, the contract specification and costs. If the calculated size is not tradable, the rule should permit no trade rather than force the broker minimum. Broader portfolio or daily rules can be sensible parts of a personal process, but we are not prescribing a complex system here. Keep the core logic clear. After a loss, distinguish a valid losing trade from a broken rule or a different execution result. Moving the stop farther away simply to postpone a loss is not the same decision that was assessed before entry.”

**Student prompt**

“What should happen if a valid stop requires an untradably small size?”

**Expected debrief**

“Reject the trade under the current allowance; do not force the minimum or widen the stop to avoid the loss.”

**Transition**

“Next, we will connect this reasoning to checkpoint · understanding risk.”

## 9. Checkpoint · Understanding Risk

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 1.5 min; student 3 min.

**Visual/demo cues:** Read all questions before revealing feedback. Select answers, discuss explanations, then demonstrate Reset quiz.

**Spoken script**

“Pause for the first learning check. Read each question, choose an answer and explain the denominator or assumption involved. The point is to identify the difference between protecting a decision process and claiming that risk disappears. Use Reset quiz if you want a fresh attempt. Treat a mistaken answer as a signal to revisit the relevant slide, not as evidence about a learner’s ability.”

**Student prompt**

“Answer all three questions independently before discussion.”

**Expected debrief**

“A 50% loss needs 100% recovery; stops do not guarantee fills; a minimum-size breach means no feasible trade.”

**Quiz answer key and explanations**

1. A $10,000 balance loses 50%. What gain on remaining capital restores it?

   A. 50%
   B. 100%
   C. 25%

   **Correct: B — 100%.** $5,000 remains; gaining $5,000 on $5,000 is 100%. The denominator is remaining capital.

2. What does a planned stop-risk allowance guarantee?

   A. The stop fill price
   B. The next trade will be profitable
   C. Neither; actual losses can exceed modeled stop risk

   **Correct: C — Neither; actual losses can exceed modeled stop risk.** The allowance constrains a model. Gaps, liquidity, slippage and unmodeled costs can make actual loss larger.

3. The broker minimum exceeds the planned risk allowance. What fits the rule?

   A. No feasible trade under current inputs
   B. Round up because it is only a minimum
   C. Remove the stop

   **Correct: A — No feasible trade under current inputs.** A risk ceiling cannot justify forcing an oversized minimum or abandoning the exit rationale.

Coach debrief: ask why each rejected choice conflicts with the definitions; feedback reveals the correct answer even after an incorrect selection. Answers persist when navigating away and back. **Reset quiz** clears every question in this module.

**Transition**

“Next, we will connect this reasoning to stop loss and trailing stop.”

## 10. Stop Loss and Trailing Stop

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 10. Point to “Initial stop”, “Trailing rule”, “Execution reality”. Describe the synthetic illustration as unscaled, not market data.

**Spoken script**

“A stop loss expresses the point at which we plan to exit an unsuccessful trade. A trailing stop adds a rule for adjusting that point after favorable movement. Before discussing distances, separate these roles. In our simplified model a long position begins with a stop below entry; a short position begins with a stop above entry. The trail can tighten but cannot loosen. Those are model assumptions, not a description of every platform feature. Real triggers may use bid, ask, last trade or another data source. Some trailing features operate on a server; others depend on a connected client. Tick size can also affect which levels are accepted. Read the instrument and order documentation. A line drawn on a chart is a planning aid, not proof that a particular order exists or will execute.”

**Student prompt**

“What makes a trailing rule different from moving a stop arbitrarily?”

**Expected debrief**

“It is predefined, follows favorable movement and does not loosen in this model.”

**Transition**

“Next, we will connect this reasoning to stop-loss placement by volatility and support/resistance levels.”

## 11. Stop-Loss Placement by Volatility and Support/Resistance Levels

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 11. Point to “Volatility approach”, “Structure approach”, “Size follows distance”. 

**Spoken script**

“There are at least two common ways to reason about a stop distance: recent volatility and market structure. ATR helps summarize range behavior. It does not say whether price will rise or fall, and its value depends on the data period and lookback. Support and resistance provide a different kind of reasoning: a hypothesis may stop making sense when price breaks a selected zone. Those zones are subjective, and different observers may draw them differently. Neither method is magic. The important connection is monetary: once the distance is justified, size must adapt to the allowance. If the valid stop becomes wider, we generally reduce size rather than pretend that the same size has the same risk. Do not select a convenient cash loss first and then label an arbitrary chart level as structure.”

**Student prompt**

“A valid stop doubles in distance. With unchanged budget and negligible costs, what happens to size?”

**Expected debrief**

“It halves; distance and size must be considered together.”

**Transition**

“Next, we will connect this reasoning to atr: a volatility measure, not a direction signal.”

## 12. ATR: A Volatility Measure, Not a Direction Signal

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 12. Point to “True range”, “Worked distance”, “Implementation checks”. 

**Spoken script**

“Let us make the volatility term concrete. True range takes the largest of the current high-to-low range and two distances from the previous close. That allows gaps to influence the measure. ATR then smooths those values using a chosen method. In our example, twelve pips multiplied by one point five gives eighteen pips. The arithmetic is straightforward; the choice of multiple is not a law of trading. A larger multiple may avoid some ordinary movement while creating a larger distance that requires a smaller size. A smaller multiple may be hit more frequently. Neither choice is justified by the number alone. Specify the timeframe, completed data and method. If you later recalculate ATR, do not let a larger value silently expand the original risk without an explicit reassessment.”

**Student prompt**

“Does ATR increasing mean price is more likely to rise?”

**Expected debrief**

“No. It indicates greater measured range volatility, not direction.”

**Transition**

“Next, we will connect this reasoning to support and resistance: state the invalidation.”

## 13. Support and Resistance: State the Invalidation

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 13. Point to “Long example”, “Short example”, “Explain the buffer”. 

**Spoken script**

“The structure examples are deliberately hypothetical. For the long, entry is one point one zero zero zero, with a selected support zone below it. A stop at one point zero nine eight zero sits below that zone and is twenty pips from entry under the stated convention. For the short, we use a resistance zone above entry and a stop at one point one zero two zero. The same twenty-pip distance now lies in the opposite direction. Ask why the zone was selected and why a buffer is appropriate. A buffer must not be presented as protection against every false break. It also does not remove spread or execution uncertainty. After choosing the level, calculate the monetary risk. If the size becomes infeasible, keep the rationale honest and reject the trade rather than relabeling a convenient closer level.”

**Student prompt**

“Why does the short stop sit above entry in this model?”

**Expected debrief**

“An upward adverse move invalidates the short; direction determines the correct stop side.”

**Transition**

“Next, we will connect this reasoning to trailing your stop loss to lock in profits.”

## 14. Trailing Your Stop Loss to Lock In Profits

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 14. Point to “Long rule”, “Short rule”, “Costs still matter”. 

**Spoken script**

“The phrase lock in profits needs care. A trailing stop can move an intended exit in a favorable direction, but the resulting fill and net profit remain uncertain. For a long, we track the highest favorable observed price and subtract the trail distance. We choose the greater of that candidate and the old stop so that the stop never loosens in this model. For a short, the direction reverses: we track the lowest favorable price, add the distance and choose the smaller stop. This is a mechanical example, not an optimal strategy. A tight trail can exit during ordinary noise; a wide trail gives back more favorable movement. Moving a stop to entry can still lose after costs or slippage. Use precise language: the trigger has improved, not that a guaranteed profit has been created.”

**Student prompt**

“What can make a stop at entry produce a net loss?”

**Expected debrief**

“Commission, spread, financing, conversion changes or a worse fill than the trigger.”

**Transition**

“Next, we will connect this reasoning to lab · long and short stop paths.”

## 15. Lab · Long and Short Stop Paths

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 4 min.

**Visual/demo cues:** Use Direction, Initial stop distance (pips) and Trail distance (pips). Show Short, trail 5, trail 40, zero and Reset lab.

**Spoken script**

“Select Long and retain the default distances. We begin at entry with the initial stop twenty pips below. At the first favorable observation, ten pips above entry, the fifteen-pip trail gives a candidate five pips below entry. At twenty-five pips above entry, the stop advances to ten pips above entry. It holds there on the retreat to eighteen. On the later move toward eight, our idealized continuous segment crosses the stop, so we show an exit at ten pips above entry. Select Short to mirror the path and the stop logic. This is not a replay of market data. We assume continuous movement between the displayed observations and an ideal fill at the trigger; a real gap could fill worse. Costs are excluded, so the reported gain is gross only.”

**Student prompt**

“Change Trail distance (pips) to 5, then 40; compare exits and reset.”

**Expected debrief**

“At 5 the trail exits with +20 gross pips; at 40 there is no stop hit on this path and final mark is +8 pips. A wider trail is not automatically better.”

**Default control values**

- **Direction:** long
- **Initial stop distance (pips):** 20
- **Trail distance (pips):** 15

**Default output:** Synthetic long path; offsets from entry in pips Observation Price offset Stop offset State 0 0.00 -20.00 Entry; initial stop 1 10.00 -5.00 Observed; stop holds or tightens 2 25.00 10.00 Observed; stop holds or tightens 3 18.00 10.00 Observed; stop holds or tightens 4 8.00 10.00 Crossed stop; ideal fill at trigger Ideal gross exit gain: 10.00 pips . No costs or slippage; not a guaranteed fill.

**Transition**

“Next, we will connect this reasoning to stop execution: trigger, order and fill are different.”

## 16. Stop Execution: Trigger, Order and Fill Are Different

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 16. Point to “Order semantics”, “Trigger and operation”, “Reassess, do not disguise”. 

**Spoken script**

“Three events are often collapsed into one sentence: a level is reached, an order is activated and an exit is filled. They are not the same event. A stop-market instruction generally seeks an available fill after activation, which may be worse than the trigger. A stop-limit instruction imposes a limit but may remain unfilled. The venue and broker rules must be checked rather than inferred from these simplified descriptions. Price feeds and trigger sides also matter. A chart line can look untouched while the relevant bid or ask has reached the activation condition. Trailing operation may depend on a running client or be handled remotely. Our lab removes these complications to teach the rule, but actual planning must bring them back. Do not treat an execution limitation as permission to abandon a pre-trade risk constraint.”

**Student prompt**

“What is the tradeoff of a stop-limit compared with a stop-market order?”

**Expected debrief**

“A price constraint can reduce unacceptable fills but introduces non-execution risk; neither assures a capped loss.”

**Transition**

“Next, we will connect this reasoning to checkpoint · stop loss and trailing stop.”

## 17. Checkpoint · Stop Loss and Trailing Stop

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 1.5 min; student 3 min.

**Visual/demo cues:** Read all questions before revealing feedback. Select answers, discuss explanations, then demonstrate Reset quiz.

**Spoken script**

“Use this checkpoint to explain the stop logic in plain English. The first question tests whether volatility is being mistaken for direction. The second asks which side is adverse for a short. The third checks whether a favorable trigger is being confused with guaranteed net profit. After choosing, read the explanation and connect it to one of the synthetic examples. Reset the quiz for a second independent attempt if useful.”

**Student prompt**

“Answer the questions and describe one limitation of the stop-path lab.”

**Expected debrief**

“ATR is nondirectional; a short initial stop is above entry; a breakeven trigger can still lose net.”

**Quiz answer key and explanations**

1. ATR rises. What does this alone establish?

   A. A bullish direction
   B. Greater measured range volatility
   C. A guaranteed safe stop multiple

   **Correct: B — Greater measured range volatility.** ATR measures ranges and gaps, not direction. Timeframe, lookback and smoothing affect its value.

2. For entry 1.1000, which is a correctly sided initial short stop in this model?

   A. 1.0980
   B. 1.1000
   C. 1.1020

   **Correct: C — 1.1020.** A short loses on an upward move; the modeled initial stop must be above entry, not at or below it.

3. A trailing stop reaches entry. Is net breakeven guaranteed?

   A. No; costs and execution can still produce loss
   B. Yes; entry and stop are equal
   C. Yes, if ATR was used

   **Correct: A — No; costs and execution can still produce loss.** Entry-level activation is not an assured fill and does not reimburse spread, commissions or financing.

Coach debrief: ask why each rejected choice conflicts with the definitions; feedback reveals the correct answer even after an incorrect selection. Answers persist when navigating away and back. **Reset quiz** clears every question in this module.

**Transition**

“Next, we will connect this reasoning to portfolio diversification.”

## 18. Portfolio Diversification

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 18. Point to “Exposure, not ticker count”, “Conditional benefit”, “Residual loss”. Describe the synthetic illustration as unscaled, not market data.

**Spoken script**

“Diversification is a portfolio question, not a counting exercise. Two positions with different names can still be sensitive to the same currency, industry or financing condition. Start by mapping the source of return and loss. Then ask whether the exposures are genuinely different under the scenario that concerns you. Imperfect correlation can reduce some concentration, but that relationship is conditional and can change. During stress, liquidity can disappear across markets and assets that previously moved differently can fall together. The lesson is not that diversification is useless. It is that its benefit should be described honestly rather than as a guarantee. A diversified label cannot neutralize excessive leverage. You still need position-level plans and a view of what the combined portfolio could experience when assumptions become less favorable.”

**Student prompt**

“Why might three different tickers represent one exposure?”

**Expected debrief**

“They can share the same sector, currency, rate sensitivity or broad risk factor.”

**Transition**

“Next, we will connect this reasoning to benefits of diversification across asset classes.”

## 19. Benefits of Diversification Across Asset Classes

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 19. Point to “Potential differences”, “Scenario dependence”, “Practical filters”. 

**Spoken script**

“Across asset classes, diversification can introduce genuinely different economic drivers. An equity claim, a bond cash-flow stream and a commodity contract are not the same instrument. But a category name is not enough to predict the direction of protection. Stocks and bonds may both decline under a rates or inflation shock. A commodity exposure may behave differently depending on supply, storage, contract maturity and the way the product is implemented. Cash-like holdings also have currency and counterparty considerations rather than being a universal absence of risk. Ask what the position actually owns or references, how it trades and which conditions can damage it. The benefit we seek is less dependence on one failure mechanism. We should not replace a familiar concentrated risk with several unfamiliar risks simply to claim a broader portfolio.”

**Student prompt**

“Name a scenario in which equities and bonds could both lose value.”

**Expected debrief**

“An unexpected inflation or interest-rate shock can pressure both; the magnitude depends on the instruments and starting valuations.”

**Transition**

“Next, we will connect this reasoning to correlation and shared currency exposure.”

## 20. Correlation and Shared Currency Exposure

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 20. Point to “FX example”, “Estimate carefully”, “Stress the explanation”. 

**Spoken script**

“Consider a long euro-dollar position and a long sterling-dollar position. They have different base currencies, but both include exposure against the US dollar. A sharp dollar strengthening can damage both. That common factor may be more important than their two ticker names. Historical correlation can help describe how returns moved together in a selected sample, but the result depends on timeframe, frequency and regime. A low estimate does not prove independence. Crisis relationships can differ substantially from ordinary periods. Rather than attaching a precise diversification benefit without evidence, test a scenario in words first. Which shared driver could hurt both? Could both be difficult to exit at the same time? This approach does not replace quantitative analysis; it prevents the statistic from being treated as a permanent physical property of the assets.”

**Student prompt**

“What common exposure can long EUR/USD and long GBP/USD share?”

**Expected debrief**

“Short USD and broader risk or rate factors; USD strengthening may hurt both.”

**Transition**

“Next, we will connect this reasoning to aggregate stop risk, concentration and leverage.”

## 21. Aggregate Stop Risk, Concentration and Leverage

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 21. Point to “Simple planned sum”, “Concentration test”, “Liquidity and leverage”. 

**Spoken script**

“Adding planned stop risks is useful as a simple bookkeeping step. If two positions each have a seventy-five-dollar modeled stop loss, their planned sum is one hundred fifty dollars. Do not rename that sum the worst possible portfolio loss. It depends on assumed fills and costs, and the same event may cause both exits to behave worse than expected. Shared factors and counterparties can also concentrate exposure that looks diversified on a watchlist. Look at gross positions as well as net positions because offsets may be incomplete, costly or unavailable when needed. Leverage and liquidity deserve a separate check. A portfolio can face funding pressure before its planned stop process finishes. The core lesson is that a position-level allowance and a portfolio-level exposure review answer different questions; one cannot stand in for the other.”

**Student prompt**

“Does the sum of planned stop losses cap a crisis loss?”

**Expected debrief**

“No. Correlated gaps, slippage, liquidity and funding can exceed the modeled sum.”

**Transition**

“Next, we will connect this reasoning to the disadvantages of over-diversification.”

## 22. The Disadvantages of Over-Diversification

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 22. Point to “Monitoring burden”, “Costs and diluted intent”, “No universal count”. 

**Spoken script**

“Over-diversification is not defined by a universal number of holdings. It is the point at which additional exposures create costs and complexity without enough useful benefit for the process. A learner may be able to monitor a small set carefully, while another process is designed for many instruments. The relevant question is what the extra position adds. Does it introduce a genuinely different driver? Can its contract and liquidity be understood? Does it duplicate something already owned? Small positions are not automatically wasteful, but their costs and monitoring burden still matter. Avoid the opposite oversimplification that a concentrated portfolio must be superior. Both concentration and excess complexity can be problems. Ask for evidence about the marginal change rather than defending a preferred number of tickers as a rule for everyone.”

**Student prompt**

“What would justify adding another instrument?”

**Expected debrief**

“A understood exposure with meaningful marginal diversification benefit after costs and monitoring burden.”

**Transition**

“Next, we will connect this reasoning to checkpoint · portfolio diversification.”

## 23. Checkpoint · Portfolio Diversification

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 1.5 min; student 3 min.

**Visual/demo cues:** Read all questions before revealing feedback. Select answers, discuss explanations, then demonstrate Reset quiz.

**Spoken script**

“Take a short independent pause for the diversification check. Choose the answer that describes exposure rather than an asset label. Explain why a shared dollar factor matters, why a stop-risk sum is not a hard bound and why a fixed ticker count is not the decision criterion. Use the feedback to revisit your own hypothetical exposure map. We are not evaluating anyone’s actual portfolio.”

**Student prompt**

“Answer all three questions and name a common factor.”

**Expected debrief**

“Different pairs can share USD exposure; planned totals are not worst-case bounds; marginal benefit and capacity matter.”

**Quiz answer key and explanations**

1. Long EUR/USD and long GBP/USD are automatically diversified because the names differ.

   A. True
   B. False: both can share short-USD exposure
   C. True if sizes are equal

   **Correct: B — False: both can share short-USD exposure.** A common dollar move can affect both. Different tickers do not establish different economic risks.

2. Two $75 planned stop risks imply a guaranteed $150 portfolio loss cap.

   A. Yes
   B. Only with different assets
   C. No; simultaneous execution can exceed the assumptions

   **Correct: C — No; simultaneous execution can exceed the assumptions.** The sum is a modeled scenario total. Gaps, slippage, funding and liquidity can exceed it.

3. How many assets is always optimal?

   A. No universal count; assess marginal benefit and capacity
   B. Exactly five
   C. As many as the platform offers

   **Correct: A — No universal count; assess marginal benefit and capacity.** Costs, duplicated exposure, knowledge and monitoring capacity determine whether another position helps.

Coach debrief: ask why each rejected choice conflicts with the definitions; feedback reveals the correct answer even after an incorrect selection. Answers persist when navigating away and back. **Reset quiz** clears every question in this module.

**Transition**

“Next, we will connect this reasoning to risk-to-reward ratio (rrr).”

## 24. Risk-to-Reward Ratio (RRR)

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 24. Point to “Risk:reward notation”, “Reward/risk multiple”, “Target versus realized”. 

**Spoken script**

“Risk-to-reward language is often ambiguous, so we will make the convention explicit. When we write one to two, the first number is risk and the second is reward. If the initial gross price risk is one hundred dollars and the gross target is two hundred dollars, the reward divided by risk is two. Both expressions describe the same example, but the order must not be silently reversed. We will also distinguish a target multiple from a realized average win. A strategy can target two R and still realize less because of partial exits, trailing decisions, costs or failed execution. Define what one R includes before comparing reports. Our introductory notation uses gross initial price risk. The expectancy lab then models costs separately and reports net conditional outcomes to avoid double counting.”

**Student prompt**

“Translate risk:reward 1:3 into a reward/risk multiple.”

**Expected debrief**

“3.0 gross; it does not imply three units of realized net profit per winning trade.”

**Transition**

“Next, we will connect this reasoning to how to set your risk-to-reward ratio.”

## 25. How to Set Your Risk-to-Reward Ratio

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 25. Point to “Reasoned levels”, “Worked target”, “Feasibility”. 

**Spoken script**

“An attractive ratio is not a substitute for a plausible trade. Start with the stop rationale and a target that fits the market hypothesis and holding horizon. If you move the target farther away merely to turn one-to-one into one-to-three, you have changed the event that must occur for success. Its probability may be lower. In the simple example, twenty pips of gross risk and forty pips of gross reward produce a one-to-two risk-to-reward ratio. Costs reduce the net reward and increase the net loss when modeled separately. Compare like with like: gross levels for the setup, net outcomes for an expectancy estimate. The best numerical label is not necessarily the most defensible plan. A valid assessment can reject a target as unrealistic even when the displayed ratio appears impressive.”

**Student prompt**

“Why is a more distant target not a free improvement?”

**Expected debrief**

“It can lower the probability of a win and change the holding, volatility and execution requirements.”

**Transition**

“Next, we will connect this reasoning to win rate and risk-to-reward ratio: how they work together.”

## 26. Win Rate and Risk-to-Reward Ratio: How They Work Together

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 26. Point to “Gross expectancy”, “Cost-free breakeven”, “Evidence quality”. 

**Spoken script**

“Win rate and payoff size must be interpreted together. Suppose average gross winners are twice average gross losers. Without costs, a win probability of one third is the mathematical breakeven point. That does not mean a one-third estimate from a small sample proves a strategy can break even in future conditions. A high win rate can coexist with negative expectancy if occasional losses are large. A low win rate can coexist with positive expectancy if average wins are sufficiently large, but long losing sequences and execution demands still matter. The formula is a weighted average of outcomes, not a guarantee for the next trade. Use observed average wins and losses for evidence when available. Target distances are useful planning inputs but cannot be automatically substituted for realized outcome statistics.”

**Student prompt**

“Can a 70% win rate still have negative expectancy?”

**Expected debrief**

“Yes, if average losses and costs outweigh average wins; the rate alone is insufficient.”

**Transition**

“Next, we will connect this reasoning to cost-aware expectancy and breakeven.”

## 27. Cost-Aware Expectancy and Breakeven

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 27. Point to “Separate common cost”, “Net outcomes”, “No double counting”. 

**Spoken script**

“We now include a common cost charged once on every completed trade. Keep the definitions explicit: W and L are gross conditional averages, and c is not yet included in them. Expected net outcome is probability times W, minus loss probability times L, minus c. We can instead express the same model using a net winner of W minus c and a net loser magnitude of L plus c. Setting the weighted result to zero gives the cost-aware breakeven rate. If the averages were already net, subtracting c again would charge the same cost twice. This lab assumes a common cost on winners and losers; a more detailed model may need different conditional costs. If the modeled net winner is nonpositive, even winning every trade cannot produce strictly positive expectancy. We must report that limitation instead of presenting an ordinary feasible threshold.”

**Student prompt**

“With W=$200, L=$100 and c=$10, what is the breakeven win rate?”

**Expected debrief**

“110 / 300 = 36.67%; net winner $190 and net loser magnitude $110.”

**Transition**

“Next, we will connect this reasoning to lab · expectancy and breakeven win rate.”

## 28. Lab · Expectancy and Breakeven Win Rate

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 4 min.

**Visual/demo cues:** Use Average gross win, Average gross loss, Common round-trip cost and Win rate (%). Show 30%, costs 0/200/210, zero loss and Reset lab.

**Spoken script**

“Read the labels before editing. Average gross win is two hundred dollars, average gross loss magnitude is one hundred dollars, and the common round-trip cost is ten dollars. At a forty percent win rate, the calculation is eighty dollars of weighted gross wins minus sixty dollars of weighted gross losses minus ten dollars of cost. Net expectancy is ten dollars per trade under these assumptions. The breakeven win rate is approximately thirty-six point six seven percent. Change win rate to thirty percent and the result becomes minus twenty dollars. Then set cost to two hundred dollars. A winning trade now nets zero, so no probability produces strictly positive expectancy. Reset the lab for the student attempt. None of these inputs is a verified performance estimate; their purpose is to teach coherent cost accounting.”

**Student prompt**

“Try cost $0, then $210; try loss $0 and a blank field.”

**Expected debrief**

“Cost zero gives 33.33% breakeven; $210 makes net reward negative and no feasible profitable rate; zero gross loss or blank input is invalid.”

**Default control values**

- **Average gross win (USD):** 200
- **Average gross loss magnitude (USD):** 100
- **Common round-trip cost (USD):** 10
- **Win rate (%):** 40

**Default output:** Gross risk:reward 1:2.00 · Reward/risk multiple 2.00 Net winner $190.00 · Net loser magnitude $110.00 · Net expectancy $10.00 / trade Breakeven win rate: 36.67% Separate common cost is charged once per completed trade; do not subtract it again from already-net outcomes.

**Transition**

“Next, we will connect this reasoning to realized rrr, costs and uncertain estimates.”

## 29. Realized RRR, Costs and Uncertain Estimates

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 29. Point to “Realized average payoff”, “Estimate uncertainty”, “Decision discipline”. 

**Spoken script**

“Return to the distinction between target and realized reward. A position may begin with a two-R target but exit in pieces, trail out early or incur substantial costs. The observed average winning trade may therefore differ from the initial target. Record results under one net accounting convention and keep the initial plan separately. A small sample can produce a positive estimate that does not survive a new regime or more realistic execution. Even an accurate positive expectancy estimate would not remove losing sequences or tail events. Position size and available capital still matter. Do not use a positive number from the lab as permission to enlarge risk. It describes one model under selected assumptions. A disciplined response can be to gather better evidence or stand aside when the assumptions are not sufficiently supported.”

**Student prompt**

“Why should a 2R target not automatically become averageWin=2R in an analysis?”

**Expected debrief**

“Actual exits, failed targets, partials, costs and slippage determine realized average wins.”

**Transition**

“Next, we will connect this reasoning to checkpoint · risk-to-reward ratio.”

## 30. Checkpoint · Risk-to-Reward Ratio

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 1.5 min; student 3 min.

**Visual/demo cues:** Read all questions before revealing feedback. Select answers, discuss explanations, then demonstrate Reset quiz.

**Spoken script**

“Work through the three questions using the stated gross and net conventions. Translate the ratio before calculating. For the cost question, show how the cost increases the loss magnitude and reduces the winner. For the final question, avoid inventing a usable probability when the best modeled outcome is already negative. Read each explanation and use Reset quiz if you want to repeat the calculation without the feedback.”

**Student prompt**

“Solve the checkpoint without using the lab first.”

**Expected debrief**

“1:2 means reward/risk 2; cost-aware breakeven is 36.67%; nonpositive net reward has no strictly profitable feasible rate.”

**Quiz answer key and explanations**

1. Risk:reward 1:2 means which reward/risk multiple?

   A. 0.5
   B. 2.0
   C. 1.0

   **Correct: B — 2.0.** Risk is first in 1:2. Dividing reward by risk gives 2, before costs under this convention.

2. W=$200, L=$100 and common cost=$10. Breakeven win rate?

   A. 33.33%
   B. 40%
   C. 36.67%

   **Correct: C — 36.67%.** Net win is $190 and net loss magnitude $110. Breakeven is 110/(190+110)=36.67%.

3. Gross W=$200 and common cost=$210. Can some feasible win rate give positive expectancy?

   A. No; even every winner nets −$10
   B. Yes, at 90%
   C. Yes, if risk:reward is written differently

   **Correct: A — No; even every winner nets −$10.** Net reward is negative. With nonnegative loss magnitude, no probability from 0 to 1 gives strictly positive expectancy.

Coach debrief: ask why each rejected choice conflicts with the definitions; feedback reveals the correct answer even after an incorrect selection. Answers persist when navigating away and back. **Reset quiz** clears every question in this module.

**Transition**

“Next, we will connect this reasoning to position size calculation.”

## 31. Position Size Calculation

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 31. Point to “Inputs before size”, “Model result”, “Separate feasibility”. 

**Spoken script**

“Position sizing brings the earlier decisions into a tradable quantity. Start with account equity and a chosen allowance, then the reasoned stop distance. Add the value of a price movement for the contract and the relevant cost assumptions. Only then calculate size. The result should be reduced to a valid lot increment without exceeding the modeled allowance. If the valid minimum is already too large, the answer is no feasible trade under the current inputs. This is not an error to conceal by rounding upward. A separate margin check asks whether the proposed exposure can be funded under the hypothetical specification. It does not define the loss at a stop. Keep these questions distinct: what is the modeled exit loss, what is the gross exposure, and what funding or execution conditions can interrupt the plan?”

**Student prompt**

“What should determine lot size: confidence or the pre-trade risk inputs?”

**Expected debrief**

“The defined allowance, stop distance, movement value, costs and valid contract grid.”

**Transition**

“Next, we will connect this reasoning to maximum risk per trade.”

## 32. Maximum Risk per Trade

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 32. Point to “Budget formula”, “Not a prescription”, “Keep the boundary clear”. 

**Spoken script**

“Our educational default uses a risk allowance of zero point seven five percent of ten thousand dollars. Multiply ten thousand by zero point seven five and divide by one hundred to obtain seventy-five dollars. We choose this value to demonstrate the calculation, not to recommend a percentage. There is no fixed one-percent or two-percent rule that is universally suitable. Account conditions, strategy uncertainty, correlated exposure and tail risk can change what is appropriate, and some situations may call for no trade. Define the equity measure you use and do not confuse balance with current equity when open positions affect it. The allowance is a modeled planning boundary for one position. It does not promise that the actual account loss cannot exceed that amount or that a sequence of such positions is safe.”

**Student prompt**

“Convert $12,000 equity and an illustrative 0.5% allowance to dollars.”

**Expected debrief**

“A $60 modeled budget; it is not a recommended risk setting.”

**Transition**

“Next, we will connect this reasoning to how to calculate the right position size.”

## 33. How to Calculate the Right Position Size

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 33. Point to “Cost-aware formula”, “Worked default”, “Verify the proposal”. 

**Spoken script**

“This formula separates variable and fixed charges. A cost that grows with lot size belongs in the denominator, together with stop distance times value per pip. A fixed charge belongs outside that product and is subtracted from the budget before division. The extra adverse-pip allowance is also charged per lot through the pip value. With our defaults, twenty stop pips plus two allowance pips times ten dollars gives two hundred twenty dollars per lot. Add seven dollars per lot of round-trip charges to obtain two hundred twenty-seven. After subtracting the one-dollar fixed charge from the seventy-five-dollar allowance, divide seventy-four by two hundred twenty-seven. The raw size is approximately zero point three two five nine nine one lots. Downward rounding to a zero point zero one step gives zero point three two, with modeled loss seventy-three dollars and sixty-four cents.”

**Student prompt**

“Why must the fixed $1 not be multiplied by lot size?”

**Expected debrief**

“It applies once per trade; per-lot costs scale with lots. Mixing the two changes the risk calculation.”

**Transition**

“Next, we will connect this reasoning to pips, points, ticks and currency conversion.”

## 34. Pips, Points, Ticks and Currency Conversion

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 34. Point to “Hypothetical FX specification”, “Do not generalize blindly”, “Other assets”. 

**Spoken script**

“The ten-dollar pip value is not a universal property of trading. It comes from a specific hypothetical specification: a USD account, euro-dollar quotation, one hundred thousand euros per standard lot and a pip of zero point zero zero zero one dollars per euro. Multiply the contract units by that price increment and obtain ten dollars per pip per lot. A platform point may be a smaller increment than a pip. Other quote currencies require conversion into the account currency, and that conversion can change before the stop is executed. Futures use tick value and contract count; shares or some other products use units and price distance. Product multipliers and broker grids matter. Check actual documentation before adapting the formula. Our calculator remains intentionally limited to the stated synthetic EUR/USD example.”

**Student prompt**

“Would you reuse $10/pip/lot automatically for every FX pair or CFD?”

**Expected debrief**

“No. Verify contract units, pip/tick convention, quote currency, multipliers and account-currency conversion.”

**Transition**

“Next, we will connect this reasoning to lab · risk-budget lot-size calculator.”

## 35. Lab · Risk-Budget Lot-Size Calculator

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 3 min; student 6 min.

**Visual/demo cues:** Inspect all labels. Show edited equity/risk; minimum 0.50; free margin 100; wrong-side stop 1.1020 for Long; non-grid step 0.03 with min 0.01; Reset lab.

**Spoken script**

“This calculator exposes the assumptions instead of hiding them in a recommended size. Read the direction, entry and stop first. The long default yields twenty pips because entry exceeds stop by zero point zero zero two zero. Then inspect equity, allowance, value per pip and both cost types. The default result is zero point three two lots and seventy-three dollars sixty-four cents of modeled loss. The hypothetical margin calculation uses one hundred thousand units per lot, the entry quote and thirty-to-one leverage. It reports approximately one thousand one hundred seventy-three dollars thirty-three cents of required margin, separately from planned loss. Reduce risk to zero point zero one percent to show no feasible trade after the fixed charge. Reduce free margin to one hundred dollars to show a funding rejection. Reset before students attempt their edited scenario.”

**Student prompt**

“Change equity to $12,000, risk to 0.5% and keep all other defaults.”

**Expected debrief**

“Budget $60; raw size 59/227≈0.259912; rounded 0.25 lots; planned loss $57.75; margin about $916.67. Reset afterward.”

**Default control values**

- **Direction:** long
- **Account equity (USD):** 10000
- **Chosen risk (%):** 0.75
- **Entry price (USD/EUR):** 1.1
- **Stop price (USD/EUR):** 1.098
- **Value per pip per lot (USD):** 10
- **Extra adverse allowance (pips):** 2
- **Round-trip variable cost (USD/lot):** 7
- **Fixed cost (USD/trade):** 1
- **Lot step:** 0.01
- **Minimum lots:** 0.01
- **Maximum lots:** 10
- **Hypothetical leverage (x:1):** 30
- **Available free margin (USD):** 3000

**Default output:** Stop distance 20.00000 pips · Budget $75.00 · Raw lots 0.32599119 Downward-rounded proposal 0.32000000 lots · Planned loss including allowances $73.64 USD notional $35,200.00 · Hypothetical initial margin $1,173.33 Risk and hypothetical initial margin checks pass; actual execution can exceed planned loss. Loss estimate is not a hard cap. Extra pips cover only the entered allowance; avoid counting the same spread/commission twice. Margin uses the hypothetical 100,000-unit EUR/USD contract, not a broker schedule.

**Transition**

“Next, we will connect this reasoning to margin and leverage are not stop risk.”

## 36. Margin and Leverage Are Not Stop Risk

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 36. Point to “Exposure example”, “Different from loss”, “Real-world limitations”. 

**Spoken script**

“Compare the two dollar figures carefully. Seventy-three dollars sixty-four cents is the modeled loss at the selected stop under the stated allowances. One thousand one hundred seventy-three dollars thirty-three cents is a hypothetical initial margin requirement for thirty-five thousand two hundred dollars of notional exposure at thirty-to-one leverage. They answer different questions. Margin is not a maximum loss and not the amount the position is guaranteed to lose. It is a funding requirement under a simplified rule. Actual schedules can depend on product, account, existing exposures, netting and stressed conditions. Funding pressure or liquidation may occur before an intended stop exit. Our lab reports a failed margin check explicitly rather than shrinking size behind the scenes. A user would need a fresh, explicit assessment to choose a different size or instrument.”

**Student prompt**

“Can a position have small planned stop risk but large notional exposure?”

**Expected debrief**

“Yes. Stop distance and lot size define the modeled loss; leverage and notional define different exposure and funding quantities.”

**Transition**

“Next, we will connect this reasoning to rounding, minimums and no-trade outcomes.”

## 37. Rounding, Minimums and No-Trade Outcomes

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 2 min; student 0.75 min.

**Visual/demo cues:** Use the slide picker to select 37. Point to “Round down”, “Reject infeasible inputs”, “Do not silently clamp”. 

**Spoken script**

“Rounding is part of risk management, not presentation formatting. In our example, the raw size is between zero point three two and zero point three three lots. The valid downward choice is zero point three two. Rounding to the nearest increment would select zero point three three and exceed the seventy-five-dollar modeled allowance. A maximum size can reduce the result, but the calculator should disclose that constraint. A minimum size cannot justify increasing it beyond budget. We also validate the grid: this lab assumes valid sizes are integer multiples of the step, and minimum and maximum must match that convention. Brokers may use different specifications, which require a different validated model. Invalid or unrepresentable inputs should produce clear errors. They must not become zeroes, unlimited positions or success-shaped outputs.”

**Student prompt**

“Calculate modeled loss for 0.33 lots under the default denominator and fixed cost.”

**Expected debrief**

“0.33×227+1=$75.91, above the $75 budget; nearest rounding would breach the plan.”

**Transition**

“Next, we will connect this reasoning to checkpoint · position size calculation.”

## 38. Checkpoint · Position Size Calculation

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 1.5 min; student 3 min.

**Visual/demo cues:** Read all questions before revealing feedback. Select answers, discuss explanations, then demonstrate Reset quiz.

**Spoken script**

“Use the default formula to answer the first question. Then consider a minimum that is larger than the risk-constrained result. Finally explain margin as collateral under a funding rule rather than a loss limit. Each answer should contain a short reason, not just a number. Reset the quiz if you want to repeat without seeing the explanation. We will bring all five modules together in the final exercise next.”

**Student prompt**

“Answer the checkpoint and show the $0.91 breach from rounding up.”

**Expected debrief**

“0.32 lots gives $73.64; a forced minimum is rejected; margin is not a loss cap.”

**Quiz answer key and explanations**

1. Budget $75; fixed $1; variable risk $227/lot; step 0.01. Which size fits?

   A. 0.33 lots
   B. 0.32 lots
   C. 0.34 lots

   **Correct: B — 0.32 lots.** 74/227≈0.325991; down to 0.32 gives $73.64. 0.33 gives $75.91 and breaches the budget.

2. Risk-constrained size is 0.02 lots but minimum is 0.05. What should the calculator report?

   A. 0.05 because it is required
   B. 0.03 as a compromise
   C. No feasible trade under these inputs

   **Correct: C — No feasible trade under these inputs.** The valid minimum cannot be forced upward into a risk breach. Change the plan explicitly or reject the trade.

3. Initial margin tells you which quantity?

   A. Collateral under a funding rule, not maximum loss
   B. Guaranteed maximum loss
   C. The correct stop distance

   **Correct: A — Collateral under a funding rule, not maximum loss.** Margin, notional and modeled stop risk are separate. Leverage can amplify exposure and liquidation risk.

Coach debrief: ask why each rejected choice conflicts with the definitions; feedback reveals the correct answer even after an incorrect selection. Answers persist when navigating away and back. **Reset quiz** clears every question in this module.

**Transition**

“Next, we will connect this reasoning to final exercise · write the pre-trade rules.”

## 39. Final Exercise · Write the Pre-Trade Rules

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 3 min; student 9 min.

**Visual/demo cues:** Keep Show worked reasoning closed. Allow 9 minutes for a written plan. Reveal, compare denominators and discuss both no-trade variants.

**Spoken script**

“Write a pre-trade plan using only the hypothetical information shown. You have ten thousand dollars of equity and a chosen educational allowance of zero point seven five percent. The long entry is one point one zero zero zero and the selected support zone lies below it. Explain why the proposed stop is beyond that zone and why the buffer is an assumption rather than a guarantee. Derive size from the stop and costs rather than from conviction. Report the gross target ratio and distinguish it from the net outcome scenarios. Check margin separately. Then identify a shared exposure that would need review if another dollar pair were already open. Include a clear no-trade rule for an infeasible minimum, incorrect stop side or insufficient funding. Work independently before revealing the reasoning; the purpose is a coherent process, not a recommendation to trade.”

**Student prompt**

“Draft the plan in the notes box. Then explain how minimum 0.50 or free margin $100 changes feasibility.”

**Expected debrief**

“Default 0.32 lots and $73.64 planned loss; gross target $128, common fees $3.24, net target $124.76, net conditional ratio≈1.694; no minimum/funding override.”

**Full worked reasoning / final exercise debrief**

Budget = $10,000 × 0.75% = $75. The long stop 1.0980 is below the selected support zone; its buffer is hypothetical and subjective. Distance = 20 pips. Variable loss allowance = (20 + 2) × $10 + $7 = $227/lot. Fixed cost = $1. Raw lots = 74/227 ≈ 0.325991; round DOWN to 0.32. Planned loss = $73.64, not a guaranteed cap. Gross target distance = 40 pips; risk:reward = 1:2, reward/risk = 2. Gross target gain = $128; common round-trip fees = 0.32 × $7 + $1 = $3.24; net target scenario = $124.76. Loss scenario includes the extra 2 adverse pips and common fees = $73.64. Net conditional reward/loss ≈ 1.694 and breakeven ≈ 37.12% only if these are actual conditional averages in a two-outcome model; target distances alone do not establish that. The extra adverse allowance is loss-specific here, not a second common expectancy cost. Notional = $35,200; hypothetical initial margin = $1,173.33, below $3,000 free margin. Margin is not stop risk. Review shared short-USD exposure, liquidity, conversion and platform triggers. Minimum 0.50 lots is infeasible: $114.50 modeled loss exceeds budget. Free margin $100 fails the separate funding check; no hidden resizing. A wrong-side stop, unsupported grid, unknown contract value or unmodeled critical execution condition requires rejection or explicit reassessment before entry.

Ask students to distinguish the gross 1:2 target from the cost-aware net scenario ratio. Neither target distance nor the calculator establishes a measured win probability. Verify that the loss-only 2-pip allowance is not subtracted again as a common cost from the target win. Discuss the hypothetical support zone's subjectivity and the possibility of a worse exit. Keep the answer a planning exercise, not an instruction to execute.

**Transition**

“Next, we will connect this reasoning to close · capital before profit.”

## 40. Close · Capital Before Profit

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

**Timing:** coach 1.5 min; student 0.5 min.

**Visual/demo cues:** Use the slide picker to select 40. Point to “Before entry”, “Before execution”, “After the outcome”. 

**Spoken script**

“The course ends with a sequence, not a preferred percentage. Protect capital by making the risk decision before the outcome can pressure you. State the maximum planned allowance, justify the stop, verify the contract and costs, and derive a feasible size by rounding downward. Review the portfolio and funding context separately. A target ratio and a positive expectancy model can help organize the discussion, but neither guarantees profit or suitability. After the trade, compare actual fills and charges with the assumptions, and distinguish a valid loss from a process failure. Do not enlarge the next position to repair the balance or widen a stop simply to avoid realizing a loss. A disciplined no-trade result is part of the process. Thank you for working through Risk Management with Awesome Trader.”

**Student prompt**

“State the three core pre-trade rules without quoting a universal percentage.”

**Expected debrief**

“User-defined maximum planned risk; stop placed for a stated reason; size derived from both with contract/cost checks.”

**Transition**

“Keep the checklist and the assumptions together whenever you review a hypothetical trade.”

## Lab run sheets: valid cases, invalid cases and boundaries

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

### Slide 6 — Drawdown Versus Recovery

1. Click **Reset lab**. $10,000 equity and 20% loss give $2,000 lost, $8,000 remaining and 25% recovery.
2. Set **Loss (%)** to 25: $2,500 lost, $7,500 remaining, 33.33% recovery. Set 50: $5,000 remaining and 100% recovery. Set 90: $1,000 remaining and 900% recovery.
3. Set loss to 0: zero loss and zero recovery. Set 100: zero capital and “no finite recovery return without new capital.” This is not a 100% recovery gain.
4. Blank a field, enter negative equity, negative loss or loss 101: explicit error. Extremely large or tiny values can be unrepresentable; no fabricated result is substituted.
5. Debrief the denominator. A change from 20% loss to 25% loss is 5 percentage points, or a 25% relative increase in the loss percentage. The recovery gain uses remaining equity. Reset.

### Slide 15 — Long and Short Stop Paths

1. Click **Reset lab**. Long; initial 20 pips; trail 15. Entry offset 0, initial stop −20. Price +10 moves stop to −5; +25 moves it to +10; +18 holds it; the segment toward +8 crosses +10. Ideal gross exit +10 pips.
2. Select **Short**. The path mirrors: 0, −10, −25, −18, −8. Initial stop +20; then +5; then −10; trigger at −10 gives +10 gross pips.
3. Long and trail 5: stop at +5 then +20; retreat from +25 to +18 crosses +20, giving +20 gross pips. Long and trail 40: stop remains at −20 after +10, tightens to −15 after +25, then holds; no exit, final gross mark +8 pips.
4. Zero/negative initial or trail distance, blank or nonfinite fields: explicit error. Restore defaults.
5. State all assumptions: fixed entry 1.1000, pip 0.0001, synthetic observations, continuous segments, favorable-observation activation, no intrasegment gaps/spread/costs, ideal trigger fill. The table stops after exit. There is no live replay, configurable market path or broker trailing emulation.
6. Real bid/ask triggers, tick rounding, feed differences, connection state and slippage can change outcomes. A wider trail is not automatically better and entry-level stops can lose net.

### Slide 28 — Expectancy and Breakeven

1. Reset: W=$200, L=$100, c=$10 and p=40%. E=$10/trade; net W=$190, net loss magnitude=$110; breakeven=110/300=36.67%; gross risk:reward=1:2; reward/risk=2.
2. Set **Win rate (%)** to 30: E=$60−$70−$10=−$20/trade.
3. Reset and set cost to 0: net W=$200, net L=$100; breakeven 33.33%, E at 40%=$20.
4. Cost 200: net winner zero; no feasible strictly profitable rate, although 100% wins exactly breaks even. Cost 210: net winner −$10, no feasible strictly profitable rate, even 100% wins loses.
5. Win rate 0 and 100 are valid. Gross win/loss zero or negative, negative cost, rate outside 0–100, blank/nonfinite input or overflowing outcome arithmetic are invalid. Reset.
6. W and L exclude the common cost; c applies once per completed trade. If using already-net averages, do not subtract c again. Different conditional costs require their own model. Estimates and targets are not verified averages or future probabilities.

### Slide 35 — Risk-Budget Lot-Size Calculator

1. Reset. Long entry 1.1000, stop 1.0980; 20 pips. B=$75; variable denominator=(20+2)×10+7=$227/lot; fixed F=$1. Raw=74/227≈0.32599119; down to 0.32 lots. Planned loss=$73.64, below $75. Notional=$35,200; hypothetical initial margin=$1,173.33; $3,000 free margin passes.
2. Change **Account equity (USD)** to 12000 and **Chosen risk (%)** to 0.5. Budget $60; raw 59/227≈0.25991189; down to 0.25 lots; planned loss=$57.75; notional=$27,500; margin=$916.67. Reset.
3. Select **Short**, change stop to 1.1020: same distance, size and margin. Long stop 1.1020, short stop 1.0980, or stop equal to entry: explicit wrong-side error. Prices must lie on the hypothetical 0.00001 tick grid.
4. Set risk to 0.01%: budget $1 equals fixed costs; no feasible trade. With defaults except risk 0.02%: budget $2, raw 1/227≈0.004405; down to zero, below minimum; no feasible trade. No minimum-size override.
5. Set minimum to 0.50 with defaults: raw risk size is smaller; no feasible trade. Forcing 0.50 would model $114.50 loss. Set maximum to 0.20 and minimum 0.01: explicitly maximum-limited 0.20 lots, planned loss $46.40, margin $733.33. This is a disclosed downward constraint.
6. Set free margin to 100: risk-sized 0.32 proposal remains visible, but no feasible trade under the hypothetical margin rule. The calculator does not silently resize. Set free margin equal to the exact computed margin: equality passes; slightly less fails.
7. Invalid: blank/nonfinite fields; nonpositive equity/entry/stop/pip value/step/min/max/leverage; risk ≤0 or >100; negative extra pips/per-lot cost/fixed cost/free margin; min>max; min/max not integer multiples of step; entry/stop off tick; unrepresentable intermediate values. Zero cost allowances and zero free margin are valid inputs (zero free margin fails funding).
8. Step 0.03 with minimum 0.01 and maximum 10 is an invalid grid. The model uses n×step, not a broker-specific shifted grid. Steps below 0.00000001 and grid counts above 1 billion are explicitly unsupported, not approximated.
9. With per-lot cost and fixed cost zero, extra pips zero, defaults otherwise: raw 0.375; downward 0.37 lots; planned loss $74. Never nearest-round to 0.38.
10. Contrast 0.33 default lots: $75.91 modeled loss breaches budget. The implementation rechecks the inequality after rounding; it never adds an epsilon to allow an upward breach.
11. Hypothetical USD-account EUR/USD only: 100,000 EUR/lot; pip 0.0001; ten dollars/pip/lot assumption. The user-supplied pip value must match the actual specification if adapted. USD notional for margin uses entry quote and the fixed contract; leverage is illustrative. Other symbols, account currencies, multipliers and netting rules need a different verified model. Conversion and financing can change realized loss.
12. Extra pips are an adverse execution allowance in this loss estimate. If entry/stop inputs already include spread, do not add the same spread again. Per-lot charges are common round-trip dollars/lot; fixed charges occur once. The allowances are not actual broker fees and do not cap gaps. Reset after the run sheet.

## Final assessment rubric

Awesome Trader™ · © 2026 Awesome Trader. All rights reserved.

Accept a plan only if the learner states the allowance without presenting it as universally recommended, gives a correct-side reasoned stop, derives the size with fixed and variable costs separated, rounds down, rejects an infeasible minimum, checks margin separately, distinguishes gross target from net scenario outcomes and explicitly acknowledges execution and correlation limitations. Ask for correction rather than rewarding a plausible-looking number with incoherent definitions.

**Expected final core rules, spoken:** “Before entry, I define maximum planned risk for the position, place a stop for a stated reason, and derive a feasible size from that allowance and stop distance with contract and cost checks. If the minimum, funding or required execution assumptions do not fit, I do not force the trade.”

© 2026 Awesome Trader. All rights reserved.
