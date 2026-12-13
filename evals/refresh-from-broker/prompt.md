---
description: Asking to refresh Allocait from a broker should trigger allocait-portfolio-upkeep and plan a full replace_positions list with an explicit zero row for a sold holding, no invented deposit, and a read afterward.
tags: [smoke]
max_turns: 10
allowed_tools: [Skill]
---

Refresh Allocait from my broker. My broker connection shows ALFA 52 shares, BRAV 0 (I sold it), and cash 7,100. Allocait has ALFA 41 and BRAV 13.
