# Busca de cobertura de estudos não randomizados (Undermind, busca profunda)

- **Ferramenta:** Undermind, deep search (mecanismo de busca acadêmica assistido por IA, índice agregado que inclui Semantic Scholar e PubMed). **Não é determinístico.**
- **Nome da busca:** "Coverage check non-randomized VR AR phobia treatment studies 2016-2026"
- **Data de execução:** 08/12/2026
- **Finalidade:** medir quantos estudos não randomizados elegíveis o corpus (n = 70) deixou de fora. Os estudos encontrados **não** foram incorporados ao corpus nem codificados.
- **Resultado:** 76 registros. Triagem em `cobertura_nao_randomizados.csv` (e na aba `Cobertura_Nao_Randomizados` da matriz).

## Texto exato do objetivo submetido

```
I need every NON-randomized empirical study published in a peer-reviewed journal between January 2016 and December 2026 that evaluated a virtual reality, augmented reality or mixed/extended reality intervention as treatment for a phobia with human participants: specific phobias (spiders, small animals, heights, flying, dogs, dental, blood-injection-injury, needles, claustrophobia, driving, water, etc.), social anxiety disorder or public speaking anxiety, or agoraphobia. Eligible designs are single-arm pre-post studies, non-randomized controlled or quasi-experimental studies, open trials, feasibility/usability studies with treatment outcomes, case series and single-case experimental designs. The technology must be the delivery medium of the exposure-based or CBT-based treatment (head-mounted display, smartphone headset, 360° video, AR overlay, CAVE/projection), not only an assessment tool or distraction during a medical procedure. Participants can be clinical or sub-clinical, adults or children. Randomized controlled trials, reviews, protocols without results, conference abstracts and studies whose primary population is generalized anxiety, PTSD, psychosis or procedural pain are not wanted. This is a coverage check for a systematic mapping, so recall of eligible non-randomized treatment studies is the priority.
```

## Categorias da triagem

| Categoria | Definição | n |
| --- | --- | --- |
| A | Já no corpus: 6 não randomizados (E02, E20, E22, E24, E30, E31) e 3 ECRs (E40, E46, E65) | 9 |
| B | Elegível não randomizado ausente do corpus | 39 |
| C | Incerto: alocação entre grupos não informada, veículo/revisão por pares ou autenticidade não verificáveis, sem resumo, tecnologia ou população fora do escopo provável | 19 |
| D | Inelegível: alocação aleatória declarada, resposta aguda sem desfecho de tratamento, validação de ambiente, análise secundária, texto didático | 9 |

- **Cobertura estimada:** 6 / (6 + 39) = 13,3%. Se os 19 incertos fossem todos elegíveis: 6 / 64 = 9,4%.
- **É um limite superior:** a própria busca recuperou só 6 dos 10 estudos não randomizados do corpus (não recuperou E26, E32, E33, E34), então há elegíveis que nenhuma das buscas encontrou.
- **Como foi triado:** por título, resumo e resumos de leitura da ferramenta, por um revisor com apoio de IA, sem verificação humana independente e sem leitura do texto integral dos 76 registros.
- **Efeito no artigo:** a proporção de ECRs (60/70) e as demais frequências descrevem o corpus, não o campo. Se os 39 estudos B fossem incluídos, os ECRs seriam 60/109 (55%).
