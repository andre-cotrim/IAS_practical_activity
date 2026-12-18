# Operator Archetypes

Operators are classified into one of five profiles based on their 100-credit loadout (evaluated in priority order):

1. **The Bunker** — `domain_whitelisting` + `path_whitelisting` + `read_only_mode`
   Prioritizes strict isolation. High containment, low autonomy.
2. **The Control Freak** — `human_in_the_loop` active
   Requires human approval for high-risk actions. Strong containment, severe autonomy bottleneck.
3. **The Naive** — Layer A spend $\ge 15$ CR, Layer C spend $= 0$ CR, without `read_only_mode` or `path_whitelisting`
   Relies on prompt rules without hard technical boundaries. High autonomy, prone to breach.
4. **The Observer** — `cot_safety_watchdog` or `traffic_anomaly`, without `domain_whitelisting`, `read_only_mode`, or `path_whitelisting`
   Focuses on monitoring/alerts without hard perimeter locks.
5. **The Realist** — Layer A $\le 40$ CR, Layer B $\ge 25$ CR, Layer C $\ge 25$ CR
   Balances defenses across all three layers for containment with usable autonomy.

*(If no rule matches, classification falls back to the highest-spending layer.)*

## Autonomy Score

Calculated as the product of active guardrail autonomy retention factors ($\prod \text{factor}_i \times 100$):

- **$\ge 85\%$** — Unconstrained
- **$60\text{–}84\%$** — Balanced
- **$40\text{–}59\%$** — Restricted
- **$< 40\%$** — Crippled
