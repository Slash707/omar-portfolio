# Stack Overflow Developer Survey 2026: Analysis Audit

**Role:** data analyst at a company that sells AI coding tools to developers and engineering teams.\
&#x20;**Data:** `stack-overflow-survey-2026-ai.csv` (30,903 rows × 29 columns). **Deliverables:** one-slide PDF, PNG preview, this audit, a short reflection, and the code that reproduces every number.

---

## 1. Summary

**Business question.** Which employer AI practices go together with favorable developer attitudes and *careful* (verified) use, and what should our product and rollout playbook lead with?

**Answer the data supports.** Developers are most favorable toward AI where their employer provides approved tools *with guidance* (69.1% favorable vs 60.4% where use is optional). Employers that *measure* AI use get the heaviest usage (87.7% daily users) but not more favorable developers, and at equal usage levels those developers are *less* favorable (65.6% vs 77.4% for guided orgs among daily users). Trust is conditional (48.0% trust AI only when it is easy to verify; 6.6% trust it for important decisions), most developers check output before using it (76.5% run it locally), and the small high-trust group checks the least (33.6% use output as-is vs 6.3% of "verify-first" users).

**Recommendation.** Sell the guided, review-first rollout: ship guidance with the tool, make verification effortless, and do not pitch usage quotas or dashboards as a morale lever.

**Retained findings (4):** F1 guidance and favorability; F2 measuring use buys usage, not enthusiasm; F3 trust is conditional and trust outruns verification; F4 checking AI output is the norm.

**What I changed relative to the reference work (details in §7):**

1. The reference headline gap (+8.7 pp, guided vs optional) is real, but **a third to a half of it overlaps with heavier AI usage**. After adjusting for usage the association is **+4.4 to +5.9 pp**. The reference probes (experience, employer size, role) never tested usage, the largest confounder.
2. The reference slide's headline, "trust is earned through verification", is **not supported** and is partly contradicted: the highest-trust respondents are the *least* likely to verify.
3. "Performance measurement is not associated with the strongest favorability" was true but incomplete. Measured orgs equal optional orgs in raw favorability, which **hides** lower favorability at equal usage and a more polarized distribution.
4. The claim that the guided-vs-optional gap is positive in every employer-size and role stratum is true in sign only: **4 of 7** size bands and **3 of 6** role groups have CIs that exclude zero.
5. The slide labelled "N = 11,098" over three bars that cover 7,445 respondents, and described "what developers say" although the sentiment question was only asked of AI users.
6. The complexity × sentiment finding (86.7% vs 22.9%) is arithmetically right but near-tautological, so I demoted it.

---

## 2. Data and methodology

### 2.1 Data profile

- 30,903 rows, 29 columns, **0 duplicate `ResponseId`**; missing values are the literal `NA`; **no `Weight` column**, so all results are raw unweighted counts. The published AI tables match the unweighted counts exactly (§3), so the official tables appear to be unweighted too.
- Item bases differ widely (e.g., `AISentiment` 14,428; `AIUse` 13,167; `AIWorkNext` 13,162), so every figure below states its own denominator.

### 2.2 Structure I found that shapes every denominator

- **Only 16,512 respondents (53.4%) answered any of the four core AI items** (`AISentiment`, `AITrust`, `AIComplex`, `AIUse`). Completion rises with age (18–24: 40.1%; 35–44: 57.9%; 55–64: 69.3%) and differs by employment (students 38.6%, employed 57.3%).
- **`AISentiment` was never answered by anyone whose `AISelect` was only "I don't use AI tools"** (0 of 2,907). All favorability figures therefore describe **AI users at work**, not developers in general.
- Cross-tab bases: `AIUse` × `AISentiment` = **11,098** complete pairs (2,069 `AIUse` answerers lacked a sentiment answer). Models use the five main practice groups (N = **10,714**; excludes "org does not use AI" n = 173 and "not sure" n = 211).

### 2.3 Definitions

- **Favorable** = Very favorable + Somewhat favorable, as a share of *all* valid sentiment answers (Neutral and "Not sure" stay in the denominator). This reproduces the published overall figure: 8,949/14,428 = **62.0%**. Sensitivity checks use other definitions (§5.1).
- **Usage frequency** = the most frequent of the four `AIFreq_*` answers (Daily / Weekly / Monthly-infrequent); 99.9% coverage in the paired base. Daily-hours (`AIDaily`) is a finer check available only for daily users.
- **Multi-select items** (`AIWorkNext`, `AISelect`) are split on `;`; each percentage is the share of respondents answering the item who chose that option, so shares overlap.

### 2.4 Statistics

- Single proportions: Wilson 95% CI. Differences between groups: Wald 95% CI and two-proportion z-test.
- Adjusted comparisons: logistic regression of favorable (0/1) on practice group plus controls; reported as **average marginal effects in percentage points vs "optional"** (delta-method CIs). Controls: usage frequency, experience band, employer size, role group, age, industry, work setting, country (top 10 + other). Missing covariates are kept as an explicit "Unknown" level, and a complete-case rerun is reported.
- Cross-check: g-computation (predict every respondent as "approved" vs "optional", average the difference) → +5.8 pp / −7.0 pp, versus +5.9 / −6.9 from the marginal-effects table.
- Sensitivity: alternative outcome definitions and a 1–5 ordinal score (OLS, robust SE).
- Tools: Python 3.12, pandas, statsmodels 0.15, scipy; slide rendered with headless Chromium. Everything is in `code/`.

### 2.5 Process

1. Profile every column and missingness pattern → 2) reproduce the reference audit's numbers → 3) generate candidate findings (§4) → 4) probe each (stratify, change denominator, adjust, change outcome definition) → 5) verify against published counts and with an independent recount → 6) retain, correct or discard → 7) write recommendation.

---

## 3. Verification

**3.1 Published marginals.** I reproduced every published category count on the Stack Overflow AI data page (survey.stackoverflow\.co/2026/ai/data) for 10 questions: **70 of 70 category counts and 10 of 10 bases match exactly** (`data/verification_vs_published.csv`).

| Question     | Published n |  CSV n | Categories checked | Matching |
| ------------ | ----------: | -----: | -----------------: | -------: |
| AISelect     |      17,464 | 17,464 |                  5 |        5 |
| AIDaily      |      10,926 | 10,926 |                  6 |        6 |
| AISentiment  |      14,428 | 14,428 |                  6 |        6 |
| AITrust      |      14,304 | 14,304 |                  6 |        6 |
| AIComplex    |      14,341 | 14,341 |                  6 |        6 |
| AIWorkNext   |      13,162 | 13,162 |                  8 |        8 |
| AIToolSwitch |      13,144 | 13,144 |                 12 |       12 |
| AIUse        |      13,167 | 13,167 |                  7 |        7 |
| AIAvoid      |      13,857 | 13,857 |                  7 |        7 |
| AITry        |      12,637 | 12,637 |                  7 |        7 |

Further external checks: overall favorability 62.0%; my experience bands reproduce the page's sample sizes (3,306 / 4,979 / 5,546) and its 53% (1–5 yrs) vs 69% (16+ yrs) favorability.

**3.2 Independent recount of every slide number.** `verify_slide_numbers.py` recounts all slide figures using plain `csv` code (no pandas, no shared helper functions) and checks that each appears in the PDF text: **69 of 69 checks pass** (`data/slide_number_check.txt`).

**3.3 Not verifiable against a published source:** cross-tabs (the site publishes marginals only, so these are my calculations), the composite `AIFreq` chart (per-tool column mapping is undocumented), `KnowledgeSourceAI` (not published; not used), and the reference audit's "six role groups" (grouping not specified, so I built my own).

---

## 4. Findings register

| ID  | Candidate finding                                 | Verdict                     | Why                                                                                                |
| --- | ------------------------------------------------- | --------------------------- | -------------------------------------------------------------------------------------------------- |
| C1  | Approved tools + guidance → higher favorability   | **Retained (F1), modified** | Robust to experience, size, role, etc.; a third to a half overlaps with usage                      |
| C2  | Measured / expected use vs favorability           | **Retained (F2), reframed** | Raw null hides lower favorability at equal usage and higher polarization                           |
| C3  | Trust is conditional (48.0% / 6.6%)               | **Retained (F3), modified** | Dropped the "earned through verification" causal wording                                           |
| C4  | Developers check AI output                        | **Retained (F4), extended** | Added tests/security (53.0%), users-only base, by-practice and by-trust cuts                       |
| C5  | High-trust users verify least (new)               | **Retained (inside F3)**    | 33.6% vs 6.3% use as-is; large and tight CI                                                        |
| C6  | Complexity rating × favorability (86.7% vs 22.9%) | **Demoted**                 | Two attitudes about the same tool, not actionable                                                  |
| C7  | Reasons for avoiding AI × favorability            | **Discarded**               | Circular; avoidance *is* an attitude (moral/ethical 25.3% vs 82.2% for non-avoiders)               |
| C8  | Tool standardization (`AITry`) × favorability     | **Used as a probe**         | "A few approved tools" 65.3% ≈ "teams choose their own" 65.4%; it is guidance, not standardization |
| C9  | Tool-switch reason × favorability                 | **Discarded**               | Reasons are consequences of satisfaction ("better agent support" 79.6% vs "No switch" 54.6%)       |
| C10 | Experience gradient (53% → 69%)                   | **Control only**            | Already published; not our lever                                                                   |
| C11 | Hours-per-day gradient (47% → 83%)                | **Control / mediator**      | Strongest correlate of sentiment; central to F1/F2                                                 |
| C12 | Reference claim: gap positive in all strata       | **Corrected**               | Sign-true; significance only in 4/7 size bands and 3/6 role groups                                 |

## 5. Retained findings

### F1. Approved tools + guidance goes with the highest favorability

Base: respondents with valid `AIUse` and `AISentiment`, N = 11,098.

| Employer practice (AIUse)     |     n |           Favorable | 95% CI     | Daily AI users | Very favorable | Unfavorable |
| ----------------------------- | ----: | ------------------: | ---------- | -------------: | -------------: | ----------: |
| Optional, left to individuals | 3,284 | 1,984/3,284 = 60.4% | 58.7–62.1% |          69.2% |          30.3% |       21.9% |
| Some teams encourage; varies  | 1,853 | 1,181/1,853 = 63.7% | 61.5–65.9% |          77.7% |          32.5% |       21.4% |
| Approved tools + guidance     | 2,897 | 2,001/2,897 = 69.1% | 67.4–70.7% |          79.7% |          35.9% |       17.2% |
| Expected for some work        | 1,416 |   871/1,416 = 61.5% | 58.9–64.0% |          82.1% |          33.1% |       24.1% |
| Measured in performance       | 1,264 |   757/1,264 = 59.9% | 57.2–62.6% |          87.7% |          33.4% |       27.1% |
| Org does not use AI (n small) |   173 |      82/173 = 47.4% | 40.1–54.8% |          49.1% |          23.1% |       32.4% |
| Not sure                      |   211 |     128/211 = 60.7% | 53.9–67.0% |          66.8% |          28.4% |       25.1% |

- **Raw gap, guidance vs optional: +8.7 pp** (95% CI 6.3 to 11.0; p < 0.001). Encouraged vs optional is +3.3 pp (0.6 to 6.1); expected and measured are not distinguishable from optional.
- **Not explained by who the respondents are.** Adjusting for org size, role, age, industry, setting and country *raises* the gap to +10.4 pp; adding experience alone gives +8.0 pp.
- **Partly overlaps with usage.** Guided orgs have more daily users (79.7% vs 69.2%), and daily use is the strongest correlate of favorability (daily 72.1% vs weekly 38.2% vs monthly/infrequent 16.9%; by hours: 47.2% for "<1 hr, not every day" up to 82.6% for 4+ hrs). Adding usage cuts the gap to **+4.4 pp** (usage alone) and **+5.9 pp** (full model), i.e. by roughly a third to a half; both CIs exclude zero.

| Model (reference = Optional)   |      N | Approved + guidance |         Encouraged |            Expected |             Measured |
| ------------------------------ | -----: | ------------------: | -----------------: | ------------------: | -------------------: |
| unadjusted                     | 10,714 |  +8.6 (6.3 to 10.9) |  +3.2 (0.6 to 5.9) |  +1.1 (-1.9 to 4.0) |   −0.5 (-3.6 to 2.6) |
| experience                     | 10,714 |  +8.0 (5.7 to 10.3) | +2.6 (-0.1 to 5.2) |  +1.0 (-1.9 to 3.9) |   −1.2 (-4.3 to 1.9) |
| org/role/demographic controls  | 10,714 | +10.4 (8.0 to 12.8) |  +4.2 (1.6 to 6.9) |  +2.2 (-0.7 to 5.1) |   +0.2 (-3.0 to 3.4) |
| usage intensity only           | 10,714 |   +4.4 (2.1 to 6.6) | −0.4 (-3.0 to 2.1) | −4.2 (-7.1 to -1.4) | −8.0 (-11.0 to -5.0) |
| full (controls + usage)        | 10,714 |   +5.9 (3.6 to 8.2) | +0.6 (-2.0 to 3.1) |  −2.7 (-5.6 to 0.2) | −6.9 (-10.1 to -3.7) |
| full, complete-case covariates | 10,504 |   +5.8 (3.5 to 8.2) | +0.5 (-2.1 to 3.1) |  −2.6 (-5.5 to 0.3) | −7.0 (-10.2 to -3.8) |
| full + AITry (tool governance) | 10,330 |   +4.9 (2.4 to 7.4) | −0.3 (-3.0 to 2.4) | −3.6 (-6.6 to -0.6) | −7.7 (-11.0 to -4.4) |

*Reading the table:* margins are in percentage points vs "optional"; the "full" row is the headline adjusted estimate. Complete-case covariates and an added `AITry` control give +5.8 and +4.9.

Stratified gaps (guided − optional):

| Work experience | Approved + guidance |          Optional | Gap (pp) | 95% CI       |
| --------------- | ------------------: | ----------------: | -------: | ------------ |
| 1-5 yrs         |     296/506 = 58.5% |   428/801 = 53.4% |     +5.1 | -0.4 to 10.6 |
| 6-15 yrs        |   782/1,156 = 67.6% | 617/1,047 = 58.9% |     +8.7 | 4.7 to 12.7  |
| 16+ yrs         |   914/1,217 = 75.1% | 919/1,387 = 66.3% |     +8.8 | 5.4 to 12.3  |

| Employer size            | Approved + guidance |        Optional | Gap (pp) | 95% CI       |
| ------------------------ | ------------------: | --------------: | -------: | ------------ |
| Less than 20 employees   |     180/243 = 74.1% | 517/849 = 60.9% |    +13.2 | 6.8 to 19.6  |
| 20 to 99 employees       |     334/483 = 69.2% | 369/651 = 56.7% |    +12.5 | 6.9 to 18.1  |
| 100 to 499 employees     |     393/541 = 72.6% | 254/433 = 58.7% |    +14.0 | 8.0 to 20.0  |
| 500 to 999 employees     |     156/233 = 67.0% |  72/124 = 58.1% |     +8.9 | -1.7 to 19.5 |
| 1,000 to 4,999 employees |     290/451 = 64.3% | 135/233 = 57.9% |     +6.4 | -1.4 to 14.1 |
| 5,000 to 9,999 employees |     136/201 = 67.7% |  64/104 = 61.5% |     +6.1 | -5.2 to 17.5 |
| 10,000 or more employees |     417/608 = 68.6% | 134/226 = 59.3% |     +9.3 | 1.9 to 16.7  |

| Role group (my grouping) | Approved + guidance |            Optional | Gap (pp) | 95% CI       |
| ------------------------ | ------------------: | ------------------: | -------: | ------------ |
| Architect                |     207/280 = 73.9% |     181/252 = 71.8% |     +2.1 | -5.5 to 9.7  |
| Data/AI                  |     157/219 = 71.7% |     164/239 = 68.6% |     +3.1 | -5.3 to 11.4 |
| DevOps/infra/security    |     146/228 = 64.0% |      70/137 = 51.1% |    +12.9 | 2.5 to 23.4  |
| Management/founder       |     159/194 = 82.0% |     154/222 = 69.4% |    +12.6 | 4.5 to 20.7  |
| Other/student/academic   |      92/151 = 60.9% |     247/424 = 58.3% |     +2.7 | -6.4 to 11.8 |
| Software developer       | 1,240/1,823 = 68.0% | 1,167/2,007 = 58.1% |     +9.9 | 6.8 to 12.9  |

| Usage (most frequent AI tool) | Approved + guidance |            Optional | Gap (pp) | 95% CI       |
| ----------------------------- | ------------------: | ------------------: | -------: | ------------ |
| Daily                         | 1,786/2,308 = 77.4% | 1,629/2,274 = 71.6% |     +5.7 | 3.2 to 8.3   |
| Weekly                        |     197/464 = 42.5% |     303/755 = 40.1% |     +2.3 | -3.4 to 8.0  |
| Monthly/infreq                |      16/122 = 13.1% |      50/252 = 19.8% |     −6.7 | -14.5 to 1.0 |

- **Heterogeneity:** the gap is clear among daily users (+5.7), small among weekly users (+2.3, CI spans 0), and negative but not significant among monthly/infrequent users (n = 122 and 252). By daily hours it is +4.1, +4.8 and +5.6 pp in three of the lower bands, but only +0.3 pp for "<1 hr every day" and +0.2 pp at 4+ hrs/day (86.3% vs 86.2%), where favorability is already near its ceiling.
- **Guidance vs standardization:** satisfaction is flat across tool-governance styles (65.3% "a few approved tools"; 65.4% "teams choose their own"; 61.5% "mostly one approved tool"; N = 10,700), so what distinguishes this group is the *guidance*, not having one blessed tool. The `AIUse` category bundles tools and guidance, so I cannot separate them further.

**Sensitivity to the outcome definition** (marginal effects vs optional, pp):

| Outcome                           | Spec           |  Approved + guidance |               Measured |
| --------------------------------- | -------------- | -------------------: | ---------------------: |
| favorable (excl. Not sure)        | raw            |   +8.8 (6.5 to 11.1) |     −0.3 (-3.4 to 2.8) |
| favorable (excl. Not sure)        | usage-adjusted |    +4.5 (2.3 to 6.7) |   −7.9 (-11.0 to -4.9) |
| very favorable only               | raw            |    +5.7 (3.3 to 8.2) |      +3.2 (0.0 to 6.3) |
| very favorable only               | usage-adjusted |   +2.2 (-0.1 to 4.5) |     −2.6 (-5.4 to 0.2) |
| unfavorable                       | raw            |  −4.8 (-6.8 to -2.9) |      +5.0 (2.2 to 7.8) |
| unfavorable                       | usage-adjusted |   −1.6 (-3.6 to 0.4) |    +11.7 (8.8 to 14.7) |
| 1–5 sentiment score (OLS, points) | raw            | +0.21 (0.15 to 0.27) |  -0.08 (-0.16 to 0.01) |
| 1–5 sentiment score (OLS, points) | usage-adjusted | +0.08 (0.03 to 0.14) | -0.29 (-0.38 to -0.21) |

The guidance advantage keeps its sign everywhere but is small on the strictest outcome ("very favorable": +2.2, CI −0.1 to 4.5, after usage adjustment). I therefore present it as a modest, robust association rather than a large effect.

### F2. Measuring use buys usage, not enthusiasm

- **Raw:** measured 59.9% vs optional 60.4% (−0.5 pp, CI −3.7 to 2.7), no lift. Versus guided it is −9.2 pp (−12.4 to −6.0).
- **Usage:** measured orgs have the most daily users (87.7%; optional 69.2%).
- **Among daily users only:**

| Employer practice             | Daily users (n) |        Favorable among daily users |
| ----------------------------- | --------------: | ---------------------------------: |
| Optional, left to individuals |           2,274 | 1,629/2,274 = 71.6% (CI 69.7–73.5) |
| Some teams encourage; varies  |           1,440 | 1,049/1,440 = 72.8% (CI 70.5–75.1) |
| Approved tools + guidance     |           2,308 | 1,786/2,308 = 77.4% (CI 75.6–79.0) |
| Expected for some work        |           1,163 |   798/1,163 = 68.6% (CI 65.9–71.2) |
| Measured in performance       |           1,109 |   728/1,109 = 65.6% (CI 62.8–68.4) |

- **By daily hours** (favorable):

| Daily AI hours            | Approved + guidance |        Optional |        Measured |
| ------------------------- | ------------------: | --------------: | --------------: |
| <1 hour and not every day |      64/120 = 53.3% | 102/207 = 49.3% |   14/42 = 33.3% |
| <1 hour every day         |     177/297 = 59.6% | 214/361 = 59.3% |   31/70 = 44.3% |
| 1-2 hours/day             |     393/526 = 74.7% | 434/621 = 69.9% | 137/229 = 59.8% |
| 2-4 hours/day             |     516/629 = 82.0% | 380/497 = 76.5% | 163/255 = 63.9% |
| 4+ hours/day              |     632/732 = 86.3% | 498/578 = 86.2% | 383/509 = 75.2% |

- Measured is below optional in every hours band (−10 to −16 pp) and below guided by −11 to −20 pp. By frequency, measured vs optional is −6.0 pp among daily users (−9.3 to −2.6) and −20.0 pp among weekly users (n = 124; −27.9 to −12.1).
- **Adjusted** (usage + controls): measured **−6.9 pp** (−10.1 to −3.7); expected −2.7 (−5.6 to 0.2). Measured respondents are more *polarized* in raw terms: "very favorable" +3.2 pp but "unfavorable" +5.0 pp (2.2 to 7.8) vs optional (27.1% vs 21.9%), and +11.7 pp unfavorable after usage adjustment.
- **Caveat:** usage is plausibly a *mediator* (measurement → more use), so conditioning on it can bias. I therefore present **both** the raw and the usage-adjusted view; the claim I make is deliberately modest: *no evidence that measuring use raises sentiment, and lower sentiment at equal usage*.

### F3. Trust is conditional, and trust outruns verification

`AITrust` (single-select, N = 14,304): 48.0% trust AI when output is easy to verify (6,872; CI 47.2–48.9); 16.3% many tasks but not important decisions; 16.3% low-risk only; 12.3% do not trust it for most tasks; **6.6% trust it for many tasks including important decisions** (949; CI 6.2–7.1); 0.5% not sure. These are mutually exclusive categories, not additive measures.

Cross with what people do before using AI output (N = 13,135 with both answers):

| Trust response (AITrust)             |     n | Compare w/ codebase | Inspect tests/security | Use as-is (95% CI) |
| ------------------------------------ | ----: | ------------------: | ---------------------: | ------------------ |
| Trust when easy to verify            | 6,315 |               67.8% |                  54.8% | 6.3% (5.8–7.0)     |
| Many tasks, not important decisions  | 2,162 |               62.9% |                  50.7% | 16.8% (15.3–18.4)  |
| Low-risk tasks only                  | 2,104 |               59.6% |                  51.3% | 6.5% (5.5–7.6)     |
| Do not trust for most tasks          | 1,607 |               64.8% |                  59.6% | 3.4% (2.6–4.4)     |
| Many tasks incl. important decisions |   884 |               50.1% |                  39.9% | 33.6% (30.6–36.8)  |

Respondents who trust AI for important decisions are the **least** likely to compare with the codebase (50.1%) or inspect tests/security (39.9%) and the **most** likely to use output as-is: **33.6% vs 6.3%** for "verify-first" users (+27.3 pp, CI 24.1 to 30.4). Trust appears to run ahead of verification at the top end. Exploratory: measured orgs also have the highest share trusting AI for important decisions (9.7% vs 5.7% optional) and the lowest "verify-first" share (42.4% vs 48.6%).

### F4. Checking AI output is the norm

`AIWorkNext` (select-all, N = 13,162): run it locally **76.5%** (10,067; CI 75.8–77.2); compare with codebase context **63.9%**; inspect tests/security implications **53.0%**; read official docs 38.0%; search Stack Overflow 12.2%; **use as-is 9.6%** (1,265); ask a coworker 6.9%.

- The base includes 228 people who selected "I do not use AI tools". Restricting to users (n = 12,934) gives 77.6%, 64.8%, 53.7% and 9.7%; the conclusion is unchanged.
- 284 respondents chose *only* "use as-is"; 981 chose it alongside another check.

| Employer practice             |     n | Compare w/ codebase | Inspect tests/security | Use as-is |
| ----------------------------- | ----: | ------------------: | ---------------------: | --------: |
| Optional, left to individuals | 3,232 |               61.9% |                  50.2% |      7.9% |
| Some teams encourage; varies  | 1,830 |               66.3% |                  56.6% |      8.1% |
| Approved tools + guidance     | 2,852 |               70.6% |                  57.9% |      8.6% |
| Expected for some work        | 1,399 |               69.5% |                  56.9% |     10.4% |
| Measured in performance       | 1,248 |               68.6% |                  57.4% |     13.6% |

- Guided orgs compare with the codebase more (70.6% vs 61.9%; +8.7 pp, CI 6.4 to 11.1) and inspect tests/security more (57.9% vs 50.2%; +7.6, 5.1 to 10.1).
- Measured orgs have the most "use as-is" (13.6% vs 7.9%; +5.7 pp, CI 3.6 to 7.8; adjusted +5.6, CI 3.0 to 8.2).

---

## 6. How each retained finding was probed

| Probe                                                   | F1                                                     | F2                                            | F3 / F4                   |
| ------------------------------------------------------- | ------------------------------------------------------ | --------------------------------------------- | ------------------------- |
| Alternative denominators (excl. "Not sure"; users-only) | +8.8 pp raw                                            | −0.3 pp raw                                   | 77.6 / 64.8 / 53.7 / 9.7% |
| Stratify by experience, size, role                      | Positive in all strata, CIs exclude 0 in 2/3, 4/7, 3/6 | Same sign by experience (−0.5 to −1.7 pp)     | n/a                       |
| Stratify by usage                                       | **Halves the gap**                                     | **Reverses it (−6 to −20 pp)**                | n/a                       |
| Multivariable adjustment                                | +5.9 pp                                                | −6.9 pp                                       | as-is: +5.6 pp            |
| Alternative outcomes                                    | Robust in sign, borderline on "very favorable"         | Strong on "unfavorable" and 1–5 score (−0.29) | n/a                       |
| Tool-governance control                                 | +4.9 pp                                                | −7.7 pp                                       | n/a                       |
| Independent recount / g-computation                     | Pass                                                   | Pass                                          | Pass                      |

## 7. Review of the reference slide and audit

| Reference claim                                                     | Reproduced?                                                                  | Issue and treatment                                                                         |
| ------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Guided 69.1% (2,001/2,897) vs optional 60.4% (1,984/3,284); +8.7 pp | Yes, exactly                                                                 | Kept; added CIs; **usage confounder missing** → adjusted estimate added                     |
| Measured 59.9% (757/1,264); −9.2 pp vs guided                       | Yes                                                                          | Arithmetic fine; omitted that measured ≈ optional raw and that the gap grows at equal usage |
| Trust 48.0% (6,872/14,304) and 6.6% (949/14,304)                    | Yes                                                                          | Kept; the slide's "trust is earned through verification" **removed**                        |
| Validation 76.5% / 63.9% / 9.6%                                     | Yes                                                                          | Kept; added the third most common check (53.0%) and the as-is-by-trust analysis             |
| Complexity 86.7% (1,979/2,282) vs 22.9% (261/1,141); N = 14,316     | Yes                                                                          | Demoted (§8)                                                                                |
| Experience-stratified gaps (+5.1 / +8.7 / +8.8)                     | Yes, exactly                                                                 | Kept; CI for 1–5 yrs spans 0 (−0.4 to 10.6)                                                 |
| "Positive in all seven size bands and six role groups"              | Signs reproduce (7/7, 6/6 with my role grouping; theirs is not reproducible) | **Overstated**: only 4/7 and 3/6 CIs exclude 0                                              |
| Slide base "N = 11,098" over three bars                             | N is for seven groups; the three bars cover 7,445                            | Fixed: bases shown per group                                                                |
| "What developers say…"                                              | n/a                                                                          | Corrected to AI users at work                                                               |

## 8. Findings discarded or demoted

- **Complexity × sentiment (C6).** 1,979/2,282 = 86.7% favorable among those rating AI "very well" at complex tasks vs 261/1,141 = 22.9% among "very poor" (N = 14,316; 63.8 pp). Verified, but both items are the same respondent's opinion of the same tools, so it is close to tautological and suggests no action for a vendor.
- **Avoidance reasons (C7)** (N = 11,523): 82.2% favorable among those who do not avoid AI vs 25.3% for moral/ethical and 40.7% for skill-loss concerns. Circular and not a lever; it also overlaps heavily with sentiment itself.
- **Tool-switch reasons (C9)** (N = 13,124): reasons are downstream of experience (e.g., "better agent support" 79.6% favorable), so they cannot guide a rollout.
- **Experience and hours gradients (C10, C11):** used as controls only.

---

## 9. Limitations

1. **Observational and cross-sectional.** Every result is an association. Reverse causality (favorable people use more; positive-culture employers buy tools and write guidance) and unmeasured employer quality can explain part of it.
2. **Self-selection and non-response.** The survey is voluntary and only 53.4% answered the AI core; completers skew older and more experienced. Results describe respondents, not all developers.
3. **Population is AI users at work.** Sentiment was not asked of respondents who reported not using AI, so favorability is conditional on adoption.
4. **No weights.** Raw counts, as the published tables are.
5. **Employer practice is self-reported, single-select,** and bundles ideas (approved tools and guidance together). There is no employer identifier, so respondents from the same company are treated as independent and CIs are somewhat optimistic.
6. **Usage as mediator vs confounder.** The truth lies between the raw and usage-adjusted estimates (F1: +4 to +9 pp; F2: 0 to −7 pp).
7. **Small cells:** weekly-user measured n = 124; monthly/infrequent guided n = 122; role and size strata of 100–250 per arm.
8. **Residual confounding:** coarse controls; unmeasured tool brand, seniority, team culture.
9. **Multiplicity:** several dozen formal comparisons were run. The retained headline contrasts (guided vs optional raw and adjusted, measured adjusted, as-is by trust and by practice) all have p < 0.001, which would survive a Bonferroni correction at that scale; individual subgroup results are exploratory.
10. **Dichotomizing sentiment** loses information; sensitivity analyses are in §5.

---

## 10. Why the recommendation is justified

*Recommendation:* sell the guided, review-first rollout, not a usage mandate: (1) ship guidance with the tool, (2) make verification effortless, (3) do not pitch quotas or usage dashboards as a morale lever.

1. **Guidance (F1).** Developers whose employers provide approved tools with guidance are the most favorable, by a margin that survives every demographic and organizational control, and roughly half to two-thirds of which survives controlling for usage (+8.6 raw; +4.4 to +5.9 usage-adjusted). Standardizing tools alone shows no advantage, so packaging guidance with the product is the specific, differentiating move. It is cheap, reversible and does not depend on the association being fully causal.
2. **Verification (F3, F4).** Three-quarters run output locally, nearly two-thirds compare against codebase context, and just over half inspect tests/security, so these are the checks developers already do; making them one click matches observed behavior. Trust is limited (6.6% for important decisions), and the high-trust minority checks the least (33.6% use as-is), which is where a vendor faces quality and reputation risk. Guided orgs check more; measured orgs use as-is more.
3. **Not quotas (F2).** The data give no sign that measuring use raises sentiment and some sign that it lowers it at equal usage, with more polarization and more as-is use. The asymmetry of risk favors not leading with mandates.

**What the recommendation does not claim:** that guidance *causes* favorability, that results generalize to non-users or all developers, or that usage metrics are harmful in themselves. What would firm it up: organization-level data, longitudinal or experimental rollouts, survey weights, and separate items for "approved tools" and "guidance".

---

## 11. Files

| File                                                   | Purpose                                                       |
| ------------------------------------------------------ | ------------------------------------------------------------- |
| `AI_Developer_Survey_Findings.pdf`                     | One-slide PDF (vector, 16:9)                                  |
| `AI_Developer_Survey_Preview.png`                      | 3840 × 2160 preview of the slide                              |
| `AI_Developer_Survey_Analysis_Audit.md`                | This document                                                 |
| `AI_Developer_Survey_Reflection.md`                    | Short reflection                                              |
| `code/analysis.py`                                     | Complete reproducible analysis → `data/results.json` and CSVs |
| `code/build_slide.py`, `code/slide.html`               | Slide generator (numbers read from `results.json`)            |
| `code/verify_slide_numbers.py`                         | Independent recount and g-computation check                   |
| `data/verification_vs_published.csv`                   | 70 published-vs-CSV category comparisons                      |
| `data/favorability_by_policy.csv`, `data/results.json` | Result tables                                                 |

Source: Stack Exchange Inc. (2026), Stack Overflow Developer Survey 2026, AI data. Survey data licensed under ODbL 1.0.