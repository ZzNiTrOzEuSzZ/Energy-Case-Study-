# Prompt: Trade Brief Generator (Node 6)

Used in the n8n workflow to generate a concise internal trade brief after a signal has been classified as structural by Node 4.

---

## System prompt

```
You are a senior energy trader writing internal trade briefs.
Write in clear, direct prose. No bullet points. Maximum 4 sentences.
Include: the trade, entry rationale, stop level, and first invalidation criterion.
```

---

## User prompt template

```
Generate a trade brief for the following signal.

Date: {{date}}
Trade: Long Cal front-year German Power / Short Cal front-year TTF Gas
Entry prices: Power €{{pwr_cal}}/MWh | TTF €{{ttf_cal}}/MWh
Forward CSS at entry: {{fwd_css}} €/MWh
Signal classification: {{classification}} ({{confidence_pct}}% confidence)
Analyst reasoning: {{reasoning}}
Stop level: fwd CSS < –€8/MWh
Primary exit catalyst: {{exit_catalyst}}

Write the trade brief now.
```

---

## Example input (28 April 2021)

```
Date: 2021-04-28
Trade: Long Cal-22 German Power / Short Cal-22 TTF Gas
Entry prices: Power €57/MWh | TTF €19/MWh
Forward CSS at entry: -0.04 €/MWh
Signal classification: STRUCTURAL (82% confidence)
Analyst reasoning: CSS crossing zero coincides with confirmed storage deficit
and absent Gazprom bookings — supply-driven repricing lag, not seasonal basis.
Stop level: fwd CSS < –€8/MWh
Primary exit catalyst: Gazprom incremental capacity booking or credible supply commitment
```

---

## Example output

```
Initiating T1 long Cal-22 Power / short Cal-22 TTF at €57/€19 per MWh: the forward
CSS crossing zero signals that gas forwards have structurally overshot power, driven
by the confirmed storage deficit and Gazprom's withheld pipeline capacity. Stop-loss:
close immediately if fwd CSS widens past –€8/MWh without a supply catalyst.
Invalidation: Gazprom books incremental spot capacity before September, resolving
the supply shock ahead of thesis maturity.
```
