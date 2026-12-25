# Gerador de Briefing de SEO e GEO (`seo-geo-article-brief`)

[Ficha completa, exemplo prático e guia de instalação no MX Masters IA](https://mxmasters.com.br/skill/gerador-briefing-seo-geo/) · [Download da Release `v1.0.0`](https://github.com/rickbauch/mxmasters-skills/releases/tag/seo-geo-article-brief-v1.0.0)

---

## Resumo Técnico (PT-BR)

Transforma uma pauta, palavra-chave ou recorte do Google Search Console em um briefing editorial de 8 blocos em PT-BR voltado a SEO técnico e GEO (*Generative Engine Optimization*): diagnóstico de intenção, *Information Gain*, cápsula *Answer-First* para RAG/AI Overviews, mapa de entidades, esqueleto `H1 → H2 → H3`, FAQ, JSON-LD `@graph` e checklist E-E-A-T — sem fabricar volumes de busca nem URLs.

- **Versão auditada:** `v1.0.0` (testada em `24/12/2026`)
- **Nível de risco:** Nível 1 — `TEXTO-PURO` (zero scripts, zero shell, zero rede, zero leitura local)
- **Consumo de contexto:** `72` tokens dormentes (Leve) · `1.599` tokens ativos (Moderada)
- **Plataformas:** Claude Web/Code, Gemini App/CLI, ChatGPT/Codex, M365 Copilot, Cursor
- **Licença:** MIT

### Quando NÃO usar

Não use esta skill para substituir coleta real de volume de busca, dificuldade de palavra-chave (KD) ou auditoria ao vivo da SERP. Onde faltarem dados externos, a skill insere marcadores explícitos para preenchimento com Google Search Console ou ferramenta de SEO.

### Download Rápido (`v1.0.0`)

- [ZIP Padrão (`seo-geo-article-brief-v1.0.0.zip`)](https://github.com/rickbauch/mxmasters-skills/releases/download/seo-geo-article-brief-v1.0.0/seo-geo-article-brief-v1.0.0.zip) — Claude Web, Gemini Web e CLIs
- [ZIP M365 Copilot (`seo-geo-article-brief-v1.0.0-m365.zip`)](https://github.com/rickbauch/mxmasters-skills/releases/download/seo-geo-article-brief-v1.0.0/seo-geo-article-brief-v1.0.0-m365.zip) — Microsoft 365 Copilot (raiz plana)
- [`SKILL.md` avulso](https://github.com/rickbauch/mxmasters-skills/releases/download/seo-geo-article-brief-v1.0.0/SKILL.md)

---

## Technical Summary (EN)

Generates structured 8-block SEO and GEO (Generative Engine Optimization) editorial briefs in Brazilian Portuguese (PT-BR) from a topic, keyword, or Google Search Console export. Covers search intent, Information Gain, Answer-First RAG capsules, entity maps, `H1–H3` outlines, FAQs, JSON-LD `@graph`, and E-E-A-T checks, with strict guardrails against invented search metrics or URLs.

- **Audited version:** `v1.0.0` (tested on `2026-12-24`)
- **Risk level:** Level 1 — `TEXTO-PURO` (text-only: no scripts, no shell, no network, no local file reads)
- **Context budget:** `72` dormant tokens (Light) · `1,599` active tokens (Moderate)
- **Platforms:** Claude Web/Code, Gemini App/CLI, ChatGPT/Codex, M365 Copilot, Cursor
- **License:** MIT
- **Full guide & worked example:** [mxmasters.com.br/skill/gerador-briefing-seo-geo/](https://mxmasters.com.br/skill/gerador-briefing-seo-geo/)
