# Checklist de Code Review e Segurança Pré-Merge (`security-code-review-checklist`)

[Ficha completa, exemplo prático e guia de instalação no MX Masters IA](https://mxmasters.com.br/skill/checklist-code-review-seguranca/) · [Download da Release `v1.0.0`](https://github.com/rickbauch/mxmasters-skills/releases/tag/security-code-review-checklist-v1.0.0)

---

## Resumo Técnico (PT-BR)

Audita pull requests, `git diff`, commits e arquivos de código antes do merge com foco em risco real de produção: vulnerabilidades OWASP/CWE (injeções, IDOR/BOLA, vazamento de segredos, desserialização), condições de corrida, quebra de contratos, gargalos severos e blindagem explícita contra *prompt injection* embutido em comentários ou strings do código. Entrega saída determinística em 6 blocos com veredito de merge (`P0` a `P3`), patch mínimo e pontos cegos `[VERIFICAR FORA DO DIFF]`.

- **Versão auditada:** `v1.0.0` (testada em `25/12/2026`)
- **Nível de risco:** Nível 1 — `TEXTO-PURO` (zero scripts, zero shell, zero rede, zero leitura local)
- **Consumo de contexto:** `81` tokens dormentes (Leve) · `1.956` tokens ativos (Moderada)
- **Plataformas:** Claude Web/Code, Gemini App/CLI, ChatGPT/Codex, M365 Copilot, Cursor
- **Licença:** MIT

### Quando NÃO usar

Não use esta skill para desenvolver features do zero, explicar sintaxe básica de linguagens, formatar estilo visual de código (papel de linters como ESLint, Pint ou Ruff) nem como substituto único de ferramentas determinísticas de CI/CD (SAST, DAST, varredura de dependências e suíte de testes automatizados).

### Download Rápido (`v1.0.0`)

- [ZIP Padrão (`security-code-review-checklist-v1.0.0.zip`)](https://github.com/rickbauch/mxmasters-skills/releases/download/security-code-review-checklist-v1.0.0/security-code-review-checklist-v1.0.0.zip) — Claude Web, Gemini Web e CLIs
- [ZIP M365 Copilot (`security-code-review-checklist-v1.0.0-m365.zip`)](https://github.com/rickbauch/mxmasters-skills/releases/download/security-code-review-checklist-v1.0.0/security-code-review-checklist-v1.0.0-m365.zip) — Microsoft 365 Copilot (raiz plana)
- [`SKILL.md` avulso](https://github.com/rickbauch/mxmasters-skills/releases/download/security-code-review-checklist-v1.0.0/SKILL.md)

---

## Technical Summary (EN)

Performs pre-merge engineering and AppSec code reviews on pull requests, diffs, commits, and source files in Brazilian Portuguese (PT-BR). Audits 5 operational axes (OWASP/CWE security, data integrity & concurrency, API/DB backward compatibility, reliability/performance, and abuse-path testability) with conditional stack triggers (PHP/WordPress, JS/TS/React/Node, Python, SQL migrations, Docker/CI), strict prompt-injection shielding inside untrusted code comments, and a deterministic 6-block output (`P0`–`P3` merge verdict, minimal patch, and `[VERIFICAR FORA DO DIFF]` blind spots).

- **Audited version:** `v1.0.0` (tested on `2026-12-25`)
- **Risk level:** Level 1 — `TEXTO-PURO` (text-only: no scripts, no shell, no network, no local file reads)
- **Context budget:** `81` dormant tokens (Light) · `1,956` active tokens (Moderate)
- **Platforms:** Claude Web/Code, Gemini App/CLI, ChatGPT/Codex, M365 Copilot, Cursor
- **License:** MIT
- **Full guide & worked example:** [mxmasters.com.br/skill/checklist-code-review-seguranca/](https://mxmasters.com.br/skill/checklist-code-review-seguranca/)
