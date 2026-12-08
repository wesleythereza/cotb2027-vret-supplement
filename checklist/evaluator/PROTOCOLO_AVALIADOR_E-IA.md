# Protocolo do avaliador automatizado E-IA (v1.1)

**O que é.** O E-IA é um avaliador automatizado por modelo de linguagem. **Modelos:** codificação original, releitura em instâncias novas (subagentes) e adjudicação feitas com Claude Opus 5.5 (Anthropic, `claude-opus-5-5`); leitores de texto integral do Undermind e do WebFetch, cujos modelos não são divulgados pelos fornecedores. Por usar o mesmo modelo da codificação original, o E-IA **não é independente** dela. Ele audita, no texto integral, a codificação do checklist de relato técnico (C01–C14). **Não é um avaliador humano.** A concordância medida entre o E-IA e o modelo que fez a codificação original é concordância entre dois sistemas automatizados, não confiabilidade entre avaliadores humanos.

## Base na literatura

| Ref. | Achado usado no desenho |
|---|---|
| Khan MA et al. *JAMIA* 2025;32(4):638–647. doi:10.1093/jamia/ocae325 | Dois LLMs extraem de forma independente. Respostas concordantes tiveram acurácia de 0,94, contra 0,41–0,50 nas discordantes. A crítica cruzada (cada modelo revê o código do outro) tornou concordantes 51% das discordâncias e elevou a concordância de 87% para 94%. As discordâncias que persistem vão para revisão. |
| Gartlehner G et al. *Res Synth Methods* 2024;15(4):576–589. doi:10.1002/jrsm.1710 | O LLM extraiu corretamente 96,3% dos itens. Os autores recomendam semiautomação com validação humana. |
| Gartlehner G et al. *Ann Intern Med* 2025;178(12):1763–1771. doi:10.7326/ANNALS-25-00739 | Estudo dentro de revisões (SWAR, 63 estudos, 9.341 itens). A extração assistida por IA com conferência humana teve acurácia de 91,0%, contra 89,0% da extração só humana. O erro mais comum foi a omissão de dados, e os dados inventados ficaram em 0,8%. O estudo não testou extração só por IA. |
| Lai H et al. *npj Digit Med* 2025;8:74. doi:10.1038/s41746-025-01457-w | Em 107 ECRs, LLMs extraíram dados com 95–96% de acurácia, e 97,9% quando assistidos. |

## Regras do avaliador

1. **Leitor cego aos códigos.** Cada estudo é lido por uma instância nova, sem acesso à codificação original.
   - Para PDFs indexados, usou-se o leitor de texto integral do Undermind.
   - Para textos locais, um subagente isolado, proibido de abrir os arquivos de codificação.
   - Para versões em acesso aberto, o leitor do WebFetch.
2. **Busca ancorada por termos (M1.1).** frame rate, fps, Hz, refresh, latency, ms, 3DoF, 6DoF, degrees of freedom, tracking, GDPR, LGPD, data protection, privacy, anonymi*, encrypt*, stored, server, GitHub, OSF, available at/from, upon request, code, Unity, repository, app store, Google Play, preregist*, ClinicalTrials.gov.
3. **Citação literal obrigatória.** Cada R ou P exige um trecho literal com a seção de origem. Sem trecho, o código é N.
4. **Regras explícitas.** São as mesmas da aba Regras, com estas precisões:
   - **C08:** valor nominal do fabricante (p. ex., "90 Hz") é P. Hz de sinais fisiológicos não conta.
   - **C03:** um DoF que se refere a uma plataforma de movimento, e não ao rastreamento, é P.
   - **C13:** confidencialidade citada como vantagem da RV não é proteção de dados.
5. **Crítica cruzada (Khan 2025).** Nos itens discordantes, o leitor recebe os dois códigos e relê o texto em busca de evidência para qualquer um deles.
6. **Adjudicação.** As divergências que persistem são decididas pela regra, com base no trecho citado, pelo modelo coordenador. São adjudicação automatizada e formam a lista prioritária para conferência humana (`adjudicacao_*.csv`).
7. **Revisão do enunciado.** Na v1.1, o enunciado de C13 passou de "dados do aplicativo de RV" para "dados do estudo", alinhando-o à regra do checklist. Os estudos já lidos com termos-âncora de C13 foram relidos (Esp25 e Mas19). Em 08/12/2026 (v11), C13 foi relido com o enunciado revisado (Claude Opus 5.5, texto integral) nos 26 textos que não tinham passado por ele nem pela dupla conferência. Nenhum código mudou. Com os 19 da dupla conferência, são 45 de 54 textos relidos com o enunciado revisado; os 9 sem texto acessível (Lin19, Ree21, Min18, Roe23, Guj19, Jia20, Lac23, Mes25, Ant20) mantêm o código original (`releitura_C13_enunciado_v1.1.csv`).

## Escopo executado
- **Amostra de 8 estudos** (Fre18, Mil19, Ben21, Bot16, May22, Kau20, Cal25, Zai21): 14 itens, 112 decisões.
- **Auditoria de C03, C08, C13 e C14** nos 53 textos integrais (212 decisões) e no estudo E60, cujo texto integral foi obtido em acesso aberto nesta rodada.

Os resultados estão em `eia_resultados.csv`, `adjudicacao_amostra8.csv` e `adjudicacao_C03_C08_C13_C14.csv`.
- **Dupla conferência por IA (v9, 08/12/2026)** dos 45 códigos adjudicados de C03/C08/C13/C14 (44 divergências + Mas19 C13). Passagem 1: Claude Opus 5.5, com releitura do texto integral e acesso aos códigos adjudicados. Passagem 2: Claude Sonnet 5.5 (`claude-sonnet-5-5`), outro modelo, cego aos códigos e à passagem 1. Nos 39 códigos com texto nas duas passagens, a concordância foi de 94,9% (κ = 0,90). As 2 discordâncias foram resolvidas pela regra (Claude Opus 5.5), e 6 códigos mudaram. Os 6 códigos sem texto acessível mantêm a adjudicação. Detalhes em `dupla_conferencia_IA.csv`; enunciados em `prompts/`.

## Limite
O E-IA e a dupla conferência por IA reduzem erros de omissão e de aplicação das regras, mas **não substituem** a dupla codificação humana. A validação humana (κ entre avaliadores humanos) continua como trabalho futuro declarado no artigo.
