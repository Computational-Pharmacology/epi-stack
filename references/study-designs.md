# Choosing and applying a study design

Start with how participants, cases, or observations entered the study. A registry, EHR, survey, or parent cohort identifies a source. The sampling and observation scheme determines the design and which comparisons it supports. Use the user’s protocol and the relevant entry below for setup, population construction, analysis, figures, and review. Read only the applicable entries.

**Quick Design Index (read only your matching section):**
- **Case descriptions:** `case-report`, `case-series`, `qualitative-case-study`
- **Longitudinal cohorts:** `observational-cohort`, `target-trial`, `rct-secondary`
- **Case-control & cohort subsamples:** `case-control`, `nested-case-control`, `case-cohort`
- **Cross-sectional & surveys:** `cross-sectional`
- **Self-controlled:** `self-controlled-case-series`, `case-crossover`, `sccs-case-crossover`
- **Public health surveillance, policy & spatial:** `descriptive-surveillance`, `quasi-experimental`, `environmental-spatial`
- **Prediction, networks & custom:** `clinical-prediction`, `graph-network`, `custom`

Keep existing profile values. Record variants in the study-specific rules, for example `observational-cohort` with retrospective ascertainment, dynamic entry, and matched comparators. An explicit task such as a one-visit survey within a longitudinal cohort uses the cross-sectional entry for that analysis. Record the parent cohort and the sampled subset separately. If an existing study-specific profile conflicts with the request and the distinction changes the analysis, resolve that difference before building. For a genuinely ambiguous “case study”, establish whether the unit is one clinical patient, several clinical cases, or a bounded setting such as a clinic. Use `custom` for designs outside the catalogue and document the sampling, observation unit, estimand, and identifying assumptions.

## Case descriptions

### Clinical case report (`case-report`)

Document the rationale for reporting this patient, the relative clinical timeline, diagnostic evidence and alternatives, intervention, response, adverse events, and follow-up gaps. Present a narrative or timeline. Attribute interpretations to the observed course and consider alternative explanations. A single course supplies no population denominator or comparative treatment effect. Use CARE for reporting, including the patient's perspective when available and actual publication-consent status. For protected inputs, work from synthetic examples or a blank timeline for private completion under the sensitive-mode rules.

### Clinical case series (`case-series`)

Specify setting, ascertainment period, case definition, and consecutive, complete, or convenience inclusion. Deduplicate patients or define recurrent episodes. Report the number of unique cases and the number with each outcome assessed. Describe patterns among observed cases and account for incomplete follow-up. A case-only sample cannot supply the population at risk. If a complete source population exists, document it separately before estimating population rates. Use the JBI case-series appraisal questions to assess selection and measurement. A referral duplicate and an unassessed outcome are useful test cases.

### Qualitative case study (`qualitative-case-study`)

Define the bounded case (e.g. a clinic, programme, or event), context, unit of analysis, case and informant selection, evidence sources, and analytic approach. Trace each finding to observations, interviews, or documents, compare sources and discrepant accounts, and describe researcher reflexivity and limits to transferability. For multiple cases distinguish within-case from cross-case findings. Report using SRQR. An interview count describes evidence coverage and cannot estimate population prevalence. Use authorised, disclosure-cleared material for quotations and any identifying combinations of details.

## Cohorts and samples from cohorts

### Longitudinal cohort (`observational-cohort`)

Specify recruitment and observation separately. Record prospective, retrospective, or ambidirectional ascertainment, open/dynamic or fixed membership, inception/new-user or prevalent entry, and whether the study is population-based, registry-based, single-group, comparative, or matched. These properties can coexist. State the unit (person, episode, or interval), time scale, eligibility, index, exposure/comparator if applicable, outcomes, censoring, competing events, and follow-up horizon. For exposure changes specify the update time and use only information available then. For landmark analyses define eligibility among people still under observation at the landmark and start follow-up there.

Count each participant's time only after entry and while eligible. Account for delayed entry, repeated episodes, recurrent outcomes, and correlation within persons or matched sets when applicable. Report absolute risk over a specified horizon or events per person-time according to the question. State assumptions for losses and competing events. Audit entrants, people, intervals, events, and time at risk separately. Test a late entrant, an event on an interval boundary, or a switch during follow-up as appropriate. Use the STROBE cohort checklist and applicable routine-data extensions.

### Case-control (`case-control`)

Define the source population, incident or prevalent case definition, recruitment setting (e.g. population or hospital), and eligibility for controls. Specify risk-set, cumulative (end-of-period noncase), or case-base sampling, index dates, and equivalent exposure windows. Document unmatched, individually matched, or frequency-matched selection, matching variables, reuse rules, and the number sampled per case when relevant. Check whether hospital control selection depends on the exposure.

Show cases and controls separately. For individual matching retain set IDs and use a matched analysis such as conditional logistic regression. For frequency matching, account for the matching factors in the analysis without inventing pairs. With incident cases and representative period-end noncase controls the odds ratio estimates a disease odds ratio. With incidence-density sampling it can estimate an incidence rate ratio. For a case-base sample drawn irrespective of future outcome, explain the sampling assumptions behind a risk ratio interpretation. The proportion of cases in the recruited sample is set by sampling and cannot by itself estimate population risk. Test an ineligible control or a mismatched exposure window. Use STROBE case-control.

### Nested case-control (`nested-case-control`)

Document the parent cohort and how its controls were actually drawn. For incidence-density sampling, form each risk set at the case's event time, including only eligible members still at risk then. Measure each member's exposure up to the same index. An eligible control may later become a case or serve in another set under the sampling protocol. Preserve person and set IDs. Report parent cohort size, case events, sampled control appearances, unique controls, and realised set sizes separately. A conditional logistic analysis of appropriately sampled matched risk sets estimates the incidence rate ratio under the model without a rare-outcome assumption. Account for unequal sampling probabilities if applicable. Test a future case as a control and someone whose exit preceded the index. If the nested sample used a different control scheme, apply the case-control entry for that scheme. Use STROBE case-control and describe parent-cohort follow-up.

### Case-cohort (`case-cohort`)

Document the parent cohort, baseline sampling frame, random subcohort, stratum-specific inclusion probabilities when stratified, and ascertainment of incident cases inside and outside the subcohort. Preserve baseline subcohort membership when someone becomes a case. Reconcile the union as subcohort members plus cases outside it. Use a case-cohort estimator and variance appropriate to the sampling design (e.g. a Prentice estimator for simple random subcohort sampling with a design-appropriate robust variance). For absolute risk specify how parent-cohort risk sets or sampling weights identify it. Test one case inside and one outside the subcohort. Describe both sampling phases alongside STROBE cohort reporting.

## Cross-sectional studies (`cross-sectional`)

Define the target population, sampling frame, eligibility, measurement date or interval, outcome definition, and unit (e.g. person or person-wave). Record descriptive or analytical purpose and single or repeated cross-sections. State the denominator for point or period prevalence, how duplicate visits and missing outcomes are handled, and what the sampling frame covers. Show eligible, participating, and measured counts plus numerator/denominator for each estimate. For a probability survey account for sampling weights, strata, clusters, and nonresponse as applicable. State when a convenience sample limits inference to respondents.

Report prevalence and uncertainty, or specify a prevalence difference, prevalence ratio, or prevalence odds ratio for comparisons. Name the measure that the estimator produces. A cross-sectional exposure–outcome association generally leaves temporal order unresolved. For repeated surveys calculate wave-specific denominators, allow for overlapping respondents in uncertainty estimates, and examine changing composition. Within-person changes require linked repeat observations. Test one duplicate visit, one unknown outcome, or one respondent in two waves. Use STROBE cross-sectional.

## Self-controlled studies

- **Self-controlled case series (`self-controlled-case-series`).** Specify observation start/end, event times, exposure episodes, risk windows and reference person-time per case. Model within-person relative incidence, typically with conditional Poisson regression adjusting for age and calendar time as appropriate. Assess event-dependent exposure or observation ending after events, and whether recurrent events satisfy the chosen model's assumptions. Reconcile events and person-time by interval.
- **Case-crossover (`case-crossover`).** Specify the acute event, transient exposure, hazard and referent windows, referent selection, exposure trend, carryover, and time-varying confounders. Compare exposure within the same person across the matched windows, typically by conditional logistic regression. Check window overlap and count discordant sets.
- **Existing `sccs-case-crossover` profiles.** Recover the specific method from the protocol or prompt. Resolve it explicitly if uncertain, then apply only the appropriate entry above. Preserve the saved value unless the user asks to update the profile.

## Public health surveillance, policy evaluation & spatial designs

### Descriptive surveillance & outbreaks (`descriptive-surveillance`)

Specify the target population under surveillance, case definition (confirmed, probable, suspected), calendar period, geographic boundaries, and denominator source (census/ERP mid-year population, person-years, or tests performed). Verify numerator–denominator alignment across geography, period, and age/sex strata. For age-adjusted comparisons specify **direct standardisation** (reference population such as WHO or national ERP, Fay-Feuer gamma CIs) or **indirect standardisation** (SMR/SIR with exact Poisson/Byar CIs). For infectious-disease outbreaks specify symptom onset vs report date on epidemic curves, attack rates, serial-interval assumptions for $R_t$, reporting-delay / right-truncation windows, case-ascertainment changes, and test-negative design caveats for vaccine effectiveness. Stratify equity/deprivation outcomes where prespecified, reporting both absolute rate differences and relative rate ratios.

### Quasi-experimental policy & programme evaluation (`quasi-experimental`)

Specify the policy/intervention rollout date(s), treated and comparison populations/units, pre- and post-intervention windows, and anticipated lag or announcement effects.
- **Interrupted time series (ITS):** Define aggregate time unit, pre/post level and slope change estimands, seasonality adjustment, autocorrelation (Newey-West / ARIMA / GLS), concurrent external shocks, and a negative-control outcome or control series where available.
- **Difference-in-differences (DiD) & synthetic control:** Verify pre-intervention parallel trends and absence of anticipation; under staggered rollout or heterogeneous effects avoid naive two-way fixed effects (use Callaway–Sant'Anna, Sun–Abraham, or stacked DiD) and use cluster-robust or wild-bootstrap inference at the policy assignment unit.

### Environmental, ecological & small-area spatial studies (`environmental-spatial`)

Specify the geographic unit (e.g. postcode, SA2, LSOA, county/FIPS), population denominator, exposure metric and lag structure (e.g. distributed lag nonlinear models, DLNM), and temporal/seasonal confounding control (temperature, humidity, day of week, long-term trend). Assess spatial autocorrelation (Moran's I; CAR/BYM2 smoothing for unstable small-area SMRs), preserve leading-zero geographic IDs as strings, state the **ecological fallacy** boundary (never infer individual-level causal risk from aggregate area associations), and note modifiable areal unit problem (MAUP) sensitivity.

## Other existing profiles

For `target-trial` and `clinical-prediction`, retain the protocol and validation fields in [output-contracts.md](./output-contracts.md) and record any underlying sampling design. For `graph-network` (contact-tracing and transmission networks, spatial adjacency graphs, patient-facility or referral networks, bipartite and heterogeneous graphs), define node/edge ontology, canonical IDs, directionality, temporal validity, and leakage-free train/test graph splits per [epi-graph](../skills/epi-graph/SKILL.md). For `rct-secondary`, preserve randomisation, specify the ICH E9(R1) ITT vs PP estimand, and avoid post-randomisation conditioning.

## Reporting and methods sources

- Use the design-specific [STROBE checklists](https://www.strobe-statement.org/checklists/) for cohort, case-control, and cross-sectional reports.
- Use the [CARE checklist](https://www.care-statement.org/checklist) for clinical case reports, [JBI case-series appraisal guidance](https://pubmed.ncbi.nlm.nih.gov/33038125/) for case selection and completeness, and [SRQR](https://doi.org/10.1097/ACM.0000000000000388) for qualitative research.
- For sampling and estimation in the two cohort subsampling designs, see [Kim's comparison of nested case-control and case-cohort methods](https://pmc.ncbi.nlm.nih.gov/articles/PMC4374014/).
