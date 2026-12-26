# Analisador e Limpador de Planilhas (`spreadsheet-cleaner-analyst`)

[Ficha completa, exemplo prático e guia de instalação no MX Masters IA](https://mxmasters.com.br/skill/analisador-limpador-planilhas/) · [Download da Release `v1.0.0`](https://github.com/rickbauch/mxmasters-skills/releases/tag/spreadsheet-cleaner-analyst-v1.0.0)

---

## Resumo Técnico (PT-BR)

Limpa, padroniza, audita e analisa planilhas, arquivos CSV/TSV e tabelas coladas do Excel ou Google Sheets em português do Brasil (PT-BR). Corrige *mojibake*, padroniza moeda (`R$`), preserva zeros à esquerda (CEP, CPF, CNPJ, SKU), separa duplicatas exatas de parciais, aplica trava anti-alucinação numérica (`[AUSENTE]`, `[DATA AMBÍGUA]`) e neutraliza payloads de **CSV / Formula Injection** (`=HYPERLINK`, `=CMD|`, `=WEBSERVICE`) e tentativas de *prompt injection* em células, entregando 6 blocos objetivos e fórmulas pareadas em **Excel/Sheets PT-BR e Inglês**.

- **Versão auditada:** `v1.0.0` (testada em `26/12/2026`)
- **Nível de risco:** Nível 1 — `TEXTO-PURO` (zero scripts, zero shell, zero rede, zero leitura local)
- **Consumo de contexto:** `79` tokens dormentes (Leve) · `1.570` tokens ativos (Moderada)
- **Plataformas:** Claude Web/Code, Gemini App/CLI, ChatGPT/Codex, M365 Copilot, Cursor
- **Licença:** MIT

### Quando NÃO usar

Não use esta skill para construir dashboards em ferramentas de BI (Power BI, Looker Studio) do zero, escrever pipelines ETL distribuídos (Spark, Airflow, dbt) para milhões de linhas nem substituir parecer técnico de contabilidade ou auditoria fiscal oficial.

### Download Rápido (`v1.0.0`)

- [ZIP Padrão (`spreadsheet-cleaner-analyst-v1.0.0.zip`)](https://github.com/rickbauch/mxmasters-skills/releases/download/spreadsheet-cleaner-analyst-v1.0.0/spreadsheet-cleaner-analyst-v1.0.0.zip) — Claude Web, Gemini Web e CLIs
- [ZIP M365 Copilot (`spreadsheet-cleaner-analyst-v1.0.0-m365.zip`)](https://github.com/rickbauch/mxmasters-skills/releases/download/spreadsheet-cleaner-analyst-v1.0.0/spreadsheet-cleaner-analyst-v1.0.0-m365.zip) — Microsoft 365 Copilot (raiz plana)
- [`SKILL.md` avulso](https://github.com/rickbauch/mxmasters-skills/releases/download/spreadsheet-cleaner-analyst-v1.0.0/SKILL.md)

---

## Technical Summary (EN)

Cleans, normalizes, audits, and analyzes spreadsheets, CSV/TSV files, and Excel/Google Sheets tables in native Brazilian Portuguese (PT-BR). Repairs UTF-8/Latin-1 *mojibake*, normalizes BRL currency (`R$`) and mixed decimal separators, preserves leading zeros in Brazilian IDs/SKUs/ZIP codes, separates exact vs. partial duplicates, enforces strict anti-hallucination scope rules (`[AUSENTE]`, `[DATA AMBÍGUA]`), neutralizes **CSV / Formula Injection** (`=HYPERLINK`, `=CMD|`, `=WEBSERVICE`) and cell-level prompt injection, and outputs 6 standardized blocks plus paired **Excel/Sheets PT-BR & EN** formulas.

- **Audited version:** `v1.0.0` (tested on `2026-12-26`)
- **Risk level:** Level 1 — `TEXTO-PURO` (text-only: no scripts, no shell, no network, no local file reads)
- **Context budget:** `79` dormant tokens (Light) · `1,570` active tokens (Moderate)
- **Platforms:** Claude Web/Code, Gemini App/CLI, ChatGPT/Codex, M365 Copilot, Cursor
- **License:** MIT
- **Full guide & worked example:** [mxmasters.com.br/skill/analisador-limpador-planilhas/](https://mxmasters.com.br/skill/analisador-limpador-planilhas/)
