# Relatório Semanal Executivo de KPIs (`weekly-kpi-executive-report`)

[Ficha completa, exemplo prático e guia de instalação no MX Masters IA](https://mxmasters.com.br/skill/relatorio-semanal-executivo-kpis/) · [Download da Release `v1.0.0`](https://github.com/rickbauch/mxmasters-skills/releases/tag/weekly-kpi-executive-report-v1.0.0)

---

## Resumo Técnico (PT-BR)

Consolida updates espalhados da semana (Slack, Teams, WhatsApp, resumos de CRM/ERP, e-mails e notas de líderes) em um relatório executivo de KPIs orientado à decisão em PT-BR, legível em até 2 minutos (BLUF — conclusão primeiro). Aplica critério determinístico de semáforo (`VERDE`, `AMARELO`, `VERMELHO` e `CINZA`), trava anti-alucinação numérica e causal (`[META AUSENTE]`, `[SEM BASELINE]`, `[CAUSA A INVESTIGAR]`), aviso de **LGPD / Confidencialidade**, blindagem contra *prompt injection* em textos colados (`OWASP LLM01`) e entrega versão pronta para Slack/Teams/WhatsApp nos modos `modo-diretoria`, `modo-slack` e `modo-cliente`.

- **Versão auditada:** `v1.0.0` (testada em `31/12/2026`)
- **Nível de risco:** Nível 1 — `TEXTO-PURO` (zero scripts, zero shell, zero rede, zero leitura local)
- **Consumo de contexto:** `78` tokens dormentes (Leve) · `1.956` tokens ativos (Moderada)
- **Plataformas:** Claude Web/Code, Gemini App/CLI, ChatGPT/Codex, M365 Copilot, Cursor
- **Licença:** MIT

### Quando NÃO usar (Fronteira em Negócios e Operações)

Não use esta skill para transformar transcrições e anotações de uma reunião isolada em ata e plano de ação (para isso, use [`meeting-minutes-action-plan`](../meeting-minutes-action-plan/)), nem para limpar planilhas CSV/Excel brutas com centenas de linhas (use [`spreadsheet-cleaner-analyst`](../spreadsheet-cleaner-analyst/)), criar dashboards em Power BI/Looker ou elaborar demonstrações contábeis/fiscais oficiais.

### Download Rápido (`v1.0.0`)

- [ZIP Padrão (`weekly-kpi-executive-report-v1.0.0.zip`)](https://github.com/rickbauch/mxmasters-skills/releases/download/weekly-kpi-executive-report-v1.0.0/weekly-kpi-executive-report-v1.0.0.zip) — Claude Web, Gemini Web e CLIs
- [ZIP M365 Copilot (`weekly-kpi-executive-report-v1.0.0-m365.zip`)](https://github.com/rickbauch/mxmasters-skills/releases/download/weekly-kpi-executive-report-v1.0.0/weekly-kpi-executive-report-v1.0.0-m365.zip) — Microsoft 365 Copilot (raiz plana)
- [`SKILL.md` avulso](https://github.com/rickbauch/mxmasters-skills/releases/download/weekly-kpi-executive-report-v1.0.0/SKILL.md)

---

## Technical Summary (EN)

Consolidates scattered weekly updates (Slack, Teams, WhatsApp, CRM/ERP summaries, emails, and leadership notes) into a decision-oriented executive KPI report in Brazilian Portuguese (PT-BR), readable in under 2 minutes (BLUF). Applies deterministic traffic-light thresholds (`VERDE`, `AMARELO`, `VERMELHO`, `CINZA`), strict numeric and causal anti-hallucination guards (`[META AUSENTE]`, `[SEM BASELINE]`, `[CAUSA A INVESTIGAR]`), LGPD/confidentiality warnings, prompt-injection defense (`OWASP LLM01`), and a copy-ready Slack/Teams/WhatsApp summary across `modo-diretoria`, `modo-slack`, and `modo-cliente`.

- **Audited version:** `v1.0.0` (tested on `2026-12-31`)
- **Risk level:** Level 1 — `TEXTO-PURO` (text-only: no scripts, no shell, no network, no local file reads)
- **Context budget:** `78` dormant tokens (Light) · `1,956` active tokens (Moderate)
- **Platforms:** Claude Web/Code, Gemini App/CLI, ChatGPT/Codex, M365 Copilot, Cursor
- **License:** MIT
- **Full guide & worked example:** [mxmasters.com.br/skill/relatorio-semanal-executivo-kpis/](https://mxmasters.com.br/skill/relatorio-semanal-executivo-kpis/)
