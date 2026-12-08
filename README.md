# Supplementary material: systematic mapping of VR/AR/XR for phobia treatment (2016–2026)

This repository holds the supplementary material of a paper under double-blind review. Author information has been removed.

## Contents

| Path | Content |
| --- | --- |
| `data/Matriz_Auditoria_VRET_ARET_70Estudos.xlsx` | Dashboard; PRISMA flow per search cycle; screening of the update cycle; PICOC, criteria and search strings; log of the IEEE/ACM illustrative sample; matrix of the 70 primary studies; quality scores (Qi); per-criterion AQ1–AQ9 scores of the update cycle; blank 14-item checklist with coding rules. |
| `data/triagem_ciclo_atualizacao.csv` | The 75 records of the update cycle (74 from the assisted search, 1 from snowballing) with decision and reason. |
| `checklist/Codificacao_Checklist_VRET_ARET.xlsx` | Per-study coding of the 14-item checklist (R/P/N) for the 53 studies with full text, evidence locator, QP2/QP4 variables, coding rules, the second coding pass with adjudication, and the recall check against a 2025 review. |
| `checklist/codificacao_checklist.csv` | Same coding in plain CSV (53 studies). |
| `checklist/segunda_passagem.csv` | Raw codes of the independent second pass (8 studies x 14 items). |

## Search cycles

- **Base cycle (21 Aug 2026):** Europe PMC and Crossref; studies E01–E31.
- **Illustrative sample (7 Dec 2026):** non-systematic search of IEEE/ACM records; studies E32–E34, reported only as an illustration.
- **Update cycle (8 Dec 2026):** randomized trials only, searched with an AI-assisted academic search engine (Undermind; aggregated index including Semantic Scholar and PubMed) plus snowballing from the trial lists of Arnfred et al. 2023 and Cheng et al. 2025; studies E35–E70. On its own, this search retrieved 15 of the 16 eligible trial reports of Cheng et al. 2025; the 16th came from snowballing.

## Coding

- Full text was obtained for 53 of the 70 studies; the other 17 enter the mapping of conditions, technologies and outcomes but not the checklist.
- Checklist items and AQ1–AQ9 were coded by a large language model from the full texts, with an evidence locator per item and the explicit rules in the `Regras` sheet.
- An independent second pass (another model instance with a different prompt, same rules) on 8 studies (112 decisions) agreed on 69.6% of decisions (Cohen's kappa = 0.54); no disagreement was between R and N, and neither pass coded C08 as R. Disagreements were adjudicated against the evidence and the rules.
- Both passes are automated. There was no item-by-item human verification, and the agreement above is not inter-rater agreement between humans.
- In the base cycle, screening, extraction and Qi scoring were done by a single reviewer, and only the Qi total was recorded.
- CSV legend: `C01`–`C14` checklist items; `HMD` device; `conteudo` content type; `DoF` degrees of freedom as stated; `conducao` delivery mode; `SSQ`, `presenca`, `SUS`, `BAT` = instrument used (S/N); `diagnostico` = clinical diagnosis required (S), not required (N) or inclusion by scale screening (rastreio).

## License

Data and documentation: CC BY 4.0.
