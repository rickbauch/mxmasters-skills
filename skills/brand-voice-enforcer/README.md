# Guia de Tom de Voz e Estilo de Marca (`brand-voice-enforcer`)

[Ficha completa, exemplo prático e guia de instalação no MX Masters IA](https://mxmasters.com.br/skill/guia-tom-voz-estilo-marca/) · [Download da Release `v1.0.0`](https://github.com/rickbauch/mxmasters-skills/releases/tag/brand-voice-enforcer-v1.0.0)

---

## Resumo Técnico (PT-BR)

Aplica guias de tom de voz e estilo de marca em textos de marketing, e-mails, landing pages, redes sociais e suporte em português do Brasil (PT-BR). Avalia aderência com placar de `0` a `10` e tabela de desvios, zera termos proibidos (*blocklist*), preserva 100% dos fatos originais sem inventar preços ou promessas (`[GUIA DE VOZ AUSENTE]` quando faltam referências), modula o tom por canal com humor zero em erros ou crises e extrai mini-guias prontos a partir de `2` a `5` textos reais (`modo-extracao`).

- **Versão auditada:** `v1.0.0` (testada em `26/12/2026`)
- **Nível de risco:** Nível 1 — `TEXTO-PURO` (zero scripts, zero shell, zero rede, zero leitura local)
- **Consumo de contexto:** `77` tokens dormentes (Leve) · `1.565` tokens ativos (Moderada)
- **Plataformas:** Claude Web/Code, Gemini App/CLI, ChatGPT/Codex, M365 Copilot, Cursor
- **Licença:** MIT

### Quando NÃO usar

Não use esta skill para apenas revisar gramática ou clichês genéricos de IA sem identidade de marca (para isso, use a [`ptbr-human-editor`](../ptbr-human-editor/)), fazer tradução literal palavra por palavra nem criar estratégia de branding ou *naming* do zero.

### Download Rápido (`v1.0.0`)

- [ZIP Padrão (`brand-voice-enforcer-v1.0.0.zip`)](https://github.com/rickbauch/mxmasters-skills/releases/download/brand-voice-enforcer-v1.0.0/brand-voice-enforcer-v1.0.0.zip) — Claude Web, Gemini Web e CLIs
- [ZIP M365 Copilot (`brand-voice-enforcer-v1.0.0-m365.zip`)](https://github.com/rickbauch/mxmasters-skills/releases/download/brand-voice-enforcer-v1.0.0/brand-voice-enforcer-v1.0.0-m365.zip) — Microsoft 365 Copilot (raiz plana)
- [`SKILL.md` avulso](https://github.com/rickbauch/mxmasters-skills/releases/download/brand-voice-enforcer-v1.0.0/SKILL.md)

---

## Technical Summary (EN)

Applies brand voice and style guidelines across marketing copy, emails, landing pages, social posts, and support replies in Brazilian Portuguese (PT-BR). Audits drafts with a `0–10` adherence score and deviation table, eliminates blocklisted terms, preserves 100% of original facts (`[GUIA DE VOZ AUSENTE]` when no reference is provided), adapts tone per channel with zero humor in error or crisis notices, and extracts reusable mini voice guides from `2–5` real company samples (`modo-extracao`).

- **Audited version:** `v1.0.0` (tested on `2026-12-26`)
- **Risk level:** Level 1 — `TEXTO-PURO` (text-only: no scripts, no shell, no network, no local file reads)
- **Context budget:** `77` dormant tokens (Light) · `1,565` active tokens (Moderate)
- **Platforms:** Claude Web/Code, Gemini App/CLI, ChatGPT/Codex, M365 Copilot, Cursor
- **License:** MIT
- **Full guide & worked example:** [mxmasters.com.br/skill/guia-tom-voz-estilo-marca/](https://mxmasters.com.br/skill/guia-tom-voz-estilo-marca/)
