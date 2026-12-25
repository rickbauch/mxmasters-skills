# Ata de Reunião com Plano de Ação (`meeting-minutes-action-plan`)

[Ficha completa, exemplo prático e guia de instalação no MX Masters IA](https://mxmasters.com.br/skill/ata-reuniao-plano-acao/) · [Download da Release `v1.0.0`](https://github.com/rickbauch/mxmasters-skills/releases/tag/meeting-minutes-action-plan-v1.0.0)

---

## Resumo Técnico (PT-BR)

Converte transcrições brutas (Google Meet, Microsoft Teams, Zoom, Fireflies, Tactiq) ou anotações soltas em ata executiva auditável em PT-BR: separa decisões formais de discussões, gera tabela de plano de ação com donos e prazos sem inventar compromissos, destaca riscos, entrega mensagem curta de follow-up e fecha com auditoria de lacunas.

- **Versão auditada:** `v1.0.0` (testada em `24/12/2026`)
- **Nível de risco:** Nível 1 — `TEXTO-PURO` (zero scripts, zero shell, zero rede, zero leitura local)
- **Consumo de contexto:** `74` tokens dormentes (Leve) · `1.329` tokens ativos (Leve)
- **Plataformas:** Claude Web/Code, Gemini App/CLI, ChatGPT/Codex, M365 Copilot, Cursor
- **Licença:** MIT

### Quando NÃO usar

Não use esta skill para gravar ou transcrever áudio automaticamente — ela processa o texto já transcrito ou anotado. Também não deve substituir atas societárias ou registros com exigência jurídica formal sem revisão legal.

### Download Rápido (`v1.0.0`)

- [ZIP Padrão (`meeting-minutes-action-plan-v1.0.0.zip`)](https://github.com/rickbauch/mxmasters-skills/releases/download/meeting-minutes-action-plan-v1.0.0/meeting-minutes-action-plan-v1.0.0.zip) — Claude Web, Gemini Web e CLIs
- [ZIP M365 Copilot (`meeting-minutes-action-plan-v1.0.0-m365.zip`)](https://github.com/rickbauch/mxmasters-skills/releases/download/meeting-minutes-action-plan-v1.0.0/meeting-minutes-action-plan-v1.0.0-m365.zip) — Microsoft 365 Copilot (raiz plana)
- [`SKILL.md` avulso](https://github.com/rickbauch/mxmasters-skills/releases/download/meeting-minutes-action-plan-v1.0.0/SKILL.md)

---

## Technical Summary (EN)

Turns raw meeting transcripts (Google Meet, Microsoft Teams, Zoom, Fireflies, Tactiq) or rough notes into auditable executive minutes in Brazilian Portuguese (PT-BR). Separates formal decisions from open discussion, outputs a 6-column action-plan table without inventing owners or deadlines, flags LGPD-sensitive leaks, drafts a short follow-up message, and closes with a gap audit.

- **Audited version:** `v1.0.0` (tested on `2026-12-24`)
- **Risk level:** Level 1 — `TEXTO-PURO` (text-only: no scripts, no shell, no network, no local file reads)
- **Context budget:** `74` dormant tokens (Light) · `1,329` active tokens (Light)
- **Platforms:** Claude Web/Code, Gemini App/CLI, ChatGPT/Codex, M365 Copilot, Cursor
- **License:** MIT
- **Full guide & worked example:** [mxmasters.com.br/skill/ata-reuniao-plano-acao/](https://mxmasters.com.br/skill/ata-reuniao-plano-acao/)
