# Awesome Trader™ — Technical Analysis Instructor Script

© 2026 Awesome Trader. All rights reserved.

Word-for-word coaching manuscript for **technical-analysis-slides.html**. This manuscript is separate from Trading Foundations and does not replace or alter either deck. Slide numbers and titles below are extracted from the current deck's actual slide data in rendered order.

## Instructor preparation

Open the local HTML deck in a JavaScript-enabled browser; no internet or installation is required to teach it. Keep this manuscript in a separate window / printed copy. Confirm the counter shows **74 slides** and reset the four labs and seven quizzes before the session. Read the worked exercise in advance, but keep **Show worked reasoning** closed when students first attempt slide 73.

Use a screen / projector large enough for chart labels. At narrow widths, scroll the page vertically and chart figures horizontally; focus a figure for arrow-key scrolling. The slide selector jumps to an exact slide; module tabs jump to overviews. Previous / Next and keyboard navigation work outside form controls; press **?** for help and **Escape** to close. Fullscreen depends on the browser, with a browser-control fallback. Print exports all slides with ownership, quiz solutions and default lab calculations; printed quizzes therefore reveal answers and should be treated as instructor handouts.

Have learners use paper or their own notes for calculations and explanations. The deck's lab inputs, quiz answers and exercise notes persist only in memory during the visit; reloading loses them. There is no save-notes or export-journal button. Ask students to copy their final notes manually before closing.

All figures are **synthetic schematics**, unless a lab explicitly calculates from supplied synthetic inputs. Do not invent historical dates, win rates, institutional identities or prices on unnumbered chart axes. Candle shapes and spacing are illustrative. This is education, not individual advice, an execution service, a credential claim or a guarantee. Do not invite disclosure of balances or personal positions. If asked what to buy, redirect to explaining the hypothetical process and uncertainty.

## Delivery guidance and timing

Text under **Spoken script**, **Student prompt**, **Debrief** and **Transition** is intended to be delivered aloud. **Visual/demo cues**, tables and run sheets are instructor directions; do not read them mechanically. Narration usually fits within the coach time at a measured pace; that allowance also includes pointing, calculation explanations and short comprehension checks. Never imply a chart tool predicts with certainty.

Approximate planned **coach delivery: 154 minutes**; **student activities / answer pauses: 108 minutes**; total teaching contact **262 minutes (4 hours 22 minutes)**. Add **three 10-minute breaks** after slides **19, 41 and 59**: 292 minutes (4 hours 52 minutes) elapsed. These are planning estimates, not a recorded runtime. Questions can extend them.

For two sittings, end the first after slide 41 and begin the second at slide 42 with a two-minute verbal review (additional time). For one sitting, preserve all pauses and breaks rather than rushing the arithmetic. The scripts can also be used module by module; resume with the relevant overview and the previous module's core limitation.

| Segment | Slides | Coach min | Student activity min | Contact min |
|---|---|---|---|---|
| Start | 1–2 | 3 | 1 | 4 |
| Charts and timeframes | 3–10 | 17.5 | 13.5 | 31 |
| Basic price action | 11–19 | 19.5 | 14.5 | 34 |
| Candlestick patterns | 20–29 | 19.5 | 11.5 | 31 |
| Chart patterns | 30–41 | 23.5 | 13.5 | 37 |
| Indicators and oscillators | 42–59 | 37.5 | 23.5 | 61 |
| Fibonacci and Elliott waves | 60–65 | 13.5 | 11.5 | 25 |
| Profiles and volume | 66–71 | 11.5 | 7.5 | 19 |
| Repeatable process | 72–74 | 8.5 | 11.5 | 20 |
| Breaks (not instruction) | After 19, 41, 59 | — | — | 30 |

## Contents / slide index

1. Technical analysis of financial markets
2. How to learn this course
3. Charts and timeframes
4. Types of trading charts
5. Candlestick anatomy: OHLC, body and wicks
6. Lab · build a valid candle
7. Trading timeframes: fit the trading style
8. Multiple timeframe analysis
9. Forex trading hours and sessions
10. Checkpoint · charts and timeframes
11. Basic price action trading
12. Support and resistance
13. Supply and demand trading
14. Trendlines from swing highs and lows
15. Market environment: ranges versus trends
16. Price reactions: pullback and breakout
17. Price reactions: fakeout and invalidation
18. Lab · classify the reaction
19. Checkpoint · price action
20. Candlestick patterns
21. Candlestick patterns explained
22. Doji: types, signals and reading
23. Hammer: pattern, signals and a trade hypothesis
24. Engulfing: bullish and bearish
25. Shooting star candlestick pattern
26. Evening star: three-candle reversal model
27. Morning star: three-candle reversal model
28. From a candle label to an explanation
29. Checkpoint · candlesticks
30. Chart patterns
31. Price formations: how to use them
32. Double top and double bottom
33. Head and shoulders reversal signal
34. Triangles: contracting price boundaries
35. Wedges and flags: pauses, not promises
36. Cup and handle pattern
37. Pivot points: calculate and choose the session
38. Harmonic patterns: approximate ratios
39. Wyckoff: accumulation and distribution
40. Measured moves and failure scenarios
41. Checkpoint · chart patterns
42. Indicators and oscillators
43. Technical indicators: period, source and calculation
44. Key technical indicators explained
45. Moving average (MA)
46. ATR: average true range
47. Bollinger Bands
48. Parabolic SAR: stop-and-reverse
49. Trading oscillators: RSI, Stochastic and MACD
50. Relative Strength Index (RSI)
51. Lab · Wilder RSI from specified closes
52. VWAP: volume-weighted average price
53. MACD indicator
54. Stochastic oscillator
55. CCI: commodity channel index
56. Keltner Channels
57. How to use indicators the right way
58. Risks of technical indicators
59. Checkpoint · indicators
60. Fibonacci and Elliott waves
61. Fibonacci trading: retracements
62. Fibonacci extensions: define the projection
63. Lab · Fibonacci with explicit direction
64. Elliott wave theory: impulse and corrective waves
65. Checkpoint · Fibonacci and waves
66. Market profile and volume analysis
67. Volume foundations and data limitations
68. Market Profile: TPO time at price
69. Volume profile: volume at price
70. Order flow: executed trades versus orders
71. Checkpoint · profiles and order flow
72. A repeatable chart process
73. Final exercise · explain the entire chart
74. Finish with a hypothesis—not a prediction

## Slide-by-slide delivery

## Slide 1 — Technical analysis of financial markets

**Approximate timing:** 2 minutes total — coach 1.5; student activity / pause 0.5.

**Spoken script:**

“Welcome to Awesome Trader. In this course, we are going to practice reading price and explaining decisions, not predicting the future with certainty. Technical analysis starts with a reasonable premise: completed transactions may tell us something useful about conditions. That is very different from saying that yesterday's chart determines tomorrow's result.”

“Our standard will be simple. If we discuss a hypothetical entry, we must also explain the context, the trigger, what would invalidate the idea, and how we would handle an exit and costs. A beautiful pattern without those explanations is unfinished work.”

“Every chart here is synthetic. None is a recommendation for a real instrument or account. We will move through seven modules, test our understanding in quizzes, and use four labs. Your goal is to leave with a process you can describe consistently, including the decision not to trade.”

**Visual/demo cues (not spoken):** Point to “Observe → test → explain” on the synthetic chart. Introduce the seven module tabs without opening another deck.

**Student prompt (spoken):** “In one sentence, what should this course help you explain?”

**Pause / activity (not spoken):** Allow about 20–30 seconds for one concise response.

**Expected answer / debrief (spoken):** “A complete chart-based decision process, including invalidation, exits, risk, costs and no-trade alternatives—not a guaranteed forecast.”

**Transition (spoken):** “Before learning individual tools, let's agree on how we will use evidence.”

---

## Slide 2 — How to learn this course

**Approximate timing:** 2 minutes total — coach 1.5; student activity / pause 0.5.

**Spoken script:**

“Let's separate three things that often get mixed together: an observation, an interpretation, and a decision. A completed candle closing higher is an observation. Calling that strength is an interpretation. Opening exposure would be a decision, requiring additional rules and risk information.”

“Start by naming the instrument, data feed, timezone and timeframe. Then ask whether the bar is finished. These details sound administrative, but changing them can change the pattern you think you see.”

“We will work in layers: regime, higher timeframe, location, setup and trigger. If the lower timeframe disagrees with the larger structure, we do not keep switching charts until something looks reassuring. We state the disagreement and decide how our process handles it. A valid conclusion can be that the evidence is insufficient. Our practice environment helps us learn the rules, but cannot reproduce every live fill or liquidity condition.”

**Visual/demo cues (not spoken):** Trace “Broader structure / finer fluctuations”; distinguish the smoother trend from the finer pullbacks. Open How to use, demonstrate Escape, then return to the slide.

**Student prompt (spoken):** “Classify “the close is above yesterday's high”: observation, interpretation or decision?”

**Pause / activity (not spoken):** Allow about 20–30 seconds for one concise response.

**Expected answer / debrief (spoken):** “It is an observation. “Bullish continuation” is an interpretation; a trade would require a separate decision rule.”

**Transition (spoken):** “Now let's make the chart itself an explicit choice rather than an invisible assumption.”

---

## Slide 3 — Charts and timeframes

**Approximate timing:** 2 minutes total — coach 1.5; student activity / pause 0.5.

**Spoken script:**

“Our first module is about the container in which every later conclusion lives. A chart is not the market itself. It is a display of selected observations, assembled according to rules. If those rules change, the display can change even when the underlying activity is broadly similar.”

“We will compare chart types, read candles, choose a timeframe, reconcile multiple timeframes, and place forex activity in session context. Keep one question in mind throughout: what information does this view preserve, and what does it leave out?”

“For example, a last-trade chart and a bid-price chart answer different questions. Missing observations, session filters and adjusted history can also change apparent swings. Before labeling any formation, describe the dataset. That habit makes your explanation reproducible and helps you recognize when two traders are not actually looking at equivalent evidence.”

**Visual/demo cues (not spoken):** Point to “Price: synthetic units.” Explain that no exchange symbol or live feed is attached to this diagram.

**Student prompt (spoken):** “Name two chart settings that could make the same market look different.”

**Pause / activity (not spoken):** Allow about 20–30 seconds for one concise response.

**Expected answer / debrief (spoken):** “Examples include price source, timeframe, timezone, session filter and adjusted versus unadjusted history.”

**Transition (spoken):** “Let's compare the most familiar chart displays.”

---

## Slide 4 — Types of trading charts

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“Look at the three small displays. The line chart normally joins selected closes. It gives a clean view of direction, but the clean appearance comes from omission: you cannot see the interval's full high and low from that line alone.”

“An OHLC bar preserves four values. The left tick marks the open and the right tick marks the close. A candlestick presents the same four-value summary with a body that makes the open-to-close relationship easier to notice. Neither display reveals every transaction or the exact order of visits inside the interval.”

“Derived charts need extra care. Heikin-Ashi averages prices, and Renko depends on construction settings. They may help organize structure, but a transformed chart price is not necessarily an executable price. For this course, standard time-based observations are our reference. Choose the display for the question, rather than treating a cleaner image as stronger evidence.”

**Visual/demo cues (not spoken):** Point left to right to “Line: closes,” “OHLC bar,” and “Candlestick.” On the bar, identify left-open and right-close ticks.

**Student prompt (spoken):** “What does the line display omit that a candle preserves?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “The interval's open, high and low, when the line uses closes. It also does not reveal the intrabar path.”

**Transition (spoken):** “Now let's read the four values without relying on candle color.”

---

## Slide 5 — Candlestick anatomy: OHLC, body and wicks

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“This candle gives us an open of 100, a high of 110, a low of 94 and a close of 106. Because the close exceeds the open, its body is bullish for this interval. That statement says nothing certain about the next interval.”

“The body is the absolute difference between close and open: six units. The upper wick runs from the higher body edge, 106, to 110, so it is four. The lower wick runs from 94 to the lower body edge, 100, so it is six. Together, six plus four plus six equals the full range of sixteen.”

“Notice that all four values fit between the low and high. That is a validity requirement, not an interpretation. Also remember that identical OHLC summaries can hide different intrabar sequences. We cannot infer which extreme happened first just by looking at the finished candle.”

**Visual/demo cues (not spoken):** Point to High 110, Close 106, Open 100 and Low 94, then “Body = 6.” Treat spacing as schematic rather than a calibrated price axis.

**Student prompt (spoken):** “If the close moves to 108 while the other values stay unchanged, what changes?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “Body becomes 8; upper wick becomes 2; lower wick remains 6; total range stays 16.”

**Transition (spoken):** “Let's verify those relationships using the editable candle lab.”

---

## Slide 6 — Lab · build a valid candle

**Approximate timing:** 9 minutes total — coach 4; student activity / pause 5.

**Spoken script:**

“Before touching the controls, predict the default result. Open is 100, high 110, low 94 and close 106. We expect body six, upper wick four, lower wick six and range sixteen. The result panel should agree.”

“Now I will change Close to 108. The candle redraws immediately, but focus on the arithmetic rather than the picture: body eight, upper wick two, lower wick six. This is a change in the completed summary, not a simulated forecast.”

“Next I will enter a High of 90. That is inconsistent with the open and close. The lab should explain the problem and stop drawing a result. We do not repair invalid data by quietly guessing a plausible candle.”

“Finally, use Reset lab. Your task is to create one valid candle and explain every component before looking at the output. This lab accepts positive synthetic prices up to one million; it is not intended to model every possible product convention.”

**Visual/demo cues (not spoken):** Use the default fields Open 100 / High 110 / Low 94 / Close 106. Change Close to 108; then High to 90; click Reset lab. Follow the detailed run sheet below.

**Student prompt (spoken):** “Create a bearish candle using open 106, high 110, low 94 and close 100. Predict the components first.”

**Pause / activity (not spoken):** Use the five-minute student practice allowance to predict, enter and explain the specified inputs.

**Expected answer / debrief (spoken):** “Body 6, upper wick 4, lower wick 6, range 16. Direction changes, but those component sizes equal the original bullish example.”

### Lab demonstration run sheet

| Step | Exact action | Expected display / coached explanation |
|---|---|---|
| 1 | Click **Reset lab** if a prior visit changed inputs. | Open 100, High 110, Low 94, Close 106; body 6, upper wick 4, lower wick 6, range 16. |
| 2 | Change **Close** to **108**. | Body 8, upper wick 2, lower wick 6, range 16. The drawing rescales to the extremes; arithmetic is the reliable comparison. |
| 3 | Change **High** to **90**. | Inconsistent OHLC message; no candle / numerical result is drawn. Explain why high cannot lie below open / close. |
| 4 | Click **Reset lab**; enter O 106, H 110, L 94, C 100. | Bearish direction; body 6, upper wick 4, lower wick 6, range 16. |
| 5 | Optional: set all four prices to **100**. | Flat zero-range candle; all components 0. No trend or reversal is inferred. |
| 6 | Click **Reset lab** before leaving. | Restores the documented bullish default. |

**Instructor debrief (spoken):** “Body plus both wicks equals range. Validity comes before interpretation. This lab restricts inputs to finite positive synthetic prices no greater than one million.”

**Transition (spoken):** “The same anatomy applies on many bar durations; choosing that duration is our next decision.”

---

## Slide 7 — Trading timeframes: fit the trading style

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“A timeframe describes how long a bar lasts. It does not dictate how long you must hold a position. A one-hour chart can support an intraday observation or contribute to a longer-horizon plan.”

“The useful question is whether the decision pace fits the task. Someone monitoring minute bars must respond more frequently and evaluate movement relative to spread and other costs. A slower chart reduces the number of observations, but overnight exposure and wider moves may become more relevant.”

“Avoid turning style examples into rules. Scalping, day, swing and position approaches overlap. Choose a horizon before testing, based on attention, typical movement, costs and holding constraints. Also translate indicator periods into time. Twenty bars on an hourly chart and twenty bars on a daily chart are very different windows. A shorter chart may react sooner; it does not automatically produce earlier profitable decisions.”

**Visual/demo cues (not spoken):** Use the broader / finer fluctuation diagram to compare aggregation. Refer to the style examples in the first card without implying fixed holding rules.

**Student prompt (spoken):** “Does an MA20 mean twenty days on every chart?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “No. It means twenty bars of the selected timeframe; on H1 that is twenty hourly observations.”

**Transition (spoken):** “Let's use a small hierarchy to connect those horizons.”

---

## Slide 8 — Multiple timeframe analysis

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“Multiple-timeframe analysis is most useful when each chart has a defined job. In our example hierarchy, the daily chart provides regime and major zones, the four-hour chart organizes a setup, and the one-hour chart supplies a completed trigger.”

“A one-hour decline inside a daily uptrend is not necessarily a contradiction. It may be a pullback. The decision is whether our practice plan allows trend-following exposure, countertrend exposure, or no exposure while the evidence conflicts.”

“Set that policy before the outcome. Otherwise, it is easy to move to a bigger chart whenever a small-chart idea fails. We must also respect information timing. During an intraday decision, today's final daily close is not yet available. Using it in a backtest introduces hindsight. Finally, these charts share prices. Agreement across them can be useful context, but it is not independent statistical confirmation.”

**Visual/demo cues (not spoken):** Point to the finer line moving against parts of the broader rise. Verbally assign daily / H4 / H1 roles; the figure itself has no live timeframe labels.

**Student prompt (spoken):** “What should you do when the trigger timeframe declines while the context timeframe rises?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “State the conflict, classify a possible pullback or countertrend move, and follow a predefined policy. Do not hunt for reassuring agreement.”

**Transition (spoken):** “Timeframes also sit inside a calendar; forex sessions illustrate why that matters.”

---

## Slide 9 — Forex trading hours and sessions

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“Read these session windows as approximate examples in UTC, not a universal timetable. Tokyo is shown around zero to nine, London around eight to seventeen, and New York around thirteen to twenty-two. Those examples use standard-time conventions.”

“London and New York normally shift earlier in UTC during local daylight saving, and their transition dates are not identical. Tokyo does not observe daylight saving. Sydney has its own Australian seasonal changes. That is why converting a session name into one permanently fixed UTC window can produce errors.”

“Session overlaps may coincide with greater activity, but activity is not a guarantee of narrow spreads or easy execution. Holidays, major releases, rollover and weekend reopening can change conditions sharply. Before using a session-based rule, check the relevant date, geography and broker calendar. A market operating across weekday financial centers does not promise uninterrupted executable prices.”

**Visual/demo cues (not spoken):** Point to Tokyo ~00–09 UTC, London ~08–17 UTC, New York ~13–22 UTC, and “Standard-time examples; DST shifts apply.” Do not present the bar lengths as an exact calendar.

**Student prompt (spoken):** “Why can the London–New York overlap change during the year?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “Their local DST schedules and transition dates differ; UTC windows and overlap can shift.”

**Transition (spoken):** “Let's check the first module before applying chart observations.”

---

## Slide 10 — Checkpoint · charts and timeframes

**Approximate timing:** 5 minutes total — coach 2; student activity / pause 3.

**Spoken script:**

“This checkpoint is about reasoning, not a trading qualification. Read each question and the options before selecting anything. I will give you twenty seconds to think, then ask for both an answer and the reason. Do not use the colored feedback as a substitute for explanation. An incorrect first choice is useful if it reveals which definition needs work. After feedback appears, the answer buttons lock for that question; use Next question to continue.”

**Visual/demo cues (not spoken):** Stay on slide 10. Read each displayed question in order. At completion, the score summarizes first choices; it is not a qualification. Use **Previous question** to revisit feedback or **Reset quiz** to start again. Do not click the deck's Next button when you mean Next question.

### Question 1

**Student prompt (spoken):** “A candle has O 100, H 110, L 94, C 106. Its lower wick is… Option 1: 6. Option 2: 4. Option 3: 12.”

**Pause / visual cue (not spoken):** Allow **20 seconds** before revealing; ask one learner for the reasoning. Click the selected option, read the feedback, then use **Next question** where enabled. No live chart or fill is implied.

**Correct answer:** Option **1 — 6**.

**Debrief (spoken):** “The lower body edge is min(100,106)=100. Lower wick = 100−94 = 6; body is also 6, but for a different reason. If your first choice differed, restate the relevant definition before we move on.”

### Question 2

**Student prompt (spoken):** “A 1-hour decline within a daily uptrend means… Option 1: The daily trend must be wrong. Option 2: The observations can coexist at different horizons. Option 3: Two independent confirmations exist.”

**Pause / visual cue (not spoken):** Allow **20 seconds** before revealing; ask one learner for the reasoning. Click the selected option, read the feedback, then use **Next question** where enabled. No live chart or fill is implied.

**Correct answer:** Option **2 — The observations can coexist at different horizons**.

**Debrief (spoken):** “A lower-timeframe move may be a pullback. Define the hierarchy and whether countertrend exposure is allowed. If your first choice differed, restate the relevant definition before we move on.”

### Question 3

**Student prompt (spoken):** “London hours in UTC are… Option 1: Fixed all year worldwide. Option 2: Identical to Tokyo. Option 3: Date-dependent because local DST and calendars matter.”

**Pause / visual cue (not spoken):** Allow **20 seconds** before revealing; ask one learner for the reasoning. Click the selected option, read the feedback, then use **Next question** where enabled. No live chart or fill is implied.

**Correct answer:** Option **3 — Date-dependent because local DST and calendars matter**.

**Debrief (spoken):** “Typical standard-time and daylight-saving windows differ. Check the relevant date, location and trading provider. If your first choice differed, restate the relevant definition before we move on.”

**Student activity / expected response:** After the last debrief, allow up to **one minute** for learners to name one corrected misconception. Accept a reasoned correction, not merely the correct option number.

**Transition (spoken):** “Keep the definitions you just explained. We will build the next module on those definitions rather than treating the tools as separate predictions.”

---

## Slide 11 — Basic price action trading

**Approximate timing:** 2 minutes total — coach 1.5; student activity / pause 0.5.

**Spoken script:**

“Price action begins with what we can describe directly: swings, boundaries and reactions. It does not require a large collection of indicators. But simpler appearance does not mean easier decisions; we still have to define what counts.”

“Look at the sequence of rising highs and lows. That gives us one structural interpretation on this chosen timeframe. We can then ask where a pullback would matter and what completed event would support a continuation hypothesis.”

“The essential step is turning a description into a rule. A zone, a trendline and an attractive candle are not yet an entry. We need a trigger, a contradiction and an exit idea, together with risk and costs. If swings overlap or the relevant data are unclear, waiting is an acceptable result. Our goal is a consistent explanation, not maximum annotation density or maximum trading frequency.”

**Visual/demo cues (not spoken):** Point to HH and HL and the dashed line. Identify the chart as synthetic and the swing labels as selected observations.

**Student prompt (spoken):** “What is missing from “price is near support, so I would enter”?”

**Pause / activity (not spoken):** Allow about 20–30 seconds for one concise response.

**Expected answer / debrief (spoken):** “A completed trigger, invalidation, exit logic, risk / cost assessment and alternatives.”

**Transition (spoken):** “Let's define support and resistance as test locations, not barriers.”

---

## Slide 12 — Support and resistance

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“Support is an area where declines previously stalled; resistance is an area where rises previously stalled. The word previously matters. We are observing historical reactions, then forming a hypothesis about a future test.”

“Use zones when the reactions are dispersed. If we insist on one exact price, we can create false precision and then keep moving the line to defend an idea. Decide the zone's width from comparable reactions or a stated volatility rule before the next test.”

“A broken resistance area may later behave like support, but that role reversal needs a response. It is not guaranteed by the label. Repeated tests are also ambiguous: they may increase a level's visibility, or consume liquidity that had supported it. Price history alone cannot tell us which mechanism dominates. Describe the test, then apply your completed trigger and failure rules.”

**Visual/demo cues (not spoken):** Point to “Resistance zone” above and “Support zone” below. Trace several reactions rather than claiming the shaded areas contain known orders.

**Student prompt (spoken):** “Does a fourth touch necessarily make a zone stronger?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “No. Repeated tests can increase visibility or consume liquidity; a response must be evaluated rather than assumed.”

**Transition (spoken):** “A related approach marks the origins of sharp moves. Let's compare it carefully.”

---

## Slide 13 — Supply and demand trading

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“Supply-and-demand trading often looks for a base followed by a decisive departure. In this figure, the pause is labeled Base, the strong move is Departure, and the later return is Revisit. Those labels organize an origin-of-move hypothesis.”

“The hypothesis is that the area might matter again. It is not evidence that a particular institution left unfilled orders there. A price chart cannot show the complete resting order book or prove who initiated the move.”

“If you study this approach, define the zone edges consistently. Decide whether bodies or wicks determine the boundary, then record the timeframe, prior tests and age of the zone. On a revisit, evaluate the actual response and larger context. A fresh-looking area may still fail. The important coaching distinction is between a drawn location and an observed reaction that satisfies a rule.”

**Visual/demo cues (not spoken):** Trace Base → Departure → Revisit. Identify the shaded base zone; do not call it visible institutional inventory.

**Student prompt (spoken):** “What can the drawn demand zone tell us, and what can it not prove?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “It locates a prior base / move origin. It cannot prove that unfilled institutional buy orders remain there.”

**Transition (spoken):** “Next, we'll make swing selection explicit when drawing trendlines.”

---

## Slide 14 — Trendlines from swing highs and lows

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“A trendline is a geometric summary of selected pivots. For an uptrend, connect comparable rising swing lows; for a downtrend, connect comparable falling swing highs. Two points define the line. Additional touches test whether the reference remains useful.”

“The difficult part is not using the drawing tool. It is deciding which swings qualify and when they became known. If your swing definition requires later bars on the right side, you could not have recognized the pivot at its own timestamp.”

“Do not force the line through every wick. Write a tolerance and use one scale consistently. A steep line can break while the broader sequence of higher highs and lows remains intact. Linear and logarithmic displays also change the geometry. Treat a line break as one observation; a structural trend change needs its own definition.”

**Visual/demo cues (not spoken):** Point to the dashed line connecting selected HL areas and compare it with the HH sequence.

**Student prompt (spoken):** “Does a break of a steep rising line necessarily end the uptrend?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “No. The line can break while higher highs and higher lows persist; inspect swing structure separately.”

**Transition (spoken):** “That brings us to classifying the broader environment.”

---

## Slide 15 — Market environment: ranges versus trends

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“A regime label should describe the chosen timeframe, not the market for all time. Higher highs and higher lows can support an uptrend interpretation. Lower highs and lower lows support a downtrend interpretation. Repeated containment between boundaries can support a range interpretation.”

“This figure shows repeated boundary tests, with a less clear location in the middle. That does not mean the range is safe to trade. The next test may be the one that breaks, and a smaller timeframe can trend within the larger range.”

“Transitions deserve their own category. Overlapping swings, failed breaks and changing volatility can make a neat trend-or-range choice unreliable. Instead of forcing certainty, state the ambiguity and adjust the process accordingly. A setup designed for a persistent trend may behave very differently in a range, even when the candle shape looks identical.”

**Visual/demo cues (not spoken):** Trace the upper / lower shaded boundaries and point to “Midrange: less clear location.”

**Student prompt (spoken):** “Can a one-hour uptrend exist inside a daily range?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “Yes. Regime depends on horizon and selected structure; the two descriptions can coexist.”

**Transition (spoken):** “Now let's describe how price behaves when it reaches a boundary.”

---

## Slide 16 — Price reactions: pullback and breakout

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“A pullback is a move against an established trend. Calling it a pullback is already a hypothesis that the larger trend may continue. We still need to watch whether its defining structure holds.”

“A breakout is movement beyond a predefined boundary. In this figure, price breaks the zone, returns for a retest, and then moves away again. The drawing illustrates one sequence; many breaks fail, and many successful breaks never offer a tidy retest.”

“Choose how you will distinguish a brief excursion from sustained movement. For practice, we may require a completed close beyond the zone and a later response. Waiting gives more evidence but may worsen entry price or miss the move. An immediate break entry and a retest entry therefore represent different tradeoffs. Neither is automatically superior, and neither can omit invalidation or cost-aware risk.”

**Visual/demo cues (not spoken):** Point to Break, then Retest, then “Close beyond + predefined follow-through.”

**Student prompt (spoken):** “What is one cost of waiting for a retest?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “It may never happen; the move can be missed, or the eventual trigger can offer less favorable distance to the exit.”

**Transition (spoken):** “Let's study the sequence that contradicts a sustained breakout.”

---

## Slide 17 — Price reactions: fakeout and invalidation

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“A fakeout is not something we know merely because a candle has a long wick. Under a close-based rule, we first observe movement beyond a boundary, then a return inside. Failure becomes identifiable through subsequent action.”

“This figure labels an Excursion and then Back inside. The earlier break idea may now be contradicted. That still does not tell us with certainty which direction comes next.”

“Write the contradiction before the outcome. For example, a completed close back below the broken zone within two bars could invalidate one practice hypothesis. Then distinguish that analytical rule from an order used to protect exposure. A stop can slip or gap; a stop-limit can remain unfilled. Neither guarantees the diagram's loss distance. Include spread, commissions, financing and adverse execution. A sound chart explanation and a profitable completed trade are not the same thing.”

**Visual/demo cues (not spoken):** Trace Excursion → Back inside; point to “Failure is known only after subsequent action.”

**Student prompt (spoken):** “What is the difference between analytical invalidation and a protective stop?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “Invalidation is an observable condition contradicting the idea; a stop is an execution instruction with fill limitations.”

**Transition (spoken):** “Let's apply one exact reaction rule to three completed-close scenarios.”

---

## Slide 18 — Lab · classify the reaction

**Approximate timing:** 9 minutes total — coach 4; student activity / pause 5.

**Spoken script:**

“Our zone is 100 to 102. The practice acceptance rule requires a completed close above 102, a later test within the zone, and then another close above 102. We are classifying evidence under that rule, not forecasting the next bar.”

“In Break and retest, the closes are 99, 101, 103, 101.5 and 104. That sequence satisfies the rule, so select Breakout / retest candidate. Keep the word candidate: continuation can still fail.”

“Now choose Failed break. The closes are 99, 101, 104, 101 and 98. The return inside after the initial break contradicts sustained acceptance. Finally, Contained tests shows 99, 100.5, 99, 101.5 and 100. No completed close exceeds 102.”

“Before clicking each answer, explain which observation matters. If an answer is incorrect, use the feedback to revisit the rule, not to invent a new rule. These summaries do not provide a full intrabar path or executable fills.”

**Visual/demo cues (not spoken):** Use Scenario selector for Break and retest, Failed break, Contained tests; click the matching answer each time. Demonstrate one wrong answer and its explanation, then Reset lab.

**Student prompt (spoken):** “For each sequence, name the decisive completed close and one alternative future outcome.”

**Pause / activity (not spoken):** Use the five-minute student practice allowance to predict, enter and explain the specified inputs.

**Expected answer / debrief (spoken):** “Retest: 103 then 101.5 then 104 supports a candidate, which could later fail. Failed: 101 returns inside after 104. Contained: no close >102; a later breakout remains possible.”

### Lab demonstration run sheet

| Scenario selector | Completed closes | Button to choose | Debrief |
|---|---|---|---|
| **Break and retest** (default) | 99 → 101 → 103 → 101.5 → 104 | **Breakout / retest candidate** | 103 breaks above 102; 101.5 tests inside 100–102; 104 closes above again. It can still fail later. |
| **Failed break** | 99 → 101 → 104 → 101 → 98 | **Failed break** | 104 initially breaks; 101 returns inside; 98 follows below. Future direction is not guaranteed. |
| **Contained tests** | 99 → 100.5 → 99 → 101.5 → 100 | **Contained testing / range** | No completed close exceeds 102. A future break remains possible. |

**Demonstration:** For the first scenario, select **Failed break** once to show “Reconsider the stated rule,” then choose the correct candidate button. A scenario change clears displayed feedback; students should answer again for the selected sequence. **Reset lab** restores **Break and retest**.

**Instructor debrief (spoken):** “These are completed-close summaries. We cannot reconstruct every intrabar event or claim fills at the displayed values. Classification is conditional on the stated rule.”

**Transition (spoken):** “We'll now test the concepts without changing the definitions.”

---

## Slide 19 — Checkpoint · price action

**Approximate timing:** 5 minutes total — coach 2; student activity / pause 3.

**Spoken script:**

“This checkpoint is about reasoning, not a trading qualification. Read each question and the options before selecting anything. I will give you twenty seconds to think, then ask for both an answer and the reason. Do not use the colored feedback as a substitute for explanation. An incorrect first choice is useful if it reveals which definition needs work. After feedback appears, the answer buttons lock for that question; use Next question to continue.”

**Visual/demo cues (not spoken):** Stay on slide 19. Read each displayed question in order. At completion, the score summarizes first choices; it is not a qualification. Use **Previous question** to revisit feedback or **Reset quiz** to start again. Do not click the deck's Next button when you mean Next question.

### Question 1

**Student prompt (spoken):** “A resistance zone is best understood as… Option 1: A guaranteed ceiling. Option 2: A location to test a reaction hypothesis. Option 3: Proof of resting sell orders.”

**Pause / visual cue (not spoken):** Allow **20 seconds** before revealing; ask one learner for the reasoning. Click the selected option, read the feedback, then use **Next question** where enabled. No live chart or fill is implied.

**Correct answer:** Option **2 — A location to test a reaction hypothesis**.

**Debrief (spoken):** “Prior price reactions identify a location, not a guaranteed barrier or direct observation of unfilled orders. If your first choice differed, restate the relevant definition before we move on.”

### Question 2

**Student prompt (spoken):** “Price closes above 102, then closes at 99. Under a close-back-inside rule… Option 1: The breakout is still confirmed forever. Option 2: This is evidence of a failed break. Option 3: The next move must be down.”

**Pause / visual cue (not spoken):** Allow **20 seconds** before revealing; ask one learner for the reasoning. Click the selected option, read the feedback, then use **Next question** where enabled. No live chart or fill is implied.

**Correct answer:** Option **2 — This is evidence of a failed break**.

**Debrief (spoken):** “Return inside contradicts sustained acceptance under this rule. It does not guarantee the next direction. If your first choice differed, restate the relevant definition before we move on.”

### Question 3

**Student prompt (spoken):** “A stop at 98 guarantees a maximum exit price loss at 98. Option 1: True. Option 2: Only for every forex pair. Option 3: False.”

**Pause / visual cue (not spoken):** Allow **20 seconds** before revealing; ask one learner for the reasoning. Click the selected option, read the feedback, then use **Next question** where enabled. No live chart or fill is implied.

**Correct answer:** Option **3 — False**.

**Debrief (spoken):** “Stops can slip or gap. Stop-limit orders constrain price but may not execute. Position risk must consider these limitations. If your first choice differed, restate the relevant definition before we move on.”

**Student activity / expected response:** After the last debrief, allow up to **one minute** for learners to name one corrected misconception. Accept a reasoned correction, not merely the correct option number.

**Transition (spoken):** “Keep the definitions you just explained. We will build the next module on those definitions rather than treating the tools as separate predictions.”

**Break cue (not spoken):** Take the planned **10-minute break** here; this time is separate from the slide's contact timing. On return, ask learners to state one observation-versus-prediction distinction before advancing.

---

## Slide 20 — Candlestick patterns

**Approximate timing:** 2 minutes total — coach 1.5; student activity / pause 0.5.

**Spoken script:**

“Candlestick patterns compress a short sequence into a recognizable description. They can help us communicate, but the label is only the beginning of the explanation.”

“Look at the bullish body, bearish body, doji and hammer examples. Each summarizes the open, high, low and close relationship. The same shape can have different significance after a decline, after a rise, at a major zone or in the middle of a range.”

“Our checklist stays the same: prior move, location, completed formation, follow-through, invalidation and costs. We will study several conventional names, but we will not treat them as commands. Different sources also use different body and wick thresholds. Choose a definition before evaluating outcomes. If a shape requires enormous risk relative to nearby exit room, recognizing the pattern does not solve that problem. Context remains more important than memorizing a catalog.”

**Visual/demo cues (not spoken):** Point to Bull, Bear, Doji and Hammer in the overview illustration.

**Student prompt (spoken):** “Why might the same hammer-like shape mean different things at two locations?”

**Pause / activity (not spoken):** Allow about 20–30 seconds for one concise response.

**Expected answer / debrief (spoken):** “Prior movement, zone context, relative size, regime and available exit room differ.”

**Transition (spoken):** “Let's separate a pattern's shape from the evidence needed to act on it.”

---

## Slide 21 — Candlestick patterns explained

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“There are three distinct questions here. First, does the shape meet a chosen definition? Second, does its location make the interpretation relevant? Third, has a later event satisfied our trigger?”

“Consider a reversal label. It needs a preceding directional move to reverse. Even then, the reversal may affect only a minor pullback inside a larger trend. A small-chart bullish formation can coexist with a larger decline.”

“Confirmation is not certainty. A later completed close beyond a formation boundary may give more evidence, but it arrives later and can make the risk distance less attractive. A move through the opposite extreme may contradict the hypothesis. State those rules before the outcome.”

“Also remember the intrabar limitation. A candle's high and low cannot tell us whether a hypothetical stop or target was touched first inside that bar. Without finer data, a backtest can overstate what the summary actually establishes.”

**Visual/demo cues (not spoken):** Use the zone diagram to compare location with shape; no particular candlestick trigger is drawn on this slide.

**Student prompt (spoken):** “Does waiting for confirmation remove uncertainty?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “No. It adds evidence but can worsen timing or risk / reward; failure and execution uncertainty remain.”

**Transition (spoken):** “We'll begin with a small real body: the doji.”

---

## Slide 22 — Doji: types, signals and reading

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“A doji has an open and close that are close together relative to the candle's range. That can occur after considerable travel, so a small body does not necessarily mean little activity.”

“The long-legged version has substantial wicks on both sides. A dragonfly has its body near the high with a long lower wick. A gravestone has its body near the low with a long upper wick. The wick distribution helps describe the interval, but it does not reveal participant identity.”

“For practice, one possible threshold is a body no larger than ten percent of range. That is a chosen convention, not a universal law. A flat, zero-range bar has no meaningful wick structure. Study a doji's prior move and location, and require an additional response if your process calls for one. Doji in an illiquid midrange environment can be common without providing useful reversal evidence.”

**Visual/demo cues (not spoken):** Point to Long-legged, Dragonfly and Gravestone. Compare the body location, not candle color.

**Student prompt (spoken):** “Is every small-body candle a meaningful reversal warning?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “No. Relative range, liquidity, preceding movement and location matter; a doji alone is not a timed reversal.”

**Transition (spoken):** “Next, we'll examine lower-wick rejection after a decline.”

---

## Slide 23 — Hammer: pattern, signals and a trade hypothesis

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“The hammer model is usually studied after a decline. Its body sits near the high, with a long lower wick and a relatively small upper wick. A common practice threshold makes the lower wick at least twice the body, but definitions vary.”

“The useful interpretation is limited: lower prices were explored and the interval closed nearer its high. That does not establish that the next interval will rise. At a relevant support zone, it may justify watching for follow-through.”

“One hypothetical trigger is a later completed close above the hammer high. A breach or chosen close below its low can contradict the rejection hypothesis. Nearby resistance may limit exit room, especially if the trigger occurs well above the pattern. The same shape after a rise is often called a hanging man. Learn the context before treating the name as meaningful, and never let a familiar shape replace risk analysis.”

**Visual/demo cues (not spoken):** Point to Long lower wick and Possible follow-through. The figure is a qualitative sequence with no numbered execution prices.

**Student prompt (spoken):** “If a hammer forms after a rise, should we automatically use the same bullish interpretation?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “No. The context differs; it is often called a hanging man, and neither label is a guaranteed instruction.”

**Transition (spoken):** “Now we'll compare the real bodies of two consecutive candles.”

---

## Slide 24 — Engulfing: bullish and bearish

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“An engulfing model compares bodies, not necessarily full high-to-low ranges. In the bullish example, the second up body covers the first down body. In the bearish example, the second down body covers the first up body.”

“For a bullish model after a decline, the second candle opens at or below the first close and closes at or above the first open. The bearish relationship mirrors that after a rise. In continuous markets, equality can occur rather than a clean gap; define the tolerance you use.”

“Look beyond the name. Where does this form? Does the larger regime support or oppose the idea? What completed event would trigger it, and which extreme would invalidate it? A very large engulfing body can create a wide distance to protection. More dramatic appearance can therefore reduce practical attractiveness. Wick engulfing is a stricter, different condition; do not silently switch definitions after seeing outcomes.”

**Visual/demo cues (not spoken):** Point to Bullish body engulf on the left and Bearish body engulf on the right; compare real-body edges.

**Student prompt (spoken):** “Must the second candle's wicks engulf the first candle's wicks?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “No. This lesson defines real-body engulfing; wick engulfing would impose a different condition.”

**Transition (spoken):** “Let's contrast that two-candle relationship with upper-wick rejection.”

---

## Slide 25 — Shooting star candlestick pattern

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“A shooting star is usually studied after a rise. The body sits near the low, and a long upper wick shows that the interval reached higher prices before closing nearer its lower region.”

“A common convention uses an upper wick at least twice the body with little lower wick. The candle's color is secondary to the location of its body and the preceding advance.”

“At resistance, a later completed close below the pattern low could be a hypothetical bearish trigger. Movement above its high can contradict the rejection idea. But a larger uptrend may still dominate, and the trigger can arrive with little room to nearby support. A similar shape after a decline is often called an inverted hammer. We do not apply the same interpretation simply because the silhouette matches. Describe the sequence and the alternative before discussing any trade.”

**Visual/demo cues (not spoken):** Point to Upper rejection, then Possible follow-through. Compare the preceding rising candles.

**Student prompt (spoken):** “What changes when the same shape appears after a decline?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “Context and the conventional name change; an inverted-hammer interpretation may be considered, but no reversal is guaranteed.”

**Transition (spoken):** “Now we'll extend the observation to a three-candle sequence.”

---

## Slide 26 — Evening star: three-candle reversal model

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“The evening star model describes an advance, a pause and a bearish recovery into the first candle's body. The first body is bullish and relatively long. The middle body is smaller near the upper area. The third body closes meaningfully back into the first.”

“A common stronger criterion is a close below the first body's midpoint. That makes the definition explicit; it does not convert the pattern into certainty.”

“Classical equity examples often require gaps around the middle candle. Continuous markets may not provide those gaps, so relaxed variants need to be labeled honestly. We should not claim a strict textbook formation when we have used a different rule.”

“Study resistance context and define follow-through and invalidation. A move beyond the formation high challenges the bearish hypothesis, while nearby support may constrain exit room. Three candles summarize one connected sequence, not three independent confirmations.”

**Visual/demo cues (not spoken):** Point left to right to Rise, Small body and Close into body. Do not assert strict gaps that the schematic does not show.

**Student prompt (spoken):** “Why should we label a relaxed no-gap variant explicitly?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “Because classical and relaxed definitions differ; reproducibility requires the actual rule used.”

**Transition (spoken):** “The morning star mirrors this sequence after a decline.”

---

## Slide 27 — Morning star: three-candle reversal model

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“A morning star model begins with a relatively long bearish body, pauses with a smaller body near the low, and then recovers meaningfully into the first body's range.”

“The third candle's completed close is important. A common stronger definition requires recovery beyond the first body's midpoint. We cannot label that final relationship while the candle is still forming.”

“Support and an extended decline can make the model worth studying. They do not guarantee a recovery, particularly when the larger downtrend remains strong. Decide whether gaps are required or whether you are using a relaxed continuous-market variant.”

“One practice trigger could require completed follow-through above the formation. A move below its low can invalidate the hypothesis, and resistance may limit exit room. The coaching question is not simply, do you see a morning star? It is, what would make this particular interpretation useful, and what would contradict it?”

**Visual/demo cues (not spoken):** Point to Decline, Small body and Recovery. Ask students to identify the third completed candle rather than guessing mid-bar.

**Student prompt (spoken):** “What information is unavailable before the third candle closes?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “Its final close and therefore whether the defined recovery criterion has actually been met.”

**Transition (spoken):** “Let's turn a familiar candle label into a complete explanation.”

---

## Slide 28 — From a candle label to an explanation

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“Here is a synthetic reasoning example. Support is 94 to 96. A decline reaches that area and forms a hammer with low 94 and high 100. Our hypothetical trigger requires a later completed close above 100.”

“Now suppose that trigger arrives near 104 while nearby resistance is 106. The label still looks bullish, but the available distance upward is small relative to the distance back to the hammer low. Recognizing the pattern has not made the plan attractive.”

“We could use a close below 94 as an analytical contradiction, while separately considering a protective order and its execution limits. Those are related but different. We must also account for spread, commissions and the possibility of a worse fill.”

“This is the habit I want you to practice: move from label to location, trigger, contradiction, exit room and risk. A no-trade conclusion is often the most disciplined response to an otherwise recognizable formation.”

**Visual/demo cues (not spoken):** Use the hammer schematic as context only. The 94–96 zone and 100 / 104 / 106 reasoning prices are in the text, not calibrated on this figure.

**Student prompt (spoken):** “Why might the hypothetical trigger near 104 be unsuitable despite the hammer?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “Resistance at 106 leaves little gross room compared with the distance toward the 94 low, before costs and execution uncertainty.”

**Transition (spoken):** “Let's test whether we can separate candle descriptions from predictions.”

---

## Slide 29 — Checkpoint · candlesticks

**Approximate timing:** 5 minutes total — coach 2; student activity / pause 3.

**Spoken script:**

“This checkpoint is about reasoning, not a trading qualification. Read each question and the options before selecting anything. I will give you twenty seconds to think, then ask for both an answer and the reason. Do not use the colored feedback as a substitute for explanation. An incorrect first choice is useful if it reveals which definition needs work. After feedback appears, the answer buttons lock for that question; use Next question to continue.”

**Visual/demo cues (not spoken):** Stay on slide 29. Read each displayed question in order. At completion, the score summarizes first choices; it is not a qualification. Use **Previous question** to revisit feedback or **Reset quiz** to start again. Do not click the deck's Next button when you mean Next question.

### Question 1

**Student prompt (spoken):** “A doji at midrange by itself means… Option 1: A reversal is guaranteed. Option 2: The close and open are near each other; context is still needed. Option 3: Buyers were absent.”

**Pause / visual cue (not spoken):** Allow **20 seconds** before revealing; ask one learner for the reasoning. Click the selected option, read the feedback, then use **Next question** where enabled. No live chart or fill is implied.

**Correct answer:** Option **2 — The close and open are near each other; context is still needed**.

**Debrief (spoken):** “A doji describes a small real body. It says little about the next interval without location, prior movement and a rule. If your first choice differed, restate the relevant definition before we move on.”

### Question 2

**Student prompt (spoken):** “Bullish body engulfing requires… Option 1: The second body to cover the first body. Option 2: Every second wick to exceed every first wick. Option 3: A fixed profit target.”

**Pause / visual cue (not spoken):** Allow **20 seconds** before revealing; ask one learner for the reasoning. Click the selected option, read the feedback, then use **Next question** where enabled. No live chart or fill is implied.

**Correct answer:** Option **1 — The second body to cover the first body**.

**Debrief (spoken):** “Real-body containment is the defining relationship. Wick engulfing is a different, stricter condition. If your first choice differed, restate the relevant definition before we move on.”

### Question 3

**Student prompt (spoken):** “A shooting-star-shaped candle after a decline is… Option 1: Automatically a sell. Option 2: Proof of distribution. Option 3: Different in context; often called an inverted hammer.”

**Pause / visual cue (not spoken):** Allow **20 seconds** before revealing; ask one learner for the reasoning. Click the selected option, read the feedback, then use **Next question** where enabled. No live chart or fill is implied.

**Correct answer:** Option **3 — Different in context; often called an inverted hammer**.

**Debrief (spoken):** “Shape and context jointly determine the conventional label. Neither label guarantees a reversal. If your first choice differed, restate the relevant definition before we move on.”

**Student activity / expected response:** After the last debrief, allow up to **one minute** for learners to name one corrected misconception. Accept a reasoned correction, not merely the correct option number.

**Transition (spoken):** “Keep the definitions you just explained. We will build the next module on those definitions rather than treating the tools as separate predictions.”

---

## Slide 30 — Chart patterns

**Approximate timing:** 2 minutes total — coach 1.5; student activity / pause 0.5.

**Spoken script:**

“Chart patterns organize several swings rather than one or two bodies. We will study reversal and continuation models, arithmetic reference levels, harmonic geometry and Wyckoff phase interpretations.”

“The added complexity creates an added temptation: once we have invested time drawing a pattern, we may want it to be true. Guard against that by recording the prior regime, selected pivots, boundaries and completion rule before the outcome.”

“The double-top drawing on this slide is a schematic model, not a measured historical example. It reminds us that a formation may remain incomplete or disappear as new observations arrive. After completion, we still need invalidation and conditional exit references. Pattern names can help communication, but cannot supply participant intent, win rates or guaranteed targets. Keep an alternative interpretation visible so that your process can change when the evidence changes, rather than defending the original drawing.”

**Visual/demo cues (not spoken):** Point to Top 1, Top 2, Neckline and Break. State that the geometry is illustrative.

**Student prompt (spoken):** “What is one sign that annotation is becoming hindsight-driven?”

**Pause / activity (not spoken):** Allow about 20–30 seconds for one concise response.

**Expected answer / debrief (spoken):** “Moving pivots, boundaries or completion rules after observing the outcome to preserve the original label.”

**Transition (spoken):** “Let's make completion and execution separate questions.”

---

## Slide 31 — Price formations: how to use them

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“A reversal model challenges a preceding trend; a continuation model describes a pause within it. Those categories summarize hypotheses, not promised outcomes. A continuation shape can break the other way, and a reversal formation can fail.”

“The triangle here contracts toward a narrower area. Its boundaries give us something to observe, but they do not determine the break direction. Define completion using a close, distance, time or retest condition before you see the outcome.”

“Then separate the execution choice. Entering at a break, waiting for a retest or declining the setup changes timing, evidence and risk. There is no universal best choice independent of the tested process.”

“Finally, projections are conditional exit references. They are not expected-value forecasts. If support, resistance or costs interfere before the measured reference, that belongs in the explanation. Test the same detection rules on unseen observations rather than selecting only clean examples.”

**Visual/demo cues (not spoken):** Point to Converging boundaries and Break direction uncertain. Use the picture to discuss both directional alternatives.

**Student prompt (spoken):** “What is the difference between a completed pattern and a guaranteed target?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “Completion satisfies a chosen boundary rule; it does not guarantee a future move or projected exit price.”

**Transition (spoken):** “We'll begin with two separated tests of a prior extreme.”

---

## Slide 32 — Double top and double bottom

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“After an advance, a double-top hypothesis uses two comparable peaks separated by a trough. The trough provides the neckline. A completed break below that reference is commonly used to support the reversal interpretation.”

“Before the break, two peaks are not enough to declare that the trend has reversed. They could be part of continued consolidation. A double bottom mirrors the idea after a decline, with two lows separated by a rebound high.”

“For arithmetic practice, use peaks at 120 and a neckline at 110. The height is ten units, so projecting ten below the neckline gives 100. That is a planning reference, not a promised destination. Price may meet other zones first or recover above the peaks. Comparable peaks need not be exactly equal; define the tolerance and completion rule consistently. The most useful label is the one attached to a clear failure scenario, not the one with the prettiest symmetry.”

**Visual/demo cues (not spoken):** Point to Top 1, Top 2, Neckline and Break; explain 120 / 110 / 100 as the card's numerical example, not a calibrated figure axis.

**Student prompt (spoken):** “What confirms the conventional double-top hypothesis beyond merely seeing two peaks?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “A completed break below the chosen intervening trough / neckline under the stated rule.”

**Transition (spoken):** “Head and shoulders extends this idea to three major peaks.”

---

## Slide 33 — Head and shoulders reversal signal

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“Head and shoulders describes a higher middle peak flanked by lower shoulders after an uptrend. The troughs between the peaks define the neckline, which can slope.”

“Identify the sequence before naming it: left shoulder, trough, head, trough and right shoulder. Until a chosen neckline break occurs, the earlier uptrend may still be intact. A right shoulder that develops into a new high changes the structure rather than confirming the original story.”

“A common target estimate uses the head-to-neckline height projected from the break. A sloping neckline makes the exact measurement and break location more subjective, so state the rule. Invalidation might use the right shoulder or head, depending on the process; those choices imply different risk distances.”

“The inverse pattern mirrors the geometry after a decline. Neither model requires perfect symmetry, and neither supplies certainty. We are organizing conditional scenarios, not identifying an inevitable reversal.”

**Visual/demo cues (not spoken):** Point to both Shoulder labels, Head and Neckline. Trace the break after the right shoulder.

**Student prompt (spoken):** “Why does a sloping neckline require an explicit measurement convention?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “The reference height and break price depend on where along the sloping line the measurement is taken.”

**Transition (spoken):** “Now let's examine contracting boundaries without assuming reversal.”

---

## Slide 34 — Triangles: contracting price boundaries

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“Triangles are descriptions of boundary relationships. An ascending triangle combines a relatively flat upper boundary with rising lows. A descending triangle combines a flat lower boundary with falling highs. A symmetrical triangle has falling highs and rising lows.”

“The example here is symmetrical. Contraction suggests the observed range is narrowing, but does not choose the eventual direction. Both upward and downward breaks remain possible.”

“If you study a triangle, define a completed break and a failure condition. A common measured reference uses its broadest vertical height projected from the break, but intervening zones and late-apex behavior complicate that estimate.”

“Triangles are often taught as continuation patterns. Treat that as a category, not an instruction to ignore contrary evidence. A cleaner-looking drawing does not reduce outcome uncertainty. Record which pivots formed the boundaries and when they became recognizable so your analysis can be reproduced without hindsight.”

**Visual/demo cues (not spoken):** Trace both dashed converging lines. Point to Break direction uncertain even though the drawn illustrative path eventually rises.

**Student prompt (spoken):** “Does the upward path in this synthetic figure establish an upward bias for every symmetrical triangle?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “No. It illustrates one possible outcome; contraction itself does not guarantee a direction.”

**Transition (spoken):** “Let's compare other pauses and sloping formations.”

---

## Slide 35 — Wedges and flags: pauses, not promises

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“A flag often follows a sharp move called the pole, then forms a smaller channel. A pennant is a contracting pause after a similar pole. The pause frequently leans against the earlier movement, but the subsequent break can still fail.”

“A wedge is different: both boundaries slope in the same direction while converging. Rising and falling wedges can appear in continuation or reversal settings. The boundary shape alone does not settle which interpretation is appropriate.”

“In this schematic, identify the pole, flag and later break. A pole-length projection is one possible reference, not a reason to ignore nearer support or resistance. Define a completed trigger and failure beyond the opposite boundary.”

“If the pause grows much larger, or breaks in the opposite direction, reassess rather than defending the continuation label. These models are most useful when they help describe what would contradict the idea, not when they encourage automatic participation.”

**Visual/demo cues (not spoken):** Point to Pole, Flag and Break in that order; distinguish the flag channel from a hypothetical converging wedge.

**Student prompt (spoken):** “What observation would challenge the illustrated continuation model?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “An opposite-direction break or an oversized / changed pause that no longer meets the chosen flag definition.”

**Transition (spoken):** “Next is a longer, rounded continuation model.”

---

## Slide 36 — Cup and handle pattern

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“A cup and handle hypothesis uses a rounded recovery toward a prior rim, followed by a smaller pullback. The handle usually remains in the upper part of the cup under conventional definitions.”

“Notice the difference between gradual recovery and a sharp V-shaped rebound. We should not force every rebound into the cup label. Duration, depth and handle thresholds vary, so write the version you are using.”

“A completed break above the rim or handle resistance can support the continuation hypothesis. Cup depth projected above the rim is a common target estimate, but the estimate is not a guaranteed outcome.”

“A return deep into the cup or beyond a chosen handle low can invalidate the setup. Broader context and nearby resistance still matter. The coaching habit is to recognize where the model stops fitting. A recognizable silhouette is not a substitute for observing how price responds at its completion boundary.”

**Visual/demo cues (not spoken):** Point to Rounded base, Handle and Rim break. Trace the dashed rim level.

**Student prompt (spoken):** “Why might a very deep handle weaken the conventional model?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “It no longer resembles a relatively small upper-cup pause and may indicate a different structure or failure.”

**Transition (spoken):** “We'll now switch from geometric formations to arithmetic reference levels.”

---

## Slide 37 — Pivot points: calculate and choose the session

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“Classical pivots are computed from a selected prior period. They are not a direct measurement of resting orders. First decide which session or day supplies the high, low and close.”

“With high 110, low 90 and close 100, the pivot is their sum divided by three: 100. Resistance one is twice the pivot minus the low, so 110. Support one is twice the pivot minus the high, so 90. The prior range is twenty; add it to the pivot for resistance two at 120 and subtract it for support two at 80.”

“These are classical formulas. Other pivot families use different calculations, and another timezone or session cut may change the inputs. A level can help locate an observation, but a touch does not make it automatic support or resistance. State the reference session before interpreting a reaction.”

**Visual/demo cues (not spoken):** Point to R1 110, P 100 and S1 90. Write R2 120 and S2 80 verbally / on a teaching board; they are in the card but not labeled on the figure.

**Student prompt (spoken):** “If two platforms choose different prior-day boundaries, must their pivots match?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “No. Different session highs, lows and closes can produce different levels even with the same classical formula.”

**Transition (spoken):** “Now let's examine ratio-based geometry and its extra subjectivity.”

---

## Slide 38 — Harmonic patterns: approximate ratios

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“Harmonic approaches compare the lengths of selected X-A-B-C-D swings. The five points give us a geometry to test, but the points themselves require a consistent pivot-selection rule.”

“Different harmonic families impose different retracement and extension constraints. A Gartley-style example often places B near a 61.8 percent retracement of XA and D near a 78.6 percent retracement of XA. Those two checks alone do not validate the whole model; the BC and CD relationships also matter.”

“Choose the ratio tolerance before scanning. Otherwise, almost any irregular sequence can be made to resemble a preferred pattern. A potential reversal zone is simply a candidate observation area. It still needs context, response, trigger and invalidation.”

“Precise decimals can create a misleading sense of certainty. They do not prove a causal price mechanism. Treat the figure as XABCD geometry only, not a fully validated named pattern or a recommendation.”

**Visual/demo cues (not spoken):** Trace X → A → B → C → D. Point to “Model-specific ratios, not magical levels.” Do not claim the schematic satisfies a complete Gartley.

**Student prompt (spoken):** “Why are two matching ratios insufficient to validate a named harmonic model?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “Other required swing relationships and tolerances also need checking; pivot selection and model family matter.”

**Transition (spoken):** “Another interpretive framework organizes ranges into phases rather than ratios.”

---

## Slide 39 — Wyckoff: accumulation and distribution

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“Wyckoff offers a schematic cycle: accumulation, markup, distribution and markdown. It can help organize price-volume observations, but real ranges do not come with reliable phase labels.”

“The same range might be interpreted as accumulation, reaccumulation, redistribution or continued balance. Events such as climaxes, tests, springs, upthrusts and signs of strength describe possible sequences. A spring is not mandatory.”

“In this figure, the lower excursion is labeled Possible spring and the later rise Markup with a question mark. Those qualifications are intentional. We need subsequent acceptance and retest behavior to evaluate the interpretation, and we need an alternative if the break fails.”

“Do not use the phase label as proof that institutions are buying or selling with a particular intent. A price-volume chart cannot identify all participants or their motives. The framework is most useful as a disciplined scenario language, not a hidden-intent detector.”

**Visual/demo cues (not spoken):** Point to Range / tests, Possible spring and Markup?. Explicitly acknowledge the question mark.

**Student prompt (spoken):** “Does an accumulation interpretation require a spring or prove institutional buying?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “Neither. Springs are not mandatory, and participant identity / intent is not established by the schematic.”

**Transition (spoken):** “Let's revisit what a projected target can—and cannot—tell us.”

---

## Slide 40 — Measured moves and failure scenarios

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“Measured moves are arithmetic references attached to a conditional model. For the double-top example, peaks at 120 and a neckline at 110 give a height of ten. Projecting that below the neckline gives 100.”

“Now place a support zone at 106 along the route. The projection does not erase that nearer location. A process should say whether we would exit, reduce or reassess there, rather than improvising when price reaches it.”

“Also describe failure. A close back above the neckline after a break may contradict the original rule or require reassessment. That analytical condition is separate from a protective order and does not guarantee a fill at its drawn price.”

“Never confuse a geometric target with a statistical expected value. The reference might be reached, missed, overshot or become irrelevant as the structure changes. Costs, gaps and slippage belong in the reasoning even when the arithmetic itself is simple.”

**Visual/demo cues (not spoken):** Use Top 1 / Top 2 / Neckline / Break to rehearse 120−110=10 and 110−10=100. The hypothetical intervening 106 support is a teaching overlay, not a figure label.

**Student prompt (spoken):** “Should we ignore support at 106 because the projection says 100?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “No. Plan a conditional response to the nearer zone; the measured reference is not guaranteed.”

**Transition (spoken):** “Let's check our pattern interpretations and reference calculations.”

---

## Slide 41 — Checkpoint · chart patterns

**Approximate timing:** 5 minutes total — coach 2; student activity / pause 3.

**Spoken script:**

“This checkpoint is about reasoning, not a trading qualification. Read each question and the options before selecting anything. I will give you twenty seconds to think, then ask for both an answer and the reason. Do not use the colored feedback as a substitute for explanation. An incorrect first choice is useful if it reveals which definition needs work. After feedback appears, the answer buttons lock for that question; use Next question to continue.”

**Visual/demo cues (not spoken):** Stay on slide 41. Read each displayed question in order. At completion, the score summarizes first choices; it is not a qualification. Use **Previous question** to revisit feedback or **Reset quiz** to start again. Do not click the deck's Next button when you mean Next question.

### Question 1

**Student prompt (spoken):** “Classical pivots for H 110, L 90, C 100 give R2… Option 1: 110. Option 2: 120. Option 3: 90.”

**Pause / visual cue (not spoken):** Allow **20 seconds** before revealing; ask one learner for the reasoning. Click the selected option, read the feedback, then use **Next question** where enabled. No live chart or fill is implied.

**Correct answer:** Option **2 — 120**.

**Debrief (spoken):** “P=100 and range=20. R2=P+range=120. The result depends on the chosen prior period and formula. If your first choice differed, restate the relevant definition before we move on.”

### Question 2

**Student prompt (spoken):** “A symmetrical triangle guarantees… Option 1: An upward break. Option 2: A downward break. Option 3: Neither direction.”

**Pause / visual cue (not spoken):** Allow **20 seconds** before revealing; ask one learner for the reasoning. Click the selected option, read the feedback, then use **Next question** where enabled. No live chart or fill is implied.

**Correct answer:** Option **3 — Neither direction**.

**Debrief (spoken):** “Contraction describes structure. Break direction and sustained follow-through are uncertain. If your first choice differed, restate the relevant definition before we move on.”

### Question 3

**Student prompt (spoken):** “A Wyckoff accumulation label proves… Option 1: Institutional buying intent. Option 2: A working interpretation only. Option 3: A required spring.”

**Pause / visual cue (not spoken):** Allow **20 seconds** before revealing; ask one learner for the reasoning. Click the selected option, read the feedback, then use **Next question** where enabled. No live chart or fill is implied.

**Correct answer:** Option **2 — A working interpretation only**.

**Debrief (spoken):** “Price-volume events can support a hypothesis but do not prove participant identity or intent. Springs are not mandatory. If your first choice differed, restate the relevant definition before we move on.”

**Student activity / expected response:** After the last debrief, allow up to **one minute** for learners to name one corrected misconception. Accept a reasoned correction, not merely the correct option number.

**Transition (spoken):** “Keep the definitions you just explained. We will build the next module on those definitions rather than treating the tools as separate predictions.”

**Break cue (not spoken):** Take the planned **10-minute break** here; this time is separate from the slide's contact timing. On return, ask learners to state one observation-versus-prediction distinction before advancing.

---

## Slide 42 — Indicators and oscillators

**Approximate timing:** 2 minutes total — coach 1.5; student activity / pause 0.5.

**Spoken script:**

“Indicators transform observations. Some summarize trend, some momentum, some volatility, and some compare price with a volume-weighted benchmark. They do not manufacture new independent evidence from the same input.”

“Before adding one, ask what question it answers. An average can help describe directional persistence; ATR can summarize movement magnitude; RSI can compare recent gains and losses. These are different questions, but none tells us that a particular trade must succeed.”

“The moving-average schematic here makes the tradeoff visible. Smoothing reduces jaggedness but responds after price changes. A shorter setting may react faster and also produce more false turns.”

“We will learn the calculations and their limitations before discussing use. Keep a price-only baseline in mind. If an extra tool does not improve a defined decision process, a more crowded screen is not progress. Our objective remains explanation, not indicator accumulation.”

**Visual/demo cues (not spoken):** Point to Price: jagged and MA: smoothed / lagged. Introduce the exact covered tools from the card, without adding extra indicators.

**Student prompt (spoken):** “What question should you ask before adding an indicator?”

**Pause / activity (not spoken):** Allow about 20–30 seconds for one concise response.

**Expected answer / debrief (spoken):** “Which specific part of the process it answers, and whether it adds useful information beyond existing tools.”

**Transition (spoken):** “Let's make the calculation settings reproducible.”

---

## Slide 43 — Technical indicators: period, source and calculation

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“A period of fourteen means fourteen bars of the selected timeframe. The source may be close, median price or typical price. Two indicators with the same name and period can disagree if their source or smoothing differs.”

“SMA weights the selected window equally. EMA gives more weight to recent observations with alpha equal to two divided by n plus one. Wilder smoothing usually uses alpha equal to one divided by n. Initialization is another choice, so early values can differ even when later formulas match.”

“Record source, period, smoothing, warm-up and session reset where applicable. Also state whether the current bar is finished. A changing live value is not necessarily repainting, but a historical calculation using future information is a different problem.”

“This documentation may seem less exciting than a signal. It is what allows someone else to reproduce your observation and distinguish implementation differences from genuine market differences.”

**Visual/demo cues (not spoken):** Compare the smoothed line with price; point to the SMA / EMA / Wilder parameter descriptions in the cards.

**Student prompt (spoken):** “Why might two “RSI14” displays disagree?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “Different data sources, initialization, smoothing conventions, history / warm-up, session cuts or unfinished-bar observations.”

**Transition (spoken):** “Now we'll group tools by the question they address.”

---

## Slide 44 — Key technical indicators explained

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“Think in categories before thinking in signals. Trend tools such as moving averages, MACD and SAR describe persistence or change. Momentum tools such as RSI, Stochastic and CCI describe recent changes or location within a window.”

“Volatility tools answer a different question: how widely or quickly have observations moved? ATR and channel widths can help with that. VWAP provides a weighted benchmark based on its covered price-volume observations.”

“These categories help us avoid a common mistake. A wider envelope does not tell us whether the next move is upward or downward. A momentum extreme does not schedule a reversal. A trend cross does not promise persistence.”

“Combining tools that answer different questions can be useful, but useful is not the same as independent. Test how each contributes to the process. If two outputs mostly repeat the same information, count them as related evidence rather than separate votes.”

**Visual/demo cues (not spoken):** Use the envelope illustration to discuss dispersion, not direction. Refer to the three tool-category cards.

**Student prompt (spoken):** “Which category does ATR belong to, and what does it not establish?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “Volatility / movement magnitude; it does not establish direction or a maximum possible loss.”

**Transition (spoken):** “Let's begin with the simplest smoothing reference.”

---

## Slide 45 — Moving average (MA)

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“A moving average is a smoothed price reference. For a three-bar SMA using closes 100, 102 and 104, add the values and divide by three: 102.”

“An EMA uses the current price and prior EMA recursively. With n equal to three, alpha is one-half. If the prior EMA is 102 and the new close is 106, the next EMA is 104. That calculation assumes a prior value; the seed rule matters.”

“Slope, price relative to an average, and fast-versus-slow crosses can describe conditions. They are not physical support or resistance. The average follows the data, so a crossing occurs after price has changed.”

“Shorter settings usually respond faster and may whipsaw more. Longer settings smooth more and can react later. Choose a setting for a defined horizon and evaluate it across regimes. Do not select whichever average happened to look best on one historical chart.”

**Visual/demo cues (not spoken):** Point to the gold smoothed line and mint jagged price. Rehearse SMA 102 and EMA 104 from the text example.

**Student prompt (spoken):** “What is the main tradeoff when shortening an MA period?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “Faster response versus greater sensitivity to noise and repeated false turns.”

**Transition (spoken):** “Now we'll measure movement magnitude without assigning a direction.”

---

## Slide 46 — ATR: average true range

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“True range includes gaps by comparing the current interval with the previous close. It is the maximum of high minus low, absolute high minus previous close, and absolute low minus previous close.”

“Here, high is 108, low is 103 and the prior close is 100. The three candidates are five, eight and three, so true range is eight. Using only the current high-low distance would miss the gap.”

“Wilder ATR seeds from the mean of the first n true ranges, then updates recursively. With n fourteen, a previous ATR of two and new true range of three, the next value is twenty-nine divided by fourteen, about 2.0714.”

“ATR is in price units. It can help compare movement with costs or normalize a distance, but it does not indicate direction. An ATR multiple is not a guaranteed safe stop distance or a bound on gap losses.”

**Visual/demo cues (not spoken):** Point to Previous close 100, Current high 108, Current low 103 and TR = max(5, 8, 3) = 8.

**Student prompt (spoken):** “Why is true range eight rather than five in this example?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “The high's distance from the previous close captures the upward gap; that is larger than the current high-low range.”

**Transition (spoken):** “We'll compare range-based volatility with a dispersion envelope.”

---

## Slide 47 — Bollinger Bands

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“Bollinger Bands commonly use a twenty-bar SMA center with upper and lower bands two standard deviations away. Source and variance conventions can differ, so record the version.”

“If the center is 100 and standard deviation is two, the bands are 104 and 96. That arithmetic describes recent dispersion around the chosen average. It does not mean prices are obliged to stay inside.”

“Narrowing bands can describe a quieter window. They do not guarantee that a breakout is imminent or determine its direction. During a strong trend, price may repeatedly travel along an outer band rather than reverse at the first touch.”

“Avoid importing a simple normal-distribution promise into financial data. Returns are not reliably independent or normally distributed, and two deviations do not guarantee ninety-five percent containment. Use the envelope to ask a volatility question within context, then define a separate trigger and failure condition.”

**Visual/demo cues (not spoken):** Point to the variable-width gold envelope and mint path. Emphasize that this schematic is not a calculated probability band.

**Student prompt (spoken):** “Does an upper-band touch automatically justify a bearish reversal hypothesis?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “No. Price can walk a band in a trend; context and a defined response are needed.”

**Transition (spoken):** “Next is a trailing reference that can be useful in trends and troublesome in ranges.”

---

## Slide 48 — Parabolic SAR: stop-and-reverse

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“Parabolic SAR plots a trailing reference and switches side after a crossing under its algorithm. The name stop-and-reverse describes the calculation; it is not an instruction to reverse every real position.”

“A candidate value is the previous SAR plus an acceleration factor times the distance from SAR to the trend extreme. Common settings start the factor at point zero two and increase it toward a point two cap as new extremes occur.”

“Actual implementations also constrain candidates using prior highs or lows and reset on reversal. Initialization, clamps and reversal rules can differ by platform.”

“The dots in this schematic trail the trend and then change side. In a range, repeated switches can produce whipsaws and costs. A dot is an analytical reference, not a guaranteed fill. If you use it in an exit hypothesis, model gaps and execution and decide whether reversals require additional context.”

**Visual/demo cues (not spoken):** Trace the gold dots, then the side switch after the trend turns. Point to Reversal ≠ profit.

**Student prompt (spoken):** “Why might SAR perform poorly as an automatic reversal rule in a range?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “Frequent price crossings can trigger repeated reversals, whipsaws and transaction costs.”

**Transition (spoken):** “Let's compare three frequently grouped momentum tools without confusing their scales.”

---

## Slide 49 — Trading oscillators: RSI, Stochastic and MACD

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“RSI, Stochastic and MACD are often discussed together, but they do not calculate the same thing. RSI compares smoothed gains with losses. Stochastic locates the close within recent high-low extremes. MACD compares two moving averages and then smooths their difference.”

“RSI and Stochastic use zero-to-one-hundred scales. MACD is unbounded and expressed in price units. A value of eighty has a recognizable scale meaning for the first two, but not the same meaning for MACD.”

“These tools can also repeat related information. If recent price momentum is strong, several transformations may appear supportive at once. That is not three independent confirmations.”

“Our task is to understand the input relationship before interpreting the output. Conventional extreme levels describe conditions; they do not command reversal trades. Choose one question at a time and ask what the reading leaves uncertain about context, timing and risk.”

**Visual/demo cues (not spoken):** Use the RSI-style figure with 70 / 30 lines as a scale illustration; do not claim it depicts all three calculations.

**Student prompt (spoken):** “Which of these three tools is not bounded between zero and one hundred?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “MACD. It is a difference of price EMAs and is in price units.”

**Transition (spoken):** “Now we'll specify RSI closely enough to reproduce it by hand.”

---

## Slide 50 — Relative Strength Index (RSI)

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“RSI starts with close-to-close changes. Positive changes contribute gains; negative changes contribute loss magnitudes. We compare smoothed average gain with smoothed average loss.”

“The formula is one hundred minus one hundred divided by one plus their ratio. For Wilder RSI, seed both averages using the first n changes, then update each with n minus one times its previous value plus the new gain or loss, all divided by n. That seed needs n plus one closes.”

“Seventy and thirty are conventional references, not automatic reversal points. Strong trends can keep RSI near an extreme. Divergence is a possible weakening-momentum interpretation, not a clock for the next entry.”

“Edge cases matter. Up-only data with no average loss produces one hundred; down-only data produces zero. An entirely flat series gives a zero-over-zero ratio, so software conventions differ. Our lab explicitly uses neutral fifty for that case.”

**Visual/demo cues (not spoken):** Point to the 70 and 30 references, then the formula and smoothing cards. State that the plotted teaching path is schematic.

**Student prompt (spoken):** “How many closes are required to seed a five-change RSI window?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “Six closes, because five differences require six observations.”

**Transition (spoken):** “We'll now reproduce the lab's seed and update, rather than relying on a black-box reading.”

---

## Slide 51 — Lab · Wilder RSI from specified closes

**Approximate timing:** 9 minutes total — coach 4; student activity / pause 5.

**Spoken script:**

“The default period is five. The closes are 100, 102, 101, 104, 103, 105 and 106. Read the changes first: plus two, minus one, plus three, minus one, plus two, plus one.”

“Seed from the first five changes. Gains total seven, so average gain is 1.4. Loss magnitudes total two, so average loss is point four. At close six, the gain-loss ratio is 3.5, giving RSI about 77.7778.”

“Now incorporate the final plus-one change using Wilder's update. Average gain becomes four times 1.4 plus one, divided by five: 1.32. Average loss becomes four times point four plus zero, divided by five: point 32. The latest RSI is approximately 80.4878.”

“The panel should show seed at close six and one recursive update. An extreme reading is not an automatic sell. We'll change inputs, test a flat-series convention and demonstrate missing-data errors so that the calculation and its limits are transparent.”

**Visual/demo cues (not spoken):** Point to Period n=5, the exact closes, Latest RSI 80.4878, average gain 1.32, average loss 0.32, Seed at close 6, Recursive updates 1. Use the detailed run sheet below.

**Student prompt (spoken):** “Explain why the last average gain is 1.32 rather than simply recomputing a rolling five-change mean.”

**Pause / activity (not spoken):** Use the five-minute student practice allowance to predict, enter and explain the specified inputs.

**Expected answer / debrief (spoken):** “The lab uses Wilder recursion after the initial seed: (4×1.4+1)/5. It is not a new simple moving average window.”

### Lab demonstration run sheet

**Exact default seed and update**

| Close number | Close | Change | Gain | Loss magnitude | Calculation stage |
|---|---|---|---|---|---|
| 1 | 100 | — | — | — | Initial observation |
| 2 | 102 | +2 | 2 | 0 | Seed change 1 |
| 3 | 101 | −1 | 0 | 1 | Seed change 2 |
| 4 | 104 | +3 | 3 | 0 | Seed change 3 |
| 5 | 103 | −1 | 0 | 1 | Seed change 4 |
| 6 | 105 | +2 | 2 | 0 | Seed change 5 |
| 7 | 106 | +1 | 1 | 0 | One recursive update |

At n=5 and close 6: average gain = (2+0+3+0+2)/5 = **1.4**; average loss = (0+1+0+1+0)/5 = **0.4**. RS=3.5; seed RSI=100−100/(1+3.5)=**77.7778** (rounded). The result panel displays the latest value, not a separate seed-number row; explain the seed on a teaching board / verbally.

At close 7: average gain=(4×1.4+1)/5=**1.32**; average loss=(4×0.4+0)/5=**0.32**; RS=4.125; latest RSI=100−100/5.125=**80.4878** (rounded). Panel: **Seed at close 6**, **Recursive updates 1**.

| Step | Exact action | Expected result |
|---|---|---|
| 1 | **Reset lab**; confirm period **5**, closes **100,102,101,104,103,105,106**. | Latest RSI 80.4878; latest averages 1.32 / 0.32. |
| 2 | Set **period 2**, then closes **100,100,100**. | RSI 50 by this lab's explicit all-flat convention; other platforms may differ. |
| 3 | Keep period 2; enter **100,101,102,103**. | RSI 100: average loss is zero while average gain is positive. Not an automatic sell. |
| 4 | Enter **103,102,101,100**. | RSI 0: gains zero with positive losses. Not an automatic buy. |
| 5 | Enter **100,,102**. | Nonempty comma-separated data error; no calculated reading. |
| 6 | Set period **5** and closes **100,101,102**. | Error: period 5 needs at least 6 closes for 5 changes. |
| 7 | **Reset lab**. | Original default restored. |

**Input bounds:** Integer period 2–20; 3–40 closes; at least n+1 closes; each close finite, positive and ≤1,000,000. Temporary errors while replacing a sequence are expected; finish the input before discussing the result. The chart shows only the computed seed / recursive RSI points, not the full price history.

**Transition (spoken):** “Now we'll add volume weighting, where data provenance becomes essential.”

---

## Slide 52 — VWAP: volume-weighted average price

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“VWAP weights price observations by their associated volume. With price-volume pairs 100 with size two and 110 with size one, the weighted sum is 310 and total size is three. VWAP is approximately 103.33.”

“Exact trade VWAP uses execution prices and sizes. A chart calculation may instead multiply each bar's typical price by bar volume, which is an approximation. Session VWAP resets at a chosen boundary; anchored VWAP begins at a chosen event. State that choice.”

“Volume provenance matters as much as the formula. Exchange data cover that venue's trades. OTC forex tick counts are a broker-specific activity proxy, not consolidated global traded size. Crypto coverage is also venue and product specific.”

“Price above VWAP does not automatically make a good long. The benchmark describes the covered observation set. Context, trigger, risk and costs are still needed, and a tick-weighted proxy is not equivalent to actual trade-volume VWAP.”

**Visual/demo cues (not spoken):** Point to Price / session VWAP and Reset / anchor changes the benchmark. Rehearse (100×2+110×1)/3.

**Student prompt (spoken):** “What must you disclose before comparing two VWAP readings?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “Anchor / reset period, price approximation, volume unit, venue coverage and data source.”

**Transition (spoken):** “Next, we'll return to price-only momentum with MACD.”

---

## Slide 53 — MACD indicator

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“The common MACD line is the twelve-period EMA of closes minus the twenty-six-period EMA. The signal line is a nine-period EMA of that difference. The histogram is MACD minus its signal line.”

“Those three components answer related but different questions. The zero line compares the fast and slow price averages. A signal cross compares MACD with its own smoothing. A shrinking histogram describes a narrowing difference, not necessarily a change in the larger price trend.”

“A signal cross can occur while MACD remains below zero. That is not contradictory; it reflects different reference relationships. Because MACD is in price units, an absolute reading is not directly comparable across assets with very different prices.”

“Seeds and warm-up influence early values. In ranges, repeated crosses can whipsaw. Treat a cross or divergence as a defined condition inside a process, not a guaranteed reversal or a substitute for an observable price trigger.”

**Visual/demo cues (not spoken):** Point to the MACD line / signal line label, then Histogram = difference. Clarify that the plotted geometry is schematic, not computed from lab data.

**Student prompt (spoken):** “Can a bullish signal-line cross occur below MACD zero?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “Yes. MACD can rise above its signal while the fast price EMA remains below the slow price EMA.”

**Transition (spoken):** “Stochastic asks a different question: where is the close inside its recent range?”

---

## Slide 54 — Stochastic oscillator

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“Raw Stochastic percent K is one hundred times the close's distance above the window's lowest low, divided by the window's highest-high minus lowest-low range.”

“With a close of 108, low of 100 and high of 110, the reading is eighty. That means the close is eighty percent of the way from the selected low to high. It does not mean an eighty percent probability of anything.”

“Fast and slow variants add smoothing. A common fast percent D uses a three-bar average of raw percent K, while slow versions also smooth percent K. Record the window and both smoothing settings.”

“Conventional eighty and twenty levels can remain extreme during persistent trends. Also check the denominator: if the whole window has high equal to low, the formula is undefined. Document a platform convention instead of silently turning that case into a trading signal.”

**Visual/demo cues (not spoken):** Point to %K / smoothed %D and the upper / lower reference zones. Rehearse 100×(108−100)/(110−100)=80.

**Student prompt (spoken):** “Does a Stochastic reading of eighty mean an eighty percent chance of reversal?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “No. It describes relative close location within the selected range, not a probability.”

**Transition (spoken):** “Let's compare that bounded reading with an unbounded deviation measure.”

---

## Slide 55 — CCI: commodity channel index

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“CCI compares typical price with its average, scaled by mean absolute deviation. Typical price is high plus low plus close, divided by three.”

“The denominator is point zero one five times the mean absolute deviation of typical prices from the selected average. It is not standard deviation. In our example, typical price is 103, mean is 100 and mean deviation is two. Three divided by point zero three gives CCI one hundred.”

“The name commodity channel index does not limit it to commodities. The important issue is how the calculation behaves on the chosen data and timeframe.”

“CCI is unbounded. Plus and minus one hundred are conventional references, not hard limits or automatic reversal instructions. A zero mean deviation makes the formula undefined, so implementation conventions matter. Before interpreting an extreme, check regime, location, source and whether the current bar is complete.”

**Visual/demo cues (not spoken):** Point to +100, 0 and −100 on the schematic. Distinguish mean absolute deviation from standard deviation in the formula card.

**Student prompt (spoken):** “What is wrong with calling plus one hundred CCI a hard upper limit?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “CCI is unbounded; plus one hundred is a conventional reference and values may exceed it.”

**Transition (spoken):** “Next, we'll use ATR to set an envelope width.”

---

## Slide 56 — Keltner Channels

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“A common modern Keltner Channel uses an EMA center with upper and lower bands based on ATR. This course's example is EMA twenty of closes plus or minus two times ATR ten.”

“With center 100 and ATR three, the upper channel is 106 and lower channel is 94. Compare that with Bollinger Bands, where width came from standard deviation. Both describe an envelope, but the width calculation differs.”

“Keltner versions are not universal. Original formulations and modern platforms may use different centers, lengths, sources and multipliers. Record the actual settings rather than relying on the name alone.”

“Price can travel along an outer channel during a trend. A touch does not automatically imply mean reversion, and expanding width does not establish direction. Use the channel for a stated question, then evaluate a separate trigger, contradiction and cost-aware risk process.”

**Visual/demo cues (not spoken):** Use the envelope schematic as qualitative geometry. Rehearse center 100 ±2×ATR3 = 106 / 94; distinguish these from the earlier Bollinger example 104 / 96.

**Student prompt (spoken):** “What makes this modern Keltner example different from Bollinger Bands?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “ATR determines the width and an EMA is the center here; Bollinger's example uses SMA and standard deviation.”

**Transition (spoken):** “Now we'll decide how much indicator information is actually useful.”

---

## Slide 57 — How to use indicators the right way

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“Give each tool a job. For example, an MA slope may describe trend context, ATR may normalize a distance, and a completed price response at a zone may supply the trigger. Document the inputs and rules.”

“Then challenge duplication. MA and MACD share moving-average price information. RSI and Stochastic can both reflect related momentum conditions. Agreement does not create independent corroboration simply because the screen has multiple panels.”

“Compare the process with a simpler price-only baseline. Test fixed definitions across trending, ranging and transitioning periods, including unseen observations. Incorporate warm-up, costs and prices that could actually have been executed.”

“If adding a tool makes the explanation less consistent, remove it. A useful process should help us decide what evidence is sufficient and what would invalidate the idea. It should not require a continually changing collection of settings until a historical chart looks convincing.”

**Visual/demo cues (not spoken):** Point to the MA schematic while assigning hypothetical MA20 slope / ATR14 distance / completed price-trigger roles from the cards.

**Student prompt (spoken):** “Are MA and MACD agreement two independent confirmations?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “No. Both transform related price / moving-average data; their incremental usefulness must be evaluated.”

**Transition (spoken):** “Let's identify the main failure modes before the indicator quiz.”

---

## Slide 58 — Risks of technical indicators

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“Indicators can appear precise while the decision remains uncertain. Smoothing creates lag; increasing sensitivity can create repeated false turns. A trend tool that looks helpful in persistent movement may be costly in a range.”

“Data and implementation can also distort the picture. Missing history, different price sources, inadequate warm-up and future-bar calculations affect reproducibility. A still-forming bar can change normally; historical repainting or look-ahead needs separate scrutiny.”

“Overfitting is another risk. If we try many settings and keep only the most attractive historical result, the apparent edge may come from selection rather than a robust relationship.”

“Execution remains outside the clean indicator line. Spread, fees, financing, gaps and slippage can erase a chart-based advantage. Stops cannot guarantee the modeled loss bound. We are learning to question the display, document the process and preserve a no-trade option—not to search for a universally best parameter.”

**Visual/demo cues (not spoken):** Use Excursion / Back inside to show how an attractive signal can fail after a break; relate that price failure to lagging indicators.

**Student prompt (spoken):** “Name one calculation risk and one execution risk.”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “Calculation examples: look-ahead, warm-up or source differences. Execution examples: spread, slippage, gaps or nonfills.”

**Transition (spoken):** “Let's test both the arithmetic and the limitations.”

---

## Slide 59 — Checkpoint · indicators

**Approximate timing:** 5 minutes total — coach 2; student activity / pause 3.

**Spoken script:**

“This checkpoint is about reasoning, not a trading qualification. Read each question and the options before selecting anything. I will give you twenty seconds to think, then ask for both an answer and the reason. Do not use the colored feedback as a substitute for explanation. An incorrect first choice is useful if it reveals which definition needs work. After feedback appears, the answer buttons lock for that question; use Next question to continue.”

**Visual/demo cues (not spoken):** Stay on slide 59. Read each displayed question in order. At completion, the score summarizes first choices; it is not a qualification. Use **Previous question** to revisit feedback or **Reset quiz** to start again. Do not click the deck's Next button when you mean Next question.

### Question 1

**Student prompt (spoken):** “H 108, L 103, previous close 100 gives true range… Option 1: 5. Option 2: 8. Option 3: 3.”

**Pause / visual cue (not spoken):** Allow **20 seconds** before revealing; ask one learner for the reasoning. Click the selected option, read the feedback, then use **Next question** where enabled. No live chart or fill is implied.

**Correct answer:** Option **2 — 8**.

**Debrief (spoken):** “TR=max(108−103,|108−100|,|103−100|)=max(5,8,3)=8. It includes the gap and does not indicate direction. If your first choice differed, restate the relevant definition before we move on.”

### Question 2

**Student prompt (spoken):** “RSI at 78 means… Option 1: An automatic sell. Option 2: Recent gains dominate under the chosen smoothing. Option 3: A reversal is scheduled.”

**Pause / visual cue (not spoken):** Allow **20 seconds** before revealing; ask one learner for the reasoning. Click the selected option, read the feedback, then use **Next question** where enabled. No live chart or fill is implied.

**Correct answer:** Option **2 — Recent gains dominate under the chosen smoothing**.

**Debrief (spoken):** “An extreme summarizes recent movement. It can persist in a trend; context and a trigger are still needed. If your first choice differed, restate the relevant definition before we move on.”

### Question 3

**Student prompt (spoken):** “MACD and an MA agreeing means… Option 1: Two independent confirmations. Option 2: Certainty. Option 3: Potentially correlated evidence from price.”

**Pause / visual cue (not spoken):** Allow **20 seconds** before revealing; ask one learner for the reasoning. Click the selected option, read the feedback, then use **Next question** where enabled. No live chart or fill is implied.

**Correct answer:** Option **3 — Potentially correlated evidence from price**.

**Debrief (spoken):** “Both use moving-average transformations of the same price data. Agreement is not statistical independence. If your first choice differed, restate the relevant definition before we move on.”

### Question 4

**Student prompt (spoken):** “A forex tick-weighted VWAP is… Option 1: Consolidated actual global forex volume VWAP. Option 2: A broker-data proxy with a stated anchor. Option 3: Identical on all feeds.”

**Pause / visual cue (not spoken):** Allow **20 seconds** before revealing; ask one learner for the reasoning. Click the selected option, read the feedback, then use **Next question** where enabled. No live chart or fill is implied.

**Correct answer:** Option **2 — A broker-data proxy with a stated anchor**.

**Debrief (spoken):** “Tick counts and their feed coverage are limited proxies. They are not a consolidated record of global traded size. If your first choice differed, restate the relevant definition before we move on.”

**Student activity / expected response:** After the last debrief, allow up to **one minute** for learners to name one corrected misconception. Accept a reasoned correction, not merely the correct option number.

**Transition (spoken):** “Keep the definitions you just explained. We will build the next module on those definitions rather than treating the tools as separate predictions.”

**Break cue (not spoken):** Take the planned **10-minute break** here; this time is separate from the slide's contact timing. On return, ask learners to state one observation-versus-prediction distinction before advancing.

---

## Slide 60 — Fibonacci and Elliott waves

**Approximate timing:** 2 minutes total — coach 1.5; student activity / pause 0.5.

**Spoken script:**

“Fibonacci grids and Elliott wave labels provide additional ways to structure a hypothesis. They can organize possible retracement areas, extension references or directional sequences, but they add subjectivity rather than removing uncertainty.”

“For Fibonacci, the crucial decisions are swing anchors, direction and projection convention. For Elliott, they are wave degree, rule compliance and alternative counts.”

“Use these approaches within context. A ratio near an established zone may make a location worth observing, but the ratio does not cause a response. A rule-compliant wave count may still be an unsuccessful forecast.”

“Our standard does not change: define the observation, trigger, contradiction and exit logic, then evaluate risk and costs. Avoid using a new anchor or a relabeled wave merely to rescue a failed idea. The skill is making the framework transparent enough to challenge, not making every chart fit a preferred story.”

**Visual/demo cues (not spoken):** Point to Low 100 → high 120 and the retracement labels. Introduce wave theory as a separate framework, not confirmation of the ratio grid.

**Student prompt (spoken):** “What are the main subjective choices in these two approaches?”

**Pause / activity (not spoken):** Allow about 20–30 seconds for one concise response.

**Expected answer / debrief (spoken):** “Fibonacci swing anchors / projection convention and Elliott degree / labeling / alternative counts.”

**Transition (spoken):** “Let's begin with directional retracement arithmetic.”

---

## Slide 61 — Fibonacci trading: retracements

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“Our completed upward move runs from low 100 to high 120, a range of twenty. Retracement levels are measured back from the endpoint, so for an upward move we subtract a fraction of the range from the high.”

“At 38.2 percent, subtract 7.64 from 120 to get 112.36. At fifty percent, subtract ten to get 110. At 61.8 percent, subtract 12.36 to get 107.64. Fifty percent is a conventional midpoint, not a Fibonacci sequence ratio.”

“If the completed move is downward from 120 to 100, measure recovery upward from the low instead. The 38.2 percent reference becomes 107.64 and the 61.8 percent reference becomes 112.36.”

“The arithmetic depends on chosen anchors. Wick-versus-body selection and timeframe can change them. These levels are observation references, not automatic entries or guaranteed reactions. Keep the direction explicit before interpreting the number.”

**Visual/demo cues (not spoken):** Point to 38.2%: 112.36, 50%: 110 and 61.8%: 107.64 on the upward schematic.

**Student prompt (spoken):** “For a downward 120→100 move, is 107.64 the 61.8% retracement?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “No. It is 38.2% recovery from the low; 61.8% is 112.36.”

**Transition (spoken):** “Extensions go beyond the original move and require an equally clear convention.”

---

## Slide 62 — Fibonacci extensions: define the projection

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“Extension tools can use different anchor conventions. In this course, the two-anchor upward formula is low plus the ratio times the range. The downward formula is high minus the ratio times the range, with ratios greater than one.”

“For low 100 and high 120, the upward 127.2 percent reference is 125.44, and the 161.8 percent reference is 132.36. These measure beyond the original twenty-unit move.”

“A three-point projection is different. It takes the initial swing length and projects from a later pullback endpoint C. Without specifying C, we cannot claim the same result.”

“Targets remain conditional. A ratio extension is not a price magnet, and nearer zones, realistic movement and risk may matter first. Label the convention so another person can reproduce the level. Precision in calculation does not reduce the subjectivity of anchor selection or guarantee that price will reach the reference.”

**Visual/demo cues (not spoken):** Use the Fibonacci figure as anchor context; extension values 125.44 and 132.36 are in the text, not drawn as calibrated lines.

**Student prompt (spoken):** “What extra information is needed for a three-point projection?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “The pullback endpoint C, together with the initial swing range and direction.”

**Transition (spoken):** “Let's switch direction in the lab and check the numbers before interpreting them.”

---

## Slide 63 — Lab · Fibonacci with explicit direction

**Approximate timing:** 9 minutes total — coach 4; student activity / pause 5.

**Spoken script:**

“The default anchors are low 100 and high 120, with an upward completed move. The range is twenty. Retracements should show 115.28, 112.36, 110, 107.64 and 104.28 for the five displayed ratios. Extensions should show 125.44, 132.36 and 140.”

“Now change Completed move to Down: high to low. Keep the anchors unchanged. Retracements become 104.72, 107.64, 110, 112.36 and 115.72. The two-anchor downward extensions are 94.56, 87.64 and 80.”

“Explain why direction changes the endpoint from which retracement is measured. We are not reversing the meaning of the ratio; we are changing which completed move is being retraced.”

“Next, enter equal low and high anchors. The lab should reject the zero-range swing. Reset lab returns the default upward example. These are positive-price learning inputs with explicit formulas, not live trading levels. A nonpositive extension is reported as outside that domain rather than quietly hidden.”

**Visual/demo cues (not spoken):** Use Swing low 100, Swing high 120 and Completed move selector. Demonstrate Up → Down, equal anchors, then Reset lab. Use the detailed run sheet below.

**Student prompt (spoken):** “Explain the downward 127.2% extension without using the screen answer.”

**Pause / activity (not spoken):** Use the five-minute student practice allowance to predict, enter and explain the specified inputs.

**Expected answer / debrief (spoken):** “120−1.272×20=94.56 under the two-anchor convention; a three-point extension would need C.”

### Lab demonstration run sheet

**Formula convention:** D=H−L. Up retracement H−rD; down retracement L+rD. Up two-anchor extension L+rD; down two-anchor extension H−rD. No third pullback endpoint C is used.

| Ratio | Up retracement, L100 → H120 | Down retracement, H120 → L100 |
|---|---|---|
| 23.6% | 115.28 | 104.72 |
| 38.2% | 112.36 | 107.64 |
| 50.0% | 110 | 110 |
| 61.8% | 107.64 | 112.36 |
| 78.6% | 104.28 | 115.72 |

| Extension ratio | Up, L+rD | Down, H−rD |
|---|---|---|
| 127.2% | 125.44 | 94.56 |
| 161.8% | 132.36 | 87.64 |
| 200.0% | 140 | 80 |

**Demo sequence:** Click **Reset lab**; confirm **Swing low 100**, **Swing high 120**, **Completed move: Up: low → high**. Have students calculate 61.8% before reading the panel. Select **Down: high → low** without swapping numeric fields; compare both tables above. Set **Swing high 100** to trigger the high-must-exceed-low error. Click **Reset lab**.

**Optional domain demonstration:** Set low 1, high 10, direction Down. The 127.2% extension is 10−1.272×9=−1.448, explicitly flagged outside the positive-price domain. It is not an executable recommendation. Reset afterwards.

**Instructor debrief (spoken):** “We changed the completed move, not the definition of the anchors. Fifty percent is a conventional midpoint. Ratios and subjective anchors cannot guarantee a response.”

**Transition (spoken):** “Now let's distinguish Elliott's hard constraints from softer tendencies.”

---

## Slide 64 — Elliott wave theory: impulse and corrective waves

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“A standard Elliott impulse has five waves, with one, three and five moving with the impulse and two and four correcting. The schematic then shows an A-B-C correction, which is one idealized corrective shape.”

“Keep the standard impulse rules distinct from guidelines. Wave two must not reach or pass wave one's start. Wave three is not the shortest of waves one, three and five. Wave four does not overlap wave one territory in a standard impulse.”

“Alternation between two and four and Fibonacci proportions are guidelines, not universal requirements. Diagonals are a separate model that can permit overlap. Corrections also include flats and triangles, so not every correction is a simple zigzag.”

“Real labels involve degree choices and competing counts. A count can satisfy rules and still fail as a forecast. State what would invalidate each interpretation, and do not keep relabeling indefinitely to avoid acknowledging contradictory evidence.”

**Visual/demo cues (not spoken):** Trace 1–2–3–4–5 then A–B–C. Explain that the figure is an idealized impulse / zigzag, not a live labeled chart.

**Student prompt (spoken):** “Is perfect alternation between waves two and four a hard standard impulse rule?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “No. It is a guideline; the wave-three length constraint is a hard standard impulse rule.”

**Transition (spoken):** “Let's check the directional arithmetic and rule distinction.”

---

## Slide 65 — Checkpoint · Fibonacci and waves

**Approximate timing:** 5 minutes total — coach 2; student activity / pause 3.

**Spoken script:**

“This checkpoint is about reasoning, not a trading qualification. Read each question and the options before selecting anything. I will give you twenty seconds to think, then ask for both an answer and the reason. Do not use the colored feedback as a substitute for explanation. An incorrect first choice is useful if it reveals which definition needs work. After feedback appears, the answer buttons lock for that question; use Next question to continue.”

**Visual/demo cues (not spoken):** Stay on slide 65. Read each displayed question in order. At completion, the score summarizes first choices; it is not a qualification. Use **Previous question** to revisit feedback or **Reset quiz** to start again. Do not click the deck's Next button when you mean Next question.

### Question 1

**Student prompt (spoken):** “Up move 100→120, 61.8% retracement is… Option 1: 112.36. Option 2: 107.64. Option 3: 132.36.”

**Pause / visual cue (not spoken):** Allow **20 seconds** before revealing; ask one learner for the reasoning. Click the selected option, read the feedback, then use **Next question** where enabled. No live chart or fill is implied.

**Correct answer:** Option **2 — 107.64**.

**Debrief (spoken):** “Measure back from the high: 120−.618×20=107.64. 132.36 is a two-anchor upward 161.8% extension. If your first choice differed, restate the relevant definition before we move on.”

### Question 2

**Student prompt (spoken):** “Two-anchor downward 127.2% extension for H 120, L 100 is… Option 1: 94.56. Option 2: 125.44. Option 3: 107.64.”

**Pause / visual cue (not spoken):** Allow **20 seconds** before revealing; ask one learner for the reasoning. Click the selected option, read the feedback, then use **Next question** where enabled. No live chart or fill is implied.

**Correct answer:** Option **1 — 94.56**.

**Debrief (spoken):** “H−1.272×(H−L)=120−25.44=94.56. A three-point projection would require another anchor. If your first choice differed, restate the relevant definition before we move on.”

### Question 3

**Student prompt (spoken):** “Which is a standard impulse rule rather than a guideline? Option 1: Wave 2 and 4 must alternate perfectly. Option 2: Wave 3 cannot be the shortest of 1,3,5. Option 3: Every wave must match an exact Fibonacci ratio.”

**Pause / visual cue (not spoken):** Allow **20 seconds** before revealing; ask one learner for the reasoning. Click the selected option, read the feedback, then use **Next question** where enabled. No live chart or fill is implied.

**Correct answer:** Option **2 — Wave 3 cannot be the shortest of 1,3,5**.

**Debrief (spoken):** “The wave-3 length constraint is a standard impulse rule. Alternation and ratio relationships are guidelines; diagonals use different rules. If your first choice differed, restate the relevant definition before we move on.”

**Student activity / expected response:** After the last debrief, allow up to **one minute** for learners to name one corrected misconception. Accept a reasoned correction, not merely the correct option number.

**Transition (spoken):** “Keep the definitions you just explained. We will build the next module on those definitions rather than treating the tools as separate predictions.”

---

## Slide 66 — Market profile and volume analysis

**Approximate timing:** 2 minutes total — coach 1.5; student activity / pause 0.5.

**Spoken script:**

“Profiles ask where observations are concentrated across price, rather than simply how price evolved across time. That shift can be useful, but first specify what is being counted.”

“Traditional TPO Market Profile records time-bracket visits at price. Volume profile records traded size at price. Those distributions need not agree. The side-by-side figure deliberately gives them different shapes.”

“Before interpreting either, identify instrument, venue, session, price-bin size and observation window. For volume, specify whether the units are executed contracts, coins, shares or a tick-count proxy. For order flow, distinguish executed classifications from displayed resting orders.”

“We will use acceptance and rejection as hypotheses about observed behavior, not as guarantees. A profile node does not identify participant intent, and the result can change when the session or binning changes. Data provenance is part of the analysis, not a footnote to it.”

**Visual/demo cues (not spoken):** Point left to TPO: time visits and right to Volume: traded size. Compare the differing longest rows.

**Student prompt (spoken):** “Could the two POCs differ on the same market and session?”

**Pause / activity (not spoken):** Allow about 20–30 seconds for one concise response.

**Expected answer / debrief (spoken):** “Yes. Time visits and executed size can concentrate at different price rows.”

**Transition (spoken):** “Let's define volume before using it as evidence.”

---

## Slide 67 — Volume foundations and data limitations

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“Volume means little until we know the unit and coverage. On an exchange, it can describe executed shares, contracts or other units on that venue. Each transaction still has both a buyer and a seller.”

“OTC forex is different. Retail tick volume counts activity on a broker feed; it is not consolidated actual global traded size. A futures market's volume can provide another reference, but it is not identical to all spot forex activity.”

“Crypto coverage is venue and product specific too. Aggregated data can omit important markets or include unreliable observations. Compare like with like: units, sessions and sources.”

“A large volume bar can accompany continuation, reversal or an absorption hypothesis. The price response matters. Do not infer direction or participant identity from height alone. If the data cannot support the claim, narrow the claim rather than treating a proxy as complete evidence.”

**Visual/demo cues (not spoken):** Point to interval volume bars below the synthetic price path and the Coverage matters label.

**Student prompt (spoken):** “What is the defensible description of a retail forex tick-volume bar?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “A broker-feed activity proxy; not consolidated actual global forex traded size.”

**Transition (spoken):** “Now we'll examine time-at-price visitation separately.”

---

## Slide 68 — Market Profile: TPO time at price

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“Traditional Market Profile divides a session into time brackets and price rows. A TPO records that a row was visited during a bracket, usually once for that bracket. Thirty minutes is a common bracket choice, not a universal requirement.”

“The TPO point of control is the row with the most TPOs. A value area often encloses roughly seventy percent of TPOs, with different expansion and tie rules across implementations. Initial balance commonly uses the first two thirty-minute brackets.”

“This is not an exact stopwatch showing seconds at each price. It is a visitation approximation. Nor is it a volume count. Repeated visits can support an acceptance interpretation; sparse tails can support a rejection interpretation.”

“Check how price behaves afterward and compare evolving with prior-session context. Seventy percent is a convention, not a confidence interval or promised probability of containment. Session and row choices influence the profile's apparent shape.”

**Visual/demo cues (not spoken):** Focus on the left profile, TPO: time visits. Point to its longest row as a schematic TPO POC without inventing a numeric price.

**Student prompt (spoken):** “Does a row with nine TPO visits necessarily have the most executed volume?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “No. Each bracket visit says nothing about how much size traded during it; volume POC can differ.”

**Transition (spoken):** “Let's replace the counting unit with executed size.”

---

## Slide 69 — Volume profile: volume at price

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“Volume profile adds executed size into price bins over a defined window. With trade-level data, it can sum size at each row. A bar-derived implementation may allocate interval volume using assumptions, producing an approximation.”

“The volume point of control is the highest-volume row. High-volume nodes describe concentrations and low-volume nodes sparse trading. A value area often aims to enclose roughly seventy percent of the covered size under a stated algorithm.”

“A high-volume node may coincide with acceptance, but it is not guaranteed support. A low-volume zone may be crossed quickly or reject price. Those are competing behavioral hypotheses to observe, not automatic trades.”

“Session, fixed-range and visible-range profiles answer different questions. A viewport change can move a visible-range POC without any new market activity. Keep window, bins and coverage constant when comparing results, and do not assume volume POC equals time-visitation POC.”

**Visual/demo cues (not spoken):** Focus on Volume: traded size on the right. Compare its largest row with the TPO side.

**Student prompt (spoken):** “Why might a visible-range POC change when you zoom the chart?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “The covered observations / price range can change with the viewport, changing the distribution.”

**Transition (spoken):** “Order flow adds another distinction: executed aggressor classifications versus resting liquidity.”

---

## Slide 70 — Order flow: executed trades versus orders

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“A footprint may group executed volume by whether trades occurred at the bid or ask. Under the convention on this slide, delta is ask-traded volume minus bid-traded volume.”

“The rows show ask volume totaling 185 and bid volume totaling 170, so delta is plus fifteen. That does not mean there were fifteen more buyers. Every trade had both sides; the classification concerns aggressor-side execution on the covered venue.”

“Displayed depth is different. It shows resting limit orders that can be canceled, while hidden liquidity and activity elsewhere may be missing. Depth is not executed volume.”

“Positive delta with little upward progress can support an absorption hypothesis, but cannot prove the mechanism or institutional intent. Classification methods, ambiguous trades and venue coverage matter. Retail OTC forex lacks a consolidated global footprint. Ask exactly what the supplied data establish before making a broader market claim.”

**Visual/demo cues (not spoken):** Read At bid / At ask columns. Sum bid 20+35+55+60=170 and ask 50+70+40+25=185; point to delta +15.

**Student prompt (spoken):** “What is incorrect about saying “delta plus fifteen means fifteen more buyers”?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “Delta measures classified executed size under the stated convention, not participant headcount; each trade includes both a buyer and seller.”

**Transition (spoken):** “Let's test whether we can keep time, volume and order classifications separate.”

---

## Slide 71 — Checkpoint · profiles and order flow

**Approximate timing:** 5 minutes total — coach 2; student activity / pause 3.

**Spoken script:**

“This checkpoint is about reasoning, not a trading qualification. Read each question and the options before selecting anything. I will give you twenty seconds to think, then ask for both an answer and the reason. Do not use the colored feedback as a substitute for explanation. An incorrect first choice is useful if it reveals which definition needs work. After feedback appears, the answer buttons lock for that question; use Next question to continue.”

**Visual/demo cues (not spoken):** Stay on slide 71. Read each displayed question in order. At completion, the score summarizes first choices; it is not a qualification. Use **Previous question** to revisit feedback or **Reset quiz** to start again. Do not click the deck's Next button when you mean Next question.

### Question 1

**Student prompt (spoken):** “Traditional TPO Market Profile measures… Option 1: Executed size at price. Option 2: Time-bracket visits at price. Option 3: Global buy orders.”

**Pause / visual cue (not spoken):** Allow **20 seconds** before revealing; ask one learner for the reasoning. Click the selected option, read the feedback, then use **Next question** where enabled. No live chart or fill is implied.

**Correct answer:** Option **2 — Time-bracket visits at price**.

**Debrief (spoken):** “TPO records whether a price row traded during each time bracket. Volume profile measures size-at-price instead. If your first choice differed, restate the relevant definition before we move on.”

### Question 2

**Student prompt (spoken):** “A volume POC must equal a TPO POC. Option 1: True. Option 2: False. Option 3: Only with any 70% value area.”

**Pause / visual cue (not spoken):** Allow **20 seconds** before revealing; ask one learner for the reasoning. Click the selected option, read the feedback, then use **Next question** where enabled. No live chart or fill is implied.

**Correct answer:** Option **2 — False**.

**Debrief (spoken):** “Time visits and traded size can concentrate at different rows. Coverage, bins and sessions also influence both profiles. If your first choice differed, restate the relevant definition before we move on.”

### Question 3

**Student prompt (spoken):** “Ask-traded 185 and bid-traded 170 produce delta… Option 1: +15 under this convention. Option 2: −15 under every convention. Option 3: 355 more buyers.”

**Pause / visual cue (not spoken):** Allow **20 seconds** before revealing; ask one learner for the reasoning. Click the selected option, read the feedback, then use **Next question** where enabled. No live chart or fill is implied.

**Correct answer:** Option **1 — +15 under this convention**.

**Debrief (spoken):** “Ask minus bid = +15. This labels aggressor-side executed volume on the covered venue; every trade still has both a buyer and seller. If your first choice differed, restate the relevant definition before we move on.”

**Student activity / expected response:** After the last debrief, allow up to **one minute** for learners to name one corrected misconception. Accept a reasoned correction, not merely the correct option number.

**Transition (spoken):** “Keep the definitions you just explained. Now we will put all seven modules into one chart process.”

---

## Slide 72 — A repeatable chart process

**Approximate timing:** 3 minutes total — coach 2; student activity / pause 1.

**Spoken script:**

“We have learned many tools, but the finished product is one repeatable explanation. Start with the instrument, feed, session, higher timeframe and regime. Mark relevant zones and state a competing interpretation.”

“Then describe the setup and completed trigger. Write the observable contradiction before considering an entry. Add conditional exits and a time-based reassessment so that a stalled idea has a planned response.”

“Risk requires a planned distance, point value, chosen loss budget and execution assumptions. Costs and aggregate exposure matter. Gap stress can exceed the neat diagram, so a protective order is not a guaranteed loss ceiling.”

“Finally, journal the decision-time chart, parameters, rationale, actual fills and adherence. A profitable outcome does not prove good process, and a losing outcome does not automatically prove bad process. We evaluate both, separately. The no-trade case belongs in the same framework, not outside it.”

**Visual/demo cues (not spoken):** Point to Observe → test → explain on the chart; then trace the full process sequence in the note.

**Student prompt (spoken):** “What should you record before the outcome is known?”

**Pause / activity (not spoken):** Allow about one minute for individual thought and a short pair / class explanation.

**Expected answer / debrief (spoken):** “Decision-time observations, rules, alternative, invalidation, exit plan, risk / cost assumptions and no-trade condition.”

**Transition (spoken):** “Now you'll explain the complete synthetic setup yourselves.”

---

## Slide 73 — Final exercise · explain the entire chart

**Approximate timing:** 15 minutes total — coach 5; student activity / pause 10.

**Spoken script:**

“Read the setup without adding information. Daily swings are rising. On the one-hour chart, resistance is 100 to 102. A close at 103 is followed by a retest in the zone and a close at 104. The next resistance reference is 110.”

“Your task is not to issue a trade recommendation. Use the checklist and notes field to explain regime, context, setup, completed trigger, invalidation, exits, risk, costs and an alternative failed-break scenario.”

“Do not begin by choosing a position size or treating the last close as a guaranteed fill. First explain what would contradict acceptance and where a conditional exit could make sense. Then consider the stated spread and fee under an explicit model.”

“We will compare one possible worked explanation after you have written your own. No loss budget or point value is supplied, so no numerical position size can be inferred. Gaps can exceed a modeled loss. Include a defensible no-trade condition, and only check each process item when you can explain it aloud.”

**Visual/demo cues (not spoken):** Keep Show worked reasoning closed initially. Use checklist, notes textarea, progress count, Show worked reasoning / Hide worked reasoning and Reset exercise exactly as supplied. Follow the detailed activity run sheet below.

**Student prompt (spoken):** “Write your hypothesis, alternative and no-trade condition; check each process item only after explaining it.”

**Pause / activity (not spoken):** Use the ten-minute student work allowance; reserve the last two minutes for comparing explanations.

**Expected answer / debrief (spoken):** “After your independent work, let's reveal one explanation. Daily context and the break / retest support an acceptance candidate, not certainty. The worked assumed entry 104, protective reference 99 and exit 110 give risk distance 5 and gain 6: gross ratio 1.2. With total modeled cost 0.3 once per completed outcome, net gain is 5.7 and loss magnitude 5.3, giving about 1.0755. A close below 100 could invalidate analytically, but that is not the same as a protective order at 99. No size is inferred without a loss budget and point value. A reasoned no-trade conclusion is valid; the checklist is self-review, not a validated score.”

### Final exercise run sheet

1. Keep **Show worked reasoning** closed. Read the stated daily / H1 context and the cost assumptions; do not invent an instrument, point value, account balance or executable quote.
2. Ask learners to use the **Write your hypothesis, alternative and no-trade condition** notes field. For each of the seven checkboxes, require an explanation before checking it. The progress count measures self-review only.
3. Suggested analytical invalidation: a completed close below 100. Worked protective reference: 99. Explain why a close-based analytical rule and a protective order are not identical; orders can slip / gap.
4. Click **Show worked reasoning**, compare answers, then **Hide worked reasoning** if returning to independent work. Worked assumed entry 104 / exit 110 / protective 99 gives gain 6 / loss distance 5; gross ratio 6/5=1.2. Under the deck's simplified additive cost model, combine spread 0.2 and round-trip fee 0.1 once per completed outcome: total 0.3, net gain 6−0.3=5.7, loss magnitude 5+0.3=5.3, ratio 5.7/5.3≈1.0755. This is not a universal spread / fill model or a probability-weighted expected return.
5. Accept a conditional acceptance candidate, a reasoned failed-break alternative, or a defensible no-trade conclusion. No numerical position size is justified without a chosen loss budget, point value and execution stress assumptions.
6. Ask students to copy their notes outside the deck if they want to keep them. **Reset exercise** clears notes and checkboxes and hides the answer; page reload also loses memory-only work. It does not submit or grade anything.

**Seven checklist items, matched to the deck:**

1. Regime / higher timeframe: rising daily swings, with an H1 pullback or failed-break alternative.
2. Context / setup: resistance 100–102; choose whether the break and retest actually qualify.
3. Trigger: a completed close above 102 after a zone test; execution price must be modeled separately.
4. Invalidation: write one observable rule and distinguish it from a protective order.
5. Exit: use 110 as a conditional reference, plus a failure / time-based exit scenario.
6. Risk / costs: planned distance, position size, spread .2, fee .1, slippage / gaps and aggregate exposure.
7. Journal: save decision-time chart, parameters, alternative, rationale, fills and rule adherence.

**Transition (spoken):** “We'll close by separating process quality from prediction confidence.”

---

## Slide 74 — Finish with a hypothesis—not a prediction

**Approximate timing:** 2 minutes total — coach 1.5; student activity / pause 0.5.

**Spoken script:**

“The course ends with a hypothesis, not a prediction. You now have several languages for describing the same observations: swings, candle relationships, formations, transformations, ratios, waves and profiles. None removes uncertainty.”

“Keep the process simpler than the toolbox. Document your definitions and data provenance. Name the alternative that could fit the same chart, and write what would invalidate your preferred interpretation.”

“Question precise-looking ratios, indicator agreement, profile nodes and stories about hidden institutional intent. They may be useful references or hypotheses, but they are not proof of future direction.”

“When reviewing practice, separate rule adherence from outcome. Include no-trade decisions and cost-aware results, not only successful examples. Change rules through evidence rather than one emotional result. This is educational work with synthetic charts, not individualized advice or a promise of returns. The standard is a clear, repeatable explanation that remains honest when the next observation disagrees.”

**Visual/demo cues (not spoken):** Point to Observe → test → explain and the closing education-only note. Leave Awesome Trader™ ownership visible.

**Student prompt (spoken):** “Complete the sentence: “If my chart idea fails, my process should…””

**Pause / activity (not spoken):** Allow about 20–30 seconds for one concise response.

**Expected answer / debrief (spoken):** “Recognize the predefined contradiction, follow the risk / exit plan, record the evidence and reassess without inventing certainty or endlessly relabeling.”

**Transition (spoken):** “Thank you. Keep the written process and practice explanations; do not treat these synthetic examples as live recommendations.”

---

## Instructor closing and source alignment

This manuscript matches all 74 current slide numbers / titles, includes all 22 quiz questions in original order, and supplies exact default calculations for the four labs. Do not use it unchanged if the deck is edited later; recheck headings, inputs, answer keys and control labels.

**Source deck:** technical-analysis-slides.html  
**Source SHA-256:** f35bbcc1ecb7ee6a69d9d050b936e1cae55c08e33cbeb3b76d7bc922d416cc2e  
**Manuscript scope:** Technical Analysis only; no Trading Foundations content merged.

Awesome Trader™  
© 2026 Awesome Trader. All rights reserved.
