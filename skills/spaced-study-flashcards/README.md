# Gerador de Plano de Estudos e Flashcards (`spaced-study-flashcards`)

[Ficha completa, exemplo prático e guia de instalação no MX Masters IA](https://mxmasters.com.br/skill/gerador-plano-estudos-flashcards/) · [Download da Release `v1.0.0`](https://github.com/rickbauch/mxmasters-skills/releases/tag/spaced-study-flashcards-v1.0.0)

---

## Resumo Técnico (PT-BR)

Transforma apostilas, anotações de aula, capítulos ou editais em flashcards atômicos prontos para o Anki (`Q&A`, `Cloze`, `Contraste` e `Cenário`) e um plano semanal realista com revisão espaçada (`D+1`, `D+3`, `D+7`, `D+14`, `D+30`) e intercalação (*interleaving*). Aplica trava anti-alucinação estrita (quando recebe apenas edital, marca `[CONTEÚDO-FONTE AUSENTE — VALIDAR EM MATERIAL OFICIAL]`), sinaliza prazos irreais com priorização 80/20, exporta CSV UTF-8 limpo (`Frente;Verso;Tags`) e neutraliza tentativas de *prompt injection* embutidas no texto colado (`OWASP LLM01`).

- **Versão auditada:** `v1.0.0` (testada em `31/12/2026`)
- **Nível de risco:** Nível 1 — `TEXTO-PURO` (zero scripts, zero shell, zero rede, zero leitura local)
- **Consumo de contexto:** `81` tokens dormentes (Leve) · `1.878` tokens ativos (Moderada)
- **Plataformas:** Claude Web/Code, Gemini App/CLI, ChatGPT/Codex, M365 Copilot, Cursor
- **Licença:** MIT

### Quando NÃO usar (Fronteira em Estudos e Pesquisa)

Não use esta skill para fichar ou auditar rigor metodológico, estatística e limitações de artigos científicos e *preprints* (para isso, use [`scientific-paper-synthesizer`](../scientific-paper-synthesizer/)), nem para escrever TCC/trabalho acadêmico no lugar do estudante ou resolver prova/avaliação em andamento.

### Download Rápido (`v1.0.0`)

- [ZIP Padrão (`spaced-study-flashcards-v1.0.0.zip`)](https://github.com/rickbauch/mxmasters-skills/releases/download/spaced-study-flashcards-v1.0.0/spaced-study-flashcards-v1.0.0.zip) — Claude Web, Gemini Web e CLIs
- [ZIP M365 Copilot (`spaced-study-flashcards-v1.0.0-m365.zip`)](https://github.com/rickbauch/mxmasters-skills/releases/download/spaced-study-flashcards-v1.0.0/spaced-study-flashcards-v1.0.0-m365.zip) — Microsoft 365 Copilot (raiz plana)
- [`SKILL.md` avulso](https://github.com/rickbauch/mxmasters-skills/releases/download/spaced-study-flashcards-v1.0.0/SKILL.md)

---

## Technical Summary (EN)

Turns study notes, lecture transcripts, book chapters, or exam syllabi into atomic Anki-ready flashcards (`Q&A`, `Cloze`, `Contrast`, and `Scenario`) and a realistic spaced-repetition schedule (`D+1`, `D+3`, `D+7`, `D+14`, `D+30`) with interleaving in Brazilian Portuguese (PT-BR). Enforces strict source fidelity (`[CONTEÚDO-FONTE AUSENTE — VALIDAR EM MATERIAL OFICIAL]` when only a syllabus is provided), flags unrealistic exam deadlines with 80/20 prioritization, exports clean UTF-8 CSV (`Frente;Verso;Tags`), and blocks embedded prompt injection (`OWASP LLM01`).

- **Audited version:** `v1.0.0` (tested on `2026-12-31`)
- **Risk level:** Level 1 — `TEXTO-PURO` (text-only: no scripts, no shell, no network, no local file reads)
- **Context budget:** `81` dormant tokens (Light) · `1,878` active tokens (Moderate)
- **Platforms:** Claude Web/Code, Gemini App/CLI, ChatGPT/Codex, M365 Copilot, Cursor
- **License:** MIT
- **Full guide & worked example:** [mxmasters.com.br/skill/gerador-plano-estudos-flashcards/](https://mxmasters.com.br/skill/gerador-plano-estudos-flashcards/)
