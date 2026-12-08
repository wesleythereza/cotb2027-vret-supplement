# Passagem 2 da dupla conferência por IA: enunciado dado ao agente

- Modelo: Claude Sonnet 5.5 (`claude-sonnet-5-5`).
- Execução: agente separado, em 08/12/2026.
- O texto abaixo é o enunciado integral, em inglês, como foi enviado. Fizeram-se só duas trocas, marcadas entre colchetes:
  - os caminhos das pastas de trabalho locais;
  - o identificador do espaço de trabalho no Undermind.
- Ferramentas citadas no enunciado:
  - `read_pdfs` e `lookup_papers_by_metadata`: leitura de texto integral no mecanismo Undermind;
  - `WebFetch` e `WebSearch`: acesso web do ambiente do agente.

---

You are an independent second coder for a systematic mapping of VR/AR exposure therapy studies for phobias. You must code 45 (study, item) pairs by reading the FULL TEXT of each paper. You work BLIND: do NOT open, read, grep or list anything under [pastas de trabalho com os códigos e a passagem 1] or any GitHub repository; those contain other coders' answers. Do not use memory tools. Base every decision only on the paper text you read now.

## Coding rules (codes R / P / N)
- C03 (tracking degrees of freedom): R = the paper declares 3DoF or 6DoF tracking of the head/controllers (explicitly, or by stating positional + rotational tracking); P = tracking is described but without DoF, or a DoF figure refers only to a motion platform; N = nothing about tracking. Naming the HMD model alone, without describing tracking, is N.
- C08 (performance of the system): R = measured frame rate (fps) or latency reported for the VR/AR system in the study; P = only the nominal refresh rate (Hz) of the HMD or camera spec; N = nothing, or only Hz of an eye-tracker/physiological sensor.
- C13 (data protection): R = a concrete procedure for protecting participant data: a data-protection law cited (e.g., GDPR/LGPD/HIPAA) as applied to the data, encryption, storage on local/institutional secure servers with access restricted, pseudonymization with study IDs; P = only a generic mention (data anonymized, data available on request due to privacy, confidentiality assured); N = confidentiality mentioned only as an advantage of VR, or only ethics approval/informed consent, or nothing.
- C14 (open code/assets/app): R = code, VR assets/scenes or the app are publicly available (link, store, repository); P = only trial registration/preregistration, or materials "available on request"; N = nothing.

## Pairs (cite, item, DOI, authors)
(45 linhas: ver `../dupla_conferencia_IA.csv`, colunas `cite` e `item`; DOIs na matriz `data/Matriz_Auditoria_VRET_ARET_70Estudos.xlsx`.)

## How to get full texts
1. Undermind tools. Workspace id: [workspace Undermind]. Find papers by DOI with lookup_papers_by_metadata, then read_pdfs (max 4 papers per call) asking a precise question per item (e.g., "Quote verbatim, with page, every sentence about head/controller tracking, degrees of freedom, positional tracking" for C03; "frame rate, fps, latency, refresh rate, Hz" for C08; "data protection, storage, encryption, GDPR, anonymization, pseudonymization, confidentiality, data availability" for C13; "availability of software, code, app, assets, repository, store, data/material availability, trial registration" for C14).
2. If Undermind has no PDF, use WebFetch on open-access copies (PMC, publisher OA page, institutional repositories; six OA URLs were listed). You may also search the web for an OA copy (WebSearch). Do not download files to disk.
3. If no full text can be obtained, code from the abstract only if the abstract settles it; otherwise output code "SEM_TEXTO". Never guess.

## Output
Return ONLY a CSV block (header included), one row per pair, 45 rows, columns:
cite,item,code,texto_integral(sim/nao),fonte,pagina,trecho
where trecho is the decisive verbatim quote (≤40 words, in double quotes, escape internal quotes), or "nenhuma menção encontrada" for N. After the CSV, list in ≤10 lines any pairs where you were uncertain and why. Be strict with the rules; do not inflate codes.
