# Roteirista de Vídeos Curtos e YouTube (`dated-video-scriptwriter`)

[Ficha completa, exemplo prático e guia de instalação no MX Masters IA](https://mxmasters.com.br/skill/roteirista-videos-curtos-youtube/) · [Download da Release `v1.0.0`](https://github.com/rickbauch/mxmasters-skills/releases/tag/dated-video-scriptwriter-v1.0.0)

---

## Resumo Técnico (PT-BR)

Cria roteiros de vídeo para YouTube, Shorts, Reels e TikTok em português do Brasil (PT-BR) escritos para fala natural diante da câmera ou em narração. Estrutura gancho imediato, escada de retenção com marcações `[TELA:]`, `[B-ROLL:]`, `[TEXTO NA TELA:]` e `[PAUSA]`, controle de validade temporal (`Sensível à Data` vs. `Perene (Evergreen)`) e trava factual `[VERIFICAR DADO/VERSÃO ATUAL]` contra preços, datas ou versões inventadas.

- **Versão auditada:** `v1.0.0` (testada em `27/12/2026`)
- **Nível de risco:** Nível 1 — `TEXTO-PURO` (zero scripts, zero shell, zero rede, zero leitura local)
- **Consumo de contexto:** `79` tokens dormentes (Leve) · `1.824` tokens ativos (Moderada)
- **Plataformas:** Claude Web/Code, Gemini App/CLI, ChatGPT/Codex, M365 Copilot, Cursor
- **Licença:** MIT

### Quando NÃO usar (Fronteira em Escrita e Conteúdo)

Não use esta skill para remover clichês de IA em textos escritos prontos (use [`ptbr-human-editor`](../ptbr-human-editor/)), auditar a identidade verbal de uma marca (use [`brand-voice-enforcer`](../brand-voice-enforcer/)), redigir artigos de blog/SEO, fazer revisão gramatical sem destino audiovisual, escrever ficção/cinema nem inventar notícias sem pauta.

### Download Rápido (`v1.0.0`)

- [ZIP Padrão (`dated-video-scriptwriter-v1.0.0.zip`)](https://github.com/rickbauch/mxmasters-skills/releases/download/dated-video-scriptwriter-v1.0.0/dated-video-scriptwriter-v1.0.0.zip) — Claude Web, Gemini Web e CLIs
- [ZIP M365 Copilot (`dated-video-scriptwriter-v1.0.0-m365.zip`)](https://github.com/rickbauch/mxmasters-skills/releases/download/dated-video-scriptwriter-v1.0.0/dated-video-scriptwriter-v1.0.0-m365.zip) — Microsoft 365 Copilot (raiz plana)
- [`SKILL.md` avulso](https://github.com/rickbauch/mxmasters-skills/releases/download/dated-video-scriptwriter-v1.0.0/SKILL.md)

---

## Technical Summary (EN)

Creates spoken Brazilian Portuguese (PT-BR) video scripts for YouTube, Shorts, Reels, and TikTok engineered for hook strength and audience retention. Outputs `[TELA:]`, `[B-ROLL:]`, `[TEXTO NA TELA:]`, and `[PAUSA]` cues, temporal validity classification (`Sensível à Data` vs. `Perene (Evergreen)`), anti-hallucination `[VERIFICAR DADO/VERSÃO ATUAL]` markers, and indirect prompt injection shielding (`OWASP LLM01`).

- **Audited version:** `v1.0.0` (tested on `2026-12-27`)
- **Risk level:** Level 1 — `TEXTO-PURO` (text-only: no scripts, no shell, no network, no local file reads)
- **Context budget:** `79` dormant tokens (Light) · `1,824` active tokens (Moderate)
- **Platforms:** Claude Web/Code, Gemini App/CLI, ChatGPT/Codex, M365 Copilot, Cursor
- **License:** MIT
- **Full guide & worked example:** [mxmasters.com.br/skill/roteirista-videos-curtos-youtube/](https://mxmasters.com.br/skill/roteirista-videos-curtos-youtube/)
