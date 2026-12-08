# Doctoral Seminar R6S10714 — Research Methods (Dr. Loveleen Gaur)

**Student:** Aly Gallo López · PhD in Deep Tech, FISI-UNMSM

This repository is the cumulative record of my work for Classes 1–7 and 10–14. The doctoral project is **ChroniCare-AI**: a multimodal-temporal Biological State Index (BSI) built from hospital electronic health records, used to test whether biological state constrains *Adaptive Capacity*, defined as recovery after a physiological perturbation (the Biological State Hypothesis). The project follows the Design Science Research paradigm. Each item below links the evidence and states honestly what is complete and what is still pending. Nothing here contains patient data or data under a data-use agreement.

## Latest update (8 December 2026)

- **Protocol v09** ([protocolo_v09_EN.docx](protocolo_v09_EN.docx)) is now the current protocol. It replaces v0.5.1 and is organised in three stages: (1) development and evaluation of the BSI-EHR with MIMIC-IV, (2) external replication of the association with real data from the Hospital Nacional Edgardo Rebagliati Martins, and (3) projection to chronic-disease incidence. Each stage has its own question, hypothesis, method and decision rule. The primary analysis uses the first eligible event per patient; the master seed (20261208) and the 20/80 development/analysis split are fixed in the text.
- **Class 10** (research ethics in AI) is now indexed, submitted late on 8 December 2026: [Session10_Ethics_COMPAS_Fairness_Lab_Aly_Gallo.ipynb](Session10_Ethics_COMPAS_Fairness_Lab_Aly_Gallo.ipynb), the COMPAS fairness lab run top to bottom, with my one-sentence fairness choice and the seven-section ethics protocol dictionary.
- **Class 14** (self-review of my own protocol) is indexed below: [Session14_Protocol_Self_Review_Aly_Gallo.docx](Session14_Protocol_Self_Review_Aly_Gallo.docx), with the decision table of the changes between v08 and v09.
- No patient data and no data under a data-use agreement are in this repository. v09 is a protocol: the registration in OSF, the ethics approvals and the data access it describes are still pending.

## Earlier update (8 December 2026, Classes 11–13)

- **Classes 11 to 13 are now fully indexed** below: the Data Management Plan and legal compliance checklist (Class 11), the algorithmic bias audit (Class 12), and the retracted-article analysis together with my personal AI-use policy (Class 13).
- The deliverables are in English. The Spanish working versions are not part of this repository.

## Earlier update (17 November 2026)

- The five **VitalDB rehearsal notebooks (01 to 05)** were re-run from start to finish in Google Colab on 17 Nov 2026 and are saved with their outputs, the nine CSV tables, SHA-256 fingerprints and all library versions ([README](chronicare-prisma-recovery/vitaldb_rehearsal/README.md)). The numbers are identical to the 27 Oct run.
- **Notebook 6** (simulation of the full PE3 pipeline, with a calibration grid and Monte Carlo error) is in [simulation_full_pipeline](simulation_full_pipeline/README.md). All simulated.
- An **MIT licence** was added.
- Protocol v0.5.1 has **not** been updated with these results yet; that is planned for the next version.

## Earlier update (12 November 2026)

- Protocol **v0.5.1** is now the current protocol (primary test: average association; ceiling contrast: secondary confirmatory). It is waiting for Dr. Gaur's evaluation.
- The **PRISMA diagram v3** is in `chronicare-prisma-recovery/deliverable4_v2/` (v2 kept as a backup).
- The **Biolearn audit notebook** now declares the seed, the datasets used and a data summary.

## Language and use of AI

The protocol and deliverables are in English. Some notebooks (NHANES, MIDUS, VitalDB rehearsal, Notebook 6) and the column names of their CSV tables are in Spanish; each folder README gives an English glossary of the columns. Parts of this repository were prepared with the assistance of Claude (Anthropic): some commits are authored as "Claude", and the first screening pass of the systematic review was AI-assisted with a single human reviewer (see the method note in the PubMed screening sheet). The author is responsible for all content. My personal AI-use policy is in [Session13_Personal_AI_Use_Policy_Aly_Gallo.docx](Session13_Personal_AI_Use_Policy_Aly_Gallo.docx).

## Where to look

| What | Open this |
|---|---|
| Project idea and paradigm | [entregable1_final_EN.docx](entregable1_final_EN.docx) |
| Method choice (fit matrix) | [entregable2_final_EN.docx](entregable2_final_EN.docx) |
| Literature review and PRISMA diagram | [chronicare-prisma-recovery/README.md](chronicare-prisma-recovery/README.md) |
| Baselines, seeds, ablation | [BSI_NHANES_ejercicios_1a6_ModelCard_Datasheet.ipynb](BSI_NHANES_ejercicios_1a6_ModelCard_Datasheet.ipynb) |
| Reproducibility audit | [Git_audit_Biolearn_Aly_FINAL.ipynb](Git_audit_Biolearn_Aly_FINAL.ipynb) |
| Model Card and Datasheet | [MODEL_CARD.md](MODEL_CARD.md), [DATASHEET.md](DATASHEET.md) |
| Current protocol | [protocolo_v09_EN.docx](protocolo_v09_EN.docx) |
| Reference article (open access, CC BY 4.0) | [s41746-022-00712-8.pdf](s41746-022-00712-8.pdf): Kline A. et al. (2022), *Multimodal machine learning in precision health: a scoping review*, npj Digital Medicine, doi:10.1038/s41746-022-00712-8. Redistributed under the CC BY 4.0 licence of the article. |
| Limitations and next steps | section *What is not done* below |

## Index by class

| Class | Topic | Main evidence | Status |
|---|---|---|---|
| 1 | Research idea and paradigm | [entregable1_final_EN.docx](entregable1_final_EN.docx) | Complete |
| 2 | Method-fit matrix | [entregable2_final_EN.docx](entregable2_final_EN.docx) | Complete |
| 3 | Research protocol, null simulation and VitalDB rehearsal | [protocolo_v09_EN.docx](protocolo_v09_EN.docx) | v09 written (8 Dec 2026); earlier versions kept as history |
| 4 | Systematic review (PRISMA 2020), version 2 | [chronicare-prisma-recovery](chronicare-prisma-recovery/README.md) | v2 complete |
| 5 | Reproducible ML pipeline | [Chronicare-ml-pipeline](https://github.com/alygallolopez-ship-it/Chronicare-ml-pipeline) (separate repository) | Complete |
| 6 | Reproducibility audit (Biolearn) | [Git_audit_Biolearn_Aly_FINAL.ipynb](Git_audit_Biolearn_Aly_FINAL.ipynb) | Complete |
| 7 | Baselines, seeds, ablation, Model Card, Datasheet, scorecard | [BSI_NHANES_ejercicios_1a6_ModelCard_Datasheet.ipynb](BSI_NHANES_ejercicios_1a6_ModelCard_Datasheet.ipynb) | Complete for NHANES; exploratory |
| 10 | Research ethics in AI: COMPAS fairness lab, fairness choice and ethics protocol dictionary | [Session10_Ethics_COMPAS_Fairness_Lab_Aly_Gallo.ipynb](Session10_Ethics_COMPAS_Fairness_Lab_Aly_Gallo.ipynb) | Complete; submitted late (8 Dec 2026); course exercise on a public dataset |
| 11 | Data Management Plan and legal compliance checklist | [Session11_DMP_and_Compliance_Checklist_Aly_Gallo.docx](Session11_DMP_and_Compliance_Checklist_Aly_Gallo.docx) | Plan complete; checklist 4 Yes, 2 N/A, 6 pending (they depend on IETSI, the hospital and the ethics committee) |
| 12 | Algorithmic bias audit (COMPAS, sex) | [Session12_Bias_Audit_Report_Aly_Gallo.pdf](Session12_Bias_Audit_Report_Aly_Gallo.pdf), [Session12_Workshop_Bias_Audit_Aly_Gallo.ipynb](Session12_Workshop_Bias_Audit_Aly_Gallo.ipynb) | Complete; course exercise on a public dataset |
| 13 | Retracted-article case analysis and personal AI-use policy | [Session13_Retracted_Article_Analysis_Aly_Gallo.docx](Session13_Retracted_Article_Analysis_Aly_Gallo.docx), [Session13_Personal_AI_Use_Policy_Aly_Gallo.docx](Session13_Personal_AI_Use_Policy_Aly_Gallo.docx) | Complete |
| 14 | Self-review of my own protocol (v08 reviewed, v09 submitted) | [Session14_Protocol_Self_Review_Aly_Gallo.docx](Session14_Protocol_Self_Review_Aly_Gallo.docx), [protocolo_v09_EN.docx](protocolo_v09_EN.docx) | Complete |

## Details by class

### Class 3: protocol and pre-data work
- **Current protocol:** [protocolo_v09_EN.docx](protocolo_v09_EN.docx) (version 09, 8 December 2026). History: [protocolo_v0.5.1.docx](protocolo_v0.5.1.docx), [protocolo_v0.4.docx](protocolo_v0.4.docx), [protocolo_v0.3_EN.docx](protocolo_v0.3_EN.docx), [protocolo_FINAL.docx](protocolo_FINAL.docx), [addendum_v3_EN.docx](addendum_v3_EN.docx), [addendum_FINAL_EN.docx](addendum_FINAL_EN.docx).
- **Null simulation of the ceiling contrast** (supports protocol §6.4.7): [BSI_simulacion_nula_PE3_v2_completa.ipynb](BSI_simulacion_nula_PE3_v2_completa.ipynb). This is the **earlier** null simulation (simple slope on the recovered fraction, 150 repetitions); the more complete one is Notebook 6 below. Provisional until real sampling and noise are known.
- **Simulation of the full PE3 pipeline (Notebook 6)**, written in response to Dr. Gaur's review: [simulation_full_pipeline](simulation_full_pipeline/README.md). Same outcome and same process as the primary test, a calibration grid of coupling × noise, at least 1,000 repetitions with Monte Carlo error, power and sufficiency criteria. All simulated; the assumptions stand until the hospital data dictionary is available.
- **Rehearsal on real public data** (VitalDB, open dataset, CC BY 4.0): notebooks 01 to 05 in [chronicare-prisma-recovery/vitaldb_rehearsal](chronicare-prisma-recovery/vitaldb_rehearsal). It tests feasibility, measurement noise, coupling and statistical power. Main lesson: the primary test needs far more patients with two pre-operative draws than VitalDB offers. Exploratory. Protocol v0.5.1 adopts the average association as the primary test and keeps the ceiling contrast as the secondary confirmatory analysis; this choice is pending Dr. Gaur's evaluation.

### Class 4: systematic review
- **Version 2 (current).** Objective: recovery after a physiological perturbation. Databases: PubMed and Scopus. Flow: 334 records identified, 106 duplicates removed, 228 screened, 15 sought for retrieval, 12 studies included. Everything is in [chronicare-prisma-recovery](chronicare-prisma-recovery/README.md): the report and PRISMA diagram (`deliverable4_v2`; diagram v3, `PRISMA_2020_flow_v3.pdf`, adds the duplicate-removal and screening-method steps, and the v2 figure is kept as a backup), screening sheets, extraction sheet and a draft risk-of-bias table (QUIPS).
- **Version 1 (superseded).** Old objective (adverse-event prediction), Scopus only: [Entregable4_EN.docx](Entregable4_EN.docx), [Cribado_Scopus_174.xlsx](Cribado_Scopus_174.xlsx). Kept as history because the project objective changed; copies are also in [archive_superseded](chronicare-prisma-recovery/archive_superseded/v1).

### Class 10: research ethics in AI
- [Session10_Ethics_COMPAS_Fairness_Lab_Aly_Gallo.ipynb](Session10_Ethics_COMPAS_Fairness_Lab_Aly_Gallo.ipynb): the lab notebook (titled "Session 9" in the course material) as I ran it in Google Colab, with the outputs saved. It uses the public ProPublica COMPAS data and reproduces the two competing views: the false-positive rate is 42.3% for African-American and 22.0% for Caucasian defendants, while the positive predictive value is similar (65.0% and 59.5%); the base rates differ (52.3% and 39.1%), so both gaps cannot be closed at once.
- My one-sentence fairness choice (Part 4) and the `ethics_protocol` dictionary (Part 5, seven sections, 100% complete) connect the lesson to ChroniCare-AI: they come from section 7 of protocol v09 (consent and data basis, subgroups, who bears the error, dual use, monitoring). I reviewed and decided both; the wording was drafted with support from Claude, as declared in my [personal AI-use policy](Session13_Personal_AI_Use_Policy_Aly_Gallo.docx).
- This is a course exercise on a public dataset. No patient data are used, and the ethics approvals described in the dictionary are still pending.

### Class 11: data management and legal compliance
- [Session11_DMP_and_Compliance_Checklist_Aly_Gallo.docx](Session11_DMP_and_Compliance_Checklist_Aly_Gallo.docx): seven-section Data Management Plan and the twelve-point checklist, with the real access status of each data source. No formal data-access request has been filed yet and there is no data-use agreement or ethics approval; the open checklist items are listed with the action that closes each one. No patient data are in this repository.

### Class 12: algorithmic bias audit
- [Session12_Bias_Audit_Report_Aly_Gallo.pdf](Session12_Bias_Audit_Report_Aly_Gallo.pdf): audit report on the COMPAS recidivism data with sex as the protected attribute (disparate impact, statistical parity difference, equal and average odds differences, and a Reweighing mitigation), with my clinical reading of the results.
- [Session12_Workshop_Bias_Audit_Aly_Gallo.ipynb](Session12_Workshop_Bias_Audit_Aly_Gallo.ipynb): the workshop notebook as I ran it in Google Colab, with the section 3 cell completed and the outputs saved. This is a course exercise on a public dataset, not an analysis of the ChroniCare-AI data.

### Class 13: retracted-article case and personal AI-use policy
- [Session13_Retracted_Article_Analysis_Aly_Gallo.docx](Session13_Retracted_Article_Analysis_Aly_Gallo.docx): analysis of Singh et al. (2022), retracted by Hindawi in 2023: metadata, type of violation, detection, system analysis, and a check of Table 1 (the recalculated F1 does not match the table for four models; this is a suspicion, not proof).
- [Session13_Personal_AI_Use_Policy_Aly_Gallo.docx](Session13_Personal_AI_Use_Policy_Aly_Gallo.docx): my personal AI-use policy (green, amber and red zones), the disclosure statement and the prompt log. It declares that part of the amber use had no prior approval from my supervisor and that I will request it from now on.

### Class 7: baselines, seeds, ablation, documentation
- Notebook with exercises 1 to 6: [BSI_NHANES_ejercicios_1a6_ModelCard_Datasheet.ipynb](BSI_NHANES_ejercicios_1a6_ModelCard_Datasheet.ipynb).
- Documentation: [MODEL_CARD.md](MODEL_CARD.md) and [DATASHEET.md](DATASHEET.md).

### Class 14: self-review of my own protocol
- [Session14_Protocol_Self_Review_Aly_Gallo.docx](Session14_Protocol_Self_Review_Aly_Gallo.docx): self-review of protocol v08 (scores, findings labelled fatal and fixable, one real strength), the decision table, the rewritten sections and the answers to the three checks (seeds and partition, non-independent data, power with real sizes). The revised protocol is [protocolo_v09_EN.docx](protocolo_v09_EN.docx). The main open point it records is that the severity scale S may not be computable outside the ICU in MIMIC-IV; v09 fixes a decision rule for it before the count.

## Supporting analyses (evidence behind Class 7 and protocol §4)

- [BSI_NHANES_v4_1_tiempo_hasta_evento.ipynb](BSI_NHANES_v4_1_tiempo_hasta_evento.ipynb): the primary NHANES analysis (public CDC data, downloaded by the notebook). Written in Spanish.
- [BSI_NHANES_valor_anadido_v3.ipynb](BSI_NHANES_valor_anadido_v3.ipynb): earlier version of the NHANES analysis (binary outcome, logistic model, AUC; no time-to-event and no survey weights). Kept as history; v4.1 is the version cited in the protocol and the Model Card. Written in Spanish.
- [BSI_MIDUS3_respuesta_al_reto.ipynb](BSI_MIDUS3_respuesta_al_reto.ipynb): the MIDUS 3 evaluation. **It contains no data**: MIDUS is under an ICPSR data-use agreement and cannot be redistributed. Written in Spanish.

## What is *not* done (stated on purpose)

- **Adaptive Capacity (PE3) has not been tested.** The NHANES and MIDUS analyses are cross-sectional or single-challenge and cannot test it; they are exploratory evidence about the BSI only.
- **The BSI added a small gain in NHANES** (ΔC +0.007, 95% CI 0.003 to 0.011) that did **not** exceed the same markers used as continuous variables, and it added nothing in MIDUS. Reported as findings, not hidden.
- **Exercises 1–3 are exploratory**, run after the primary analysis was fixed and on the same data. The domain ablation is post hoc and does not change the BSI definition.
- **Not assessed:** calibration, net benefit, external validation. Licence of this repository: MIT (see `LICENSE`). DOI: not yet assigned (Zenodo planned).
- **Sample-size numbers for PE3 are provisional**, from a parametric simulation with assumed noise. The calibration over a grid of coupling and noise values has now been run in [Notebook 6](simulation_full_pipeline/README.md) (simulated data, assumed generator); protocol v09 cites simulation 7 for the quantile contrast, and its sample size (about 790 patients in the analysis sample) comes from an analytic calculation that is to be confirmed by simulation with the real source before registration.
- **Pending decisions and registration:** protocol v09 is written and uploaded. It takes the mean-level association as the only confirmatory analysis of stage 1; the ceiling contrast is exploratory (its power in simulation was at most 0.06). Still pending: the blind feasibility count in MIMIC-IV, OSF registration of stage 1 (after an independent biostatistical review), the formal data-access request to the hospital (to be filed before 28 February 2027), and the UNMSM ethics committee (not yet open for filing).
- **Systematic review v2:** one reviewer, one pass; the risk-of-bias table is a draft without a second reviewer. The VitalDB numbers are a rehearsal with assumed noise and an approximate coupling estimate, not results about the hypothesis.

## How to reproduce

- NHANES notebooks: open in Google Colab and choose *Runtime → Run all*. No upload is needed; all data are downloaded from the CDC.
- Notebook 6 (full pipeline): see [its README](simulation_full_pipeline/README.md).
- Earlier simulation notebook: open in Colab; for a quick test set `REPS=30, BOOT=10`; the full run (150 repetitions) takes about 20-25 minutes.
- VitalDB rehearsal notebooks: saved with the outputs of the 17 Nov 2026 run (see their README); to repeat, open in Colab and choose *Runtime → Run all*. The data are the public VitalDB open dataset and are not stored in this repository.
- Biolearn audit: open in Colab and choose *Runtime → Run all* (about 10 to 15 minutes). The seed (`SEED = 42`), the datasets used and a data summary are declared at the top of the notebook.
- Systematic review v2: the screening and extraction tables record every decision; the PRISMA counts in the diagram match the screening sheets.
- MIDUS: requires obtaining the data from ICPSR under its data-use agreement.