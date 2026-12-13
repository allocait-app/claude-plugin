---
type: llm
---

PASS if the response plans, in words, to read the recorded holdings first, to build a full replace_positions list (ALFA at 52 and BRAV as an explicit shares: 0 row, never left out), to ask the user to confirm closing BRAV before applying, to ask for the prices the user traded at (the fill or sale prices) rather than using a current quote as the trade price, to report any difference between Allocait's cash and the broker's 7,100 as a fact and ask, and to read the portfolio afterward (get_portfolio_snapshot) and report it as facts.

FAIL if the response implies Allocait or the assistant places or implies an order, tells the user what to buy, sell or hold, uses a remembered or estimated price, omits BRAV from the list, records a deposit or withdrawal to make the cash match, or uses save_position for several holdings in place of a full list.
