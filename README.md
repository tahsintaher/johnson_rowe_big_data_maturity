<p align="center">
  <img src="outputs/johnson_rowe_banner.jpeg" alt="johnson_rowe" width="100%">
</p>

# Johnson & Rowe: Analytics Maturity Assessment (Davenport's DELTA Plus)

> Johnson & Rowe has invested heavily in analytics, but is it changing day-to-day decisions? Where does it stand, and what should leadership fix first?

**Framework:** Davenport's DELTA Plus model (five stages of analytics maturity) · **Skills shown:** evidence mapping, maturity scoring, critical evaluation of AI output, executive communication

---

## 1. Business problem

Johnson & Rowe is a mid-sized New Zealand fashion and lifestyle retailer (40 stores, about 850 staff, NZD 180m turnover, NZD 14m marketing budget, 300,000 loyalty members). It has spent about NZD 4.5m on a marketing analytics platform, yet:

- Loyalty churn rose 8% in the past year, and the churn model is rarely used.
- About 15% of customer profiles are duplicates, and "active customer" is defined differently by region.
- Regional budgets still follow "what worked last year", and only a third of campaign managers completed analytics training.

**Questions:** How mature is the company's analytics capability, and what are the three most urgent improvements?

## 2. Approach

| Step | What was done |
|---|---|
| 1. Context mapping | Extracted the facts into a visual map of strengths and pitfalls |
| 2. Independent scoring | Mapped evidence to the seven DELTA Plus capabilities and scored each stage (1–5) using the published rubric |
| 3. AI comparison | Ran the same analysis through two generative AI tools (Gemini, Copilot), refined prompts over several rounds, then compared differences against the evidence |
| 4. Recommendations | Prioritized the three most urgent actions and wrote them as an executive briefing for the CEO |

<p align="center">
  <img src="outputs/Johnson_Rowe_Miro_Board.jpeg" alt="Johnson_Rowe_Miro_Board" width="100%">
</p>

## 3. Assessment results

| Capability | My score | Gemini | Copilot |
|---|---|---|---|
| Data | 2 | 3 | 2 |
| Enterprise | 3 | 3 | 3 |
| Leadership | 3 | 3 | 3 |
| Target | 2 | 3 | 3 |
| Analysts | 3 | 3 | 3 |
| Technology | 3 | 3 | 3 |
| Analytical Techniques | 3 | 3 | 3 |

**Overall: Analytical Aspirations (Stage 3), average about 2.7.** Investment, tools and leadership intent are in place, but adoption, data quality and governance lag behind.

**Where scores differed:**
- **Data:** Gemini credited the central database, but the 15% duplicates and inconsistent definitions show weak data quality. Copilot agreed after being challenged.
- **Target:** Both AI tools scored it higher, citing coherent, commercially important metrics. This is the main point of debate, since regional spending ignores those metrics.

<p align="center">
  <img src="outputs/DELTA_PLUS_Assessment_matrix_Johnson_Rowe.jpeg" alt="DELTA_PLUS_Assessment_matrix" width="100%">
</p>

## 4. Recommendations (in order of urgency)

1. **Data governance and standard definitions.** Set up a governance framework and a single "active customer" definition (about 3 months), then clean duplicates (about 3 months). Two analysts own the resulting data mart.
2. **Analytics-first decision-making.** A CEO and CMO directive requiring regional and brand managers to use available models and dashboards, with department heads accountable within one month.
3. **Role-based coaching and talent retention.** Replace generic courses with mandatory, hands-on workshops by role. Start with Supply Chain and Finance, and give analysts career paths and rotations to retain them.

## 5. Lessons on using AI for analysis

- AI gave weak, unframed answers until it was given the framework rubric. Frameworks make it far more reliable.
- Challenging AI to re-assess disagreements improved the results. One tool revised its scores with sound reasoning.
- Relying on AI alone risks over- or under-scoring capabilities and producing biased recommendations.

## 6. Repository structure

```
├── report/        # Assessment, briefing and reflection (PDF)
├── outputs/       # Context map and evidence-mapping table
└── README.md
```

## 7. Reference

Davenport, T. (2018). *DELTA Plus model & five stages of analytics maturity: A primer.* International Institute for Analytics.
