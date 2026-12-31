# MX Masters IA — Audited Agent Skills (`SKILL.md`)

[Leia em Português do Brasil (README.pt-BR.md)](./README.pt-BR.md) | [Official Catalog (mxmasters.com.br)](https://mxmasters.com.br/skills/) | [Security Policy](./SECURITY.md) | [Contributing](./CONTRIBUTING.md)

Security-audited, open-standard Agent Skills (`SKILL.md`) maintained by **MX Masters IA** for Claude (Web & Code), Gemini (App & CLI), ChatGPT/Codex, Microsoft 365 Copilot, and Cursor.

Every skill in this repository is reviewed line by line before release. Each package ships with an OWASP risk classification, measured token budget (dormant vs. active context cost), SHA-256 checksums, and two pre-built ZIP layouts so non-technical users do not hit packaging errors.

---

## Published Skills

All skills below are authored in native Brazilian Portuguese (PT-BR) with ASCII kebab-case canonical slugs for cross-platform compatibility and future `/en/` parity.

| Skill (`name`) | Category | Risk Level | Context Budget (Dormant / Active) | Version | Full Guide & Release |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [`ptbr-human-editor`](./skills/ptbr-human-editor/) | Writing & Content | Level 1 — `TEXTO-PURO` | 68 / 1,063 tokens (Light) | `v1.0.0` | [Catalog](https://mxmasters.com.br/skill/revisor-humano-pt-br/) · [Release](https://github.com/rickbauch/mxmasters-skills/releases/tag/ptbr-human-editor-v1.0.0) |
| [`seo-geo-article-brief`](./skills/seo-geo-article-brief/) | Marketing & SEO | Level 1 — `TEXTO-PURO` | 72 / 1,599 tokens (Light / Moderate) | `v1.0.0` | [Catalog](https://mxmasters.com.br/skill/gerador-briefing-seo-geo/) · [Release](https://github.com/rickbauch/mxmasters-skills/releases/tag/seo-geo-article-brief-v1.0.0) |
| [`meeting-minutes-action-plan`](./skills/meeting-minutes-action-plan/) | Business & Operations | Level 1 — `TEXTO-PURO` | 74 / 1,329 tokens (Light) | `v1.0.0` | [Catalog](https://mxmasters.com.br/skill/ata-reuniao-plano-acao/) · [Release](https://github.com/rickbauch/mxmasters-skills/releases/tag/meeting-minutes-action-plan-v1.0.0) |
| [`security-code-review-checklist`](./skills/security-code-review-checklist/) | Code & Automation | Level 1 — `TEXTO-PURO` | 81 / 1,956 tokens (Light / Moderate) | `v1.0.0` | [Catalog](https://mxmasters.com.br/skill/checklist-code-review-seguranca/) · [Release](https://github.com/rickbauch/mxmasters-skills/releases/tag/security-code-review-checklist-v1.0.0) |
| [`spreadsheet-cleaner-analyst`](./skills/spreadsheet-cleaner-analyst/) | Data & Documents | Level 1 — `TEXTO-PURO` | 79 / 1,570 tokens (Light / Moderate) | `v1.0.0` | [Catalog](https://mxmasters.com.br/skill/analisador-limpador-planilhas/) · [Release](https://github.com/rickbauch/mxmasters-skills/releases/tag/spreadsheet-cleaner-analyst-v1.0.0) |
| [`scientific-paper-synthesizer`](./skills/scientific-paper-synthesizer/) | Study & Research | Level 1 — `TEXTO-PURO` | 81 / 1,606 tokens (Light / Moderate) | `v1.0.0` | [Catalog](https://mxmasters.com.br/skill/sintetizador-artigos-cientificos/) · [Release](https://github.com/rickbauch/mxmasters-skills/releases/tag/scientific-paper-synthesizer-v1.0.0) |
| [`brand-voice-enforcer`](./skills/brand-voice-enforcer/) | Writing & Content | Level 1 — `TEXTO-PURO` | 77 / 1,565 tokens (Light / Moderate) | `v1.0.0` | [Catalog](https://mxmasters.com.br/skill/guia-tom-voz-estilo-marca/) · [Release](https://github.com/rickbauch/mxmasters-skills/releases/tag/brand-voice-enforcer-v1.0.0) |
| [`landing-page-copy-audit`](./skills/landing-page-copy-audit/) | Marketing & SEO | Level 1 — `TEXTO-PURO` | 75 / 1,532 tokens (Light / Moderate) | `v1.0.0` | [Catalog](https://mxmasters.com.br/skill/auditor-copy-landing-page/) · [Release](https://github.com/rickbauch/mxmasters-skills/releases/tag/landing-page-copy-audit-v1.0.0) |
| [`dated-video-scriptwriter`](./skills/dated-video-scriptwriter/) | Writing & Content | Level 1 — `TEXTO-PURO` | 79 / 1,824 tokens (Light / Moderate) | `v1.0.0` | [Catalog](https://mxmasters.com.br/skill/roteirista-videos-curtos-youtube/) · [Release](https://github.com/rickbauch/mxmasters-skills/releases/tag/dated-video-scriptwriter-v1.0.0) |
| [`spaced-study-flashcards`](./skills/spaced-study-flashcards/) | Study & Research | Level 1 — `TEXTO-PURO` | 81 / 1,878 tokens (Light / Moderate) | `v1.0.0` | [Catalog](https://mxmasters.com.br/skill/gerador-plano-estudos-flashcards/) · [Release](https://github.com/rickbauch/mxmasters-skills/releases/tag/spaced-study-flashcards-v1.0.0) |
| [`weekly-kpi-executive-report`](./skills/weekly-kpi-executive-report/) | Business & Operations | Level 1 — `TEXTO-PURO` | 78 / 1,956 tokens (Light / Moderate) | `v1.0.0` | [Catalog](https://mxmasters.com.br/skill/relatorio-semanal-executivo-kpis/) · [Release](https://github.com/rickbauch/mxmasters-skills/releases/tag/weekly-kpi-executive-report-v1.0.0) |

---

## How to Install

### Without a terminal (Recommended)

Download the pre-packaged ZIP from the skill's [GitHub Release](https://github.com/rickbauch/mxmasters-skills/releases) or directly from its page on [mxmasters.com.br/skills/](https://mxmasters.com.br/skills/):

- **Standard ZIP (`<slug>-vX.Y.Z.zip`):** keeps the parent folder `<slug>/SKILL.md` at the archive root. Use this for Claude Web, Gemini Web, and local CLI extraction.
- **M365 Copilot ZIP (`<slug>-vX.Y.Z-m365.zip`):** places `SKILL.md` directly at the archive root with no parent directory, matching Microsoft 365 Copilot's upload requirement.
- **Raw `SKILL.md`:** copy and paste directly into custom instructions, projects, or chat prompts when ZIP upload is not available on your plan.

### Terminal / CLI (Pinned to Release Tag)

Replace `<slug>` and `<version>` with the exact release tag (for example, `ptbr-human-editor` and `v1.0.0`):

```bash
# Claude Code
mkdir -p ~/.claude/skills/<slug> && \
  curl -fsSL "https://github.com/rickbauch/mxmasters-skills/releases/download/<slug>-<version>/SKILL.md" \
  -o ~/.claude/skills/<slug>/SKILL.md

# Gemini CLI
mkdir -p ~/.gemini/skills/<slug> && \
  curl -fsSL "https://github.com/rickbauch/mxmasters-skills/releases/download/<slug>-<version>/SKILL.md" \
  -o ~/.gemini/skills/<slug>/SKILL.md

# Codex / General Agent Skills path
mkdir -p ~/.codex/skills/<slug> && \
  curl -fsSL "https://github.com/rickbauch/mxmasters-skills/releases/download/<slug>-<version>/SKILL.md" \
  -o ~/.codex/skills/<slug>/SKILL.md
```

Every GitHub Release includes a `SHA256SUMS.txt` file so you can verify artifact integrity before loading any skill into your workspace.

---

## Security & Audit Standard

Unvetted skill registries frequently expose users to indirect prompt injection, hidden Unicode characters, undeclared network calls, and bloated context consumption. Before a skill enters this repository, it goes through our 4-level OWASP-aligned review protocol:

1. **Level 1 — `TEXTO-PURO`:** pure Markdown instructions and static references only. No scripts, no shell execution, no local file writes, no network calls.
2. **Level 2 — `LEITURA-LOCAL`:** local workspace reads or 100% offline deterministic scripts (standard library only), audited line by line.
3. **Level 3 — `EXECUCAO-ATIVA`:** shell commands, project file writes, pinned dependencies, or MCP orchestration with side effects. Requires manual invocation notice and disposable-environment testing.
4. **Level 4 — `ALTO-IMPACTO`:** external network access, cloud/CI/CD, auth, or finance operations. Restricted publication with dual independent review and hash pinning.

Full policy and vulnerability reporting: [SECURITY.md](./SECURITY.md).

---

## Repository Structure

```text
mxmasters-skills/
├── LICENSE
├── README.md
├── README.pt-BR.md
├── SECURITY.md
├── CONTRIBUTING.md
└── skills/
    ├── ptbr-human-editor/
    │   ├── SKILL.md
    │   ├── LICENSE
    │   └── README.md
    ├── seo-geo-article-brief/
    │   ├── SKILL.md
    │   ├── LICENSE
    │   └── README.md
    ├── meeting-minutes-action-plan/
    │   ├── SKILL.md
    │   ├── LICENSE
    │   └── README.md
    ├── security-code-review-checklist/
    │   ├── SKILL.md
    │   ├── LICENSE
    │   └── README.md
    ├── spreadsheet-cleaner-analyst/
    │   ├── SKILL.md
    │   ├── LICENSE
    │   └── README.md
    ├── scientific-paper-synthesizer/
    │   ├── SKILL.md
    │   ├── LICENSE
    │   └── README.md
    ├── brand-voice-enforcer/
    │   ├── SKILL.md
    │   ├── LICENSE
    │   └── README.md
    ├── landing-page-copy-audit/
    │   ├── SKILL.md
    │   ├── LICENSE
    │   └── README.md
    ├── dated-video-scriptwriter/
    │   ├── SKILL.md
    │   ├── LICENSE
    │   └── README.md
    ├── spaced-study-flashcards/
    │   ├── SKILL.md
    │   ├── LICENSE
    │   └── README.md
    └── weekly-kpi-executive-report/
        ├── SKILL.md
        ├── LICENSE
        └── README.md
```

---

## About MX Masters IA

**MX Masters IA** ([mxmasters.com.br](https://mxmasters.com.br)) is an independent Brazilian repository of security-audited `SKILL.md` skills for Claude, Gemini, and ChatGPT/Codex, launched in 2026 with Portuguese guides and transparent token-cost audits. It has no affiliation with the ADAC MX Masters motocross championship or Logitech MX Master mice.

## License

All first-party skills in this repository are released under the [MIT License](./LICENSE).
