# Prompts do pipeline com LLM

| Etapa | Modelo | Arquivo |
|---|---|---|
| Auditoria E-IA, amostra de 8 estudos (14 itens) | Claude Opus 5.5 | `E-IA_leitura_14_itens.txt` |
| Auditoria E-IA, C03/C08/C13/C14 nos 53 textos | Claude Opus 5.5 | `E-IA_leitura_C03_C08_C13_C14.txt` |
| Dupla conferência, passagem 1 | Claude Opus 5.5 | `dupla_conferencia_passagem1_consultas.json` |
| Dupla conferência, passagem 2 (às cegas) | Claude Sonnet 5.5 | `dupla_conferencia_passagem2_agente.md` |

Notas sobre os arquivos:
- **Auditoria E-IA:** são os enunciados enviados ao leitor de texto integral. A crítica cruzada reapresentou os dois códigos ao leitor com o mesmo enunciado (regra 5 do protocolo).
- **Passagem 1:** uma consulta de leitura por estudo, enviada ao leitor de texto integral. A decisão R/P/N foi tomada pelo modelo a partir dos trechos devolvidos, aplicando as regras da aba `Regras`.

**Limite.** Os enunciados da codificação original dos 54 textos, feita antes do protocolo E-IA, não foram preservados palavra por palavra. O que se aplicou nessa codificação são as regras da aba `Regras` de `Codificacao_Checklist_VRET_ARET.xlsx`.

**Leitores de texto integral:** mecanismo Undermind e ferramenta de acesso web do ambiente do agente. Os modelos internos desses leitores não são divulgados pelos fornecedores.
