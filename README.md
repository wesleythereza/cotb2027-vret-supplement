# Supplementary material: systematic mapping of VR/AR/XR for phobia treatment (2016–2026)

This repository holds the supplementary material of a paper under double-blind review. Author information has been removed.

## Contents

| Path | Content |
| --- | --- |
| `data/Matriz_Auditoria_VRET_ARET_70Estudos.xlsx` | Dashboard; PRISMA flow per search cycle; screening of the update cycle; PICOC, criteria and search strings; coverage check of non-randomized studies; log of the IEEE/ACM illustrative sample; matrix of the 70 primary studies; quality scores (Qi); per-criterion AQ1–AQ9 scores of the update cycle; blank 14-item checklist with coding rules. |
| `data/consulta_undermind_ciclo_atualizacao.md` | Exact text of the update-cycle query submitted to the assisted search engine, run date (8 Dec 2026) and note on non-determinism. |
| `data/triagem_ciclo_atualizacao.csv` | The 75 records of the update cycle (74 from the assisted search, 1 from snowballing) with decision and reason. |
| `data/consulta_cobertura_nao_randomizados.md` | Exact text, date and result of the coverage search for non-randomized studies, with the screening categories. |
| `data/cobertura_nao_randomizados.csv` | The 76 records of the coverage search with DOI, category (A in corpus, B eligible and missing, C uncertain, D ineligible), reason and corpus ID. |
| `checklist/Codificacao_Checklist_VRET_ARET.xlsx` | Per-study coding of the 14-item checklist (R/P/N) for the 54 studies with full text, evidence locator, QP2/QP4 variables, coding rules, the earlier second pass, the E-IA audit output, adjudication and agreement statistics, the recall check against a 2025 review, and Table 3 restricted to the 45 randomized trials with full text (`Tabela3_ECRs`). |
| `checklist/codificacao_checklist.csv` | Same coding in plain CSV (54 studies, final codes after audit). |
| `checklist/segunda_passagem.csv` | Raw codes of the earlier second pass (8 studies x 14 items, v5). |
| `checklist/evaluator/PROTOCOLO_AVALIADOR_E-IA.md` | Protocol of the automated evaluator E-IA and the literature it is based on. |
| `checklist/evaluator/eia_resultados.csv` | Raw E-IA output: code and verbatim quote per item, per reading round. |
| `checklist/evaluator/adjudicacao_*.csv` | Divergences between E-IA and the original coding, final code, method (cross-critique, rule, unresolved) and justification. |

## Search cycles

- **Base cycle (21 Aug 2026):** Europe PMC and Crossref; studies E01–E31.
- **Illustrative sample (7 Dec 2026):** non-systematic search of IEEE/ACM records; studies E32–E34, reported only as an illustration.
- **Update cycle (8 Dec 2026):** randomized trials only, searched with an AI-assisted academic search engine (Undermind; aggregated index including Semantic Scholar and PubMed) plus snowballing from the trial lists of Arnfred et al. 2023 and Cheng et al. 2025; studies E35–E70. On its own, this search retrieved 15 of the 16 eligible trial reports of Cheng et al. 2025; the 16th came from snowballing.
- **Coverage check (8 Dec 2026):** a separate assisted search for non-randomized treatment studies (76 records) found 45 eligible ones, of which only 6 are in the corpus (13.3%); 39 are missing; 19 records are uncertain (allocation or venue not verifiable) and 12 were excluded (9 ineligible, 3 trials already in the corpus). The missing studies were not added or coded, so the share of randomized trials and all other frequencies describe the corpus, not the field. The search itself retrieved only 6 of the 10 non-randomized studies of the corpus, so 13.3% is an upper bound.

## Coding

- **Scope of the technical-reporting analysis:** randomized trials (60 of 70 studies; 45 of the 54 full texts). Non-randomized studies were not searched systematically; the coverage check found 39 eligible ones missing, which were left out of scope. No frequency in the paper applies to non-randomized studies. Restricted to the 45 trials, the counts of R in C03, C05, C08, C13 and C14 do not change (C13: 7 in both).

- Full text was obtained for 54 of the 70 studies (E60 added on 8 Dec 2026 from an open-access version); the other 16 enter the mapping of conditions, technologies and outcomes but not the checklist.
- Checklist items and AQ1–AQ9 were coded by a large language model (Claude Opus 5.5, Anthropic; model id `claude-opus-5-5`) from the full texts, with an evidence locator per item and the explicit rules in the `Regras` sheet. Screening and per-criterion scoring of the update cycle were assisted by the same model.
- The coding was audited by an automated evaluator (E-IA; see `checklist/evaluator/`), designed after studies of LLM-based data extraction (Khan et al. 2025, JAMIA; Gartlehner et al. 2024 and 2025). The E-IA is **not independent** of the original coding: it uses the same model (fresh Claude Opus 5.5 instances, blind to the original codes) plus full-text reading through search and web-access tools (the Undermind engine and the agent environment's web fetcher), whose underlying models are not disclosed by their providers. Each study was re-read from the full text without access to the original codes, with anchor-term search, a mandatory verbatim quote for every R or P, N by default, and cross-critique of disagreements.
  - 8-study sample, 14 items (112 decisions): 70.5% raw agreement (Cohen's kappa = 0.56); 83.9% after cross-critique (kappa = 0.76).
  - C03, C08, C13 and C14 in the 53 full texts (212 decisions): 79.2% raw agreement (kappa = 0.57).
  - Remaining divergences were adjudicated against the rule and the quoted evidence; 33 codes changed (mainly nominal refresh rates in C08: N to P). E60 was coded only by the E-IA.
- **Double AI check of the 45 adjudicated codes (v9, 8 Dec 2026)** — the 44 E-IA divergences plus the Mas19 C13 re-reading (`checklist/evaluator/dupla_conferencia_IA.csv`, sheet `Dupla_conferencia_IA`):
  - Pass 1: Claude Opus 5.5, re-reading the full texts with access to the adjudicated codes.
  - Pass 2: Claude Sonnet 5.5 (`claude-sonnet-5-5`), blind to all codes and to pass 1, with the same rules.
  - In the 39 codes with full text in both passes: 94.9% agreement (kappa = 0.90). Pass 1 vs adjudication: 87.2% (kappa = 0.75); pass 2 vs adjudication: 82.1% (kappa = 0.65).
  - The 2 pass-1/pass-2 disagreements (Mil19 C13, Jur24 C03) were resolved against the rule by Claude Opus 5.5.
  - 6 codes changed: Kah23 C03 N to P; Kah23 C13 N to P; Mil19 C13 N to P; Bei21 C13 P to N; Kim22 C13 N to P; Bun25 C13 P to R. Table 3 is now C03 5/21/28 and C13 7/12/35 (n = 54); for the 45 trials, C03 5/17/23 and C13 7/10/28.
  - 6 codes (Lin19 C03, Guj19 C03, Ree21 C08, Min18 C08, Mes25 C08, Mes25 C13) had no accessible full text in either pass and keep the adjudicated code.
  - The Mil19 C13 quote was found by pass 2 and later re-verified in the full text (p. 14 of the printed version).
- **Prompts:** `checklist/evaluator/prompts/` holds the E-IA reading prompts, the pass-1 queries and the full pass-2 agent prompt. The prompts of the original coding of the 54 texts (before the E-IA protocol) were not preserved verbatim; the rules applied are those of the `Regras` sheet.
- The audit of C03/C08/C13/C14 covered 53 texts (212 decisions, 44 divergences); the 54th text (E60), obtained later, was coded only by the E-IA. The 45th adjudicated code is Mas19 C13, re-read after the C13 wording was revised (protocol v1.1). After that revision, C13 was re-read with the revised wording in 45 of the 54 texts: the 19 C13 rows of the double AI check plus 26 others (`checklist/evaluator/releitura_C13_enunciado_v1.1.csv`), with no code change among the 26. The 9 texts without accessible full text (Lin19, Ree21, Min18, Roe23, Guj19, Jia20, Lac23, Mes25, Ant20) keep their original C13 code.
- All steps (coding, audit, adjudication, double check) are automated. There was no item-by-item human verification; the kappa values are agreement between models, not inter-rater agreement between humans. The double AI check does not replace human double coding.
- The list of records excluded by the lexical pre-screen of the base cycle is not available, so false negatives of that step could not be estimated by sampling.
- In the base cycle, screening, extraction and Qi scoring were done by a single reviewer, and only the Qi total was recorded (including E02, whose full text was not available for the checklist).
- CSV legend: `C01`–`C14` checklist items; `HMD` device; `conteudo` content type; `DoF` degrees of freedom as stated; `conducao` delivery mode; `SSQ`, `presenca`, `SUS`, `BAT` = instrument used (S/N); `diagnostico` = clinical diagnosis required (S), not required (N) or inclusion by scale screening (rastreio).

## License

Data and documentation: CC BY 4.0.
