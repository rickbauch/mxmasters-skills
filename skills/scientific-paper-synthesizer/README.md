# Sintetizador de Artigos Científicos (`scientific-paper-synthesizer`)

[Ficha completa, exemplo prático e guia de instalação no MX Masters IA](https://mxmasters.com.br/skill/sintetizador-artigos-cientificos/) · [Download da Release `v1.0.0`](https://github.com/rickbauch/mxmasters-skills/releases/tag/scientific-paper-synthesizer-v1.0.0)

---

## Resumo Técnico (PT-BR)

Sintetiza, ficha e audita metodologia, achados, vieses e limitações de artigos científicos, *papers*, *preprints*, dissertações e revisões sistemáticas em português ou inglês, entregando a saída em português do Brasil (PT-BR) claro e verificável. Aplica trava anti-alucinação acadêmica (`[NÃO INFORMADO NO TEXTO]` e declaração obrigatória de escopo parcial), separa correlação de causalidade, diferencia significância estatística de prática e neutraliza tentativas ocultas de *prompt injection* embutidas em PDFs ou resumos.

- **Versão auditada:** `v1.0.0` (testada em `26/12/2026`)
- **Nível de risco:** Nível 1 — `TEXTO-PURO` (zero scripts, zero shell, zero rede, zero leitura local)
- **Consumo de contexto:** `81` tokens dormentes (Leve) · `1.606` tokens ativos (Moderada)
- **Plataformas:** Claude Web/Code, Gemini App/CLI, ChatGPT/Codex, M365 Copilot, Cursor
- **Licença:** MIT

### Quando NÃO usar

Não use esta skill para redigir TCC ou artigo científico do zero, inventar referências bibliográficas sem fornecer o texto-fonte, emitir diagnóstico médico ou conduta clínica nem fazer tradução literal palavra por palavra.

### Download Rápido (`v1.0.0`)

- [ZIP Padrão (`scientific-paper-synthesizer-v1.0.0.zip`)](https://github.com/rickbauch/mxmasters-skills/releases/download/scientific-paper-synthesizer-v1.0.0/scientific-paper-synthesizer-v1.0.0.zip) — Claude Web, Gemini Web e CLIs
- [ZIP M365 Copilot (`scientific-paper-synthesizer-v1.0.0-m365.zip`)](https://github.com/rickbauch/mxmasters-skills/releases/download/scientific-paper-synthesizer-v1.0.0/scientific-paper-synthesizer-v1.0.0-m365.zip) — Microsoft 365 Copilot (raiz plana)
- [`SKILL.md` avulso](https://github.com/rickbauch/mxmasters-skills/releases/download/scientific-paper-synthesizer-v1.0.0/SKILL.md)

---

## Technical Summary (EN)

Synthesizes, summarizes, and audits methodology, findings, biases, and limitations of scientific papers, preprints, theses, and systematic reviews in Portuguese or English, outputting structured Brazilian Portuguese (PT-BR). Enforces strict anti-hallucination rules (`[NÃO INFORMADO NO TEXTO]` and explicit partial-scope notices), separates correlation from causation, distinguishes statistical vs. practical significance, and neutralizes hidden prompt injection embedded in PDFs or abstracts across 6 standardized blocks (`modo-completo`, `modo-triagem`, `modo-fichamento`).

- **Audited version:** `v1.0.0` (tested on `2026-12-26`)
- **Risk level:** Level 1 — `TEXTO-PURO` (text-only: no scripts, no shell, no network, no local file reads)
- **Context budget:** `81` dormant tokens (Light) · `1,606` active tokens (Moderate)
- **Platforms:** Claude Web/Code, Gemini App/CLI, ChatGPT/Codex, M365 Copilot, Cursor
- **License:** MIT
- **Full guide & worked example:** [mxmasters.com.br/skill/sintetizador-artigos-cientificos/](https://mxmasters.com.br/skill/sintetizador-artigos-cientificos/)
