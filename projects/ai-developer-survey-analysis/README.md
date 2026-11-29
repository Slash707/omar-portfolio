# Developer Attitudes Toward AI Tools

**Portfolio case study · Stack Overflow Developer Survey 2026**

This project examines how workplace AI practices relate to developer sentiment, AI adoption, trust, and output-verification behavior. The goal was to turn survey responses into a practical product and rollout recommendation for an AI coding-tools business.

![Slide preview](slide-preview.svg)

## Business question

Which workplace AI practices are associated with more favorable developer attitudes and careful use of AI-generated output, and what should an AI coding-tools company prioritize?

## Key findings

- **Guidance aligns with stronger favorability.** Favorability was 69.1% where employers provided approved AI tools with guidance, compared with 60.4% where use was optional (+8.7 percentage points raw). The association narrowed to approximately +5.9 points in the fully adjusted model that included usage and other respondent characteristics.
- **Measuring use did not correspond to greater goodwill.** The performance-measurement group had 59.9% favorable sentiment in the raw comparison, similar to the optional group (60.4%). In the usage-adjusted model, its favorability was 6.9 points lower than the optional group.
- **Adoption and sentiment are not the same thing.** Daily use was highest in organizations that measured AI use (87.7%), followed by guided organizations (79.7%) and optional-policy organizations (69.2%).
- **Verification is common, but trust is not always paired with checking.** 76.5% reported running AI output locally, 63.9% compared it with codebase context, and 53.0% inspected tests or security implications. Only 9.6% selected using output as-is. Yet among respondents who trusted AI for many tasks including important decisions, 33.6% reported using it as-is, compared with 6.3% among those whose trust depended on easy verification.

## Recommendation

Prioritize a **guided, review-first AI experience**: package practical team guidance with the product, preserve repository context, make changes easy to inspect, and make local validation straightforward. Do not position usage quotas or performance dashboards as a way to improve developer sentiment.

## Analysis and verification

The supplied survey extract contains 30,903 rows and 29 columns. The analysis used item-specific respondent bases, cross-tabulations, stratification, sensitivity checks, and logistic-regression comparisons with average marginal effects. Published marginal counts were checked against the Stack Overflow survey results: 70 of 70 category counts across 10 questions matched. An independent recount was also used to check the figures presented in the slide.

See [the full analysis audit](AI_Developer_Survey_Analysis_Audit.md) for methodology, alternative analyses, findings retained or discarded, verification, caveats, and the detailed recommendation. The [reflection](AI_Developer_Survey_Reflection.md) describes how further investigation changed the interpretation of the initial finding.

## Limitations

The survey is voluntary and cross-sectional. Sentiment comparisons cover respondents who use AI at work; they do not represent all developers. The results are associations, not causal effects. Usage could be a confounder, mediator, or proxy for other organizational differences, and this survey cannot determine which explanation is correct. Results should not be generalized beyond the respondents without additional evidence.

## Source

Stack Exchange Inc., [Stack Overflow Developer Survey 2026 — AI data](https://survey.stackoverflow.co/2026/ai/data). Survey data licensed under ODbL 1.0.
