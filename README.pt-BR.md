# MX Masters IA — Skills Auditadas no Padrão `SKILL.md`

[Read in English (README.md)](./README.md) | [Catálogo Oficial (mxmasters.com.br)](https://mxmasters.com.br/skills/) | [Política de Segurança](./SECURITY.md) | [Como Contribuir](./CONTRIBUTING.md)

Repositório oficial de Agent Skills (`SKILL.md`) mantido pelo **MX Masters IA**, com auditoria humana de segurança, medição de consumo de tokens e pacotes `.zip` prontos para Claude (Web e Code), Gemini (App e CLI), ChatGPT/Codex, Microsoft 365 Copilot e Cursor.

Cada skill publicada aqui passa por revisão linha a linha antes da release. Você recebe a classificação de risco alinhada ao OWASP, o custo real de contexto (tokens dormentes e tokens na ativação), hashes SHA-256 verificáveis e dois formatos de `.zip` para evitar falhas de compactação.

---

## Skills Publicadas

Todas as instruções abaixo são escritas em português do Brasil (PT-BR) nativo, mantendo o campo técnico `name` em inglês `kebab-case` ASCII para compatibilidade entre sistemas operacionais e CLIs.

| Skill (`name`) | Categoria | Nível de Risco | Consumo de Contexto (Dormente / Ativo) | Versão | Ficha Completa e Release |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [`ptbr-human-editor`](./skills/ptbr-human-editor/) | Escrita e Conteúdo | Nível 1 — `TEXTO-PURO` | 68 / 1.063 tokens (Leve) | `v1.0.0` | [Ficha](https://mxmasters.com.br/skill/revisor-humano-pt-br/) · [Release](https://github.com/rickbauch/mxmasters-skills/releases/tag/ptbr-human-editor-v1.0.0) |
| [`seo-geo-article-brief`](./skills/seo-geo-article-brief/) | Marketing e SEO | Nível 1 — `TEXTO-PURO` | 72 / 1.599 tokens (Leve / Moderada) | `v1.0.0` | [Ficha](https://mxmasters.com.br/skill/gerador-briefing-seo-geo/) · [Release](https://github.com/rickbauch/mxmasters-skills/releases/tag/seo-geo-article-brief-v1.0.0) |
| [`meeting-minutes-action-plan`](./skills/meeting-minutes-action-plan/) | Negócios e Operações | Nível 1 — `TEXTO-PURO` | 74 / 1.329 tokens (Leve) | `v1.0.0` | [Ficha](https://mxmasters.com.br/skill/ata-reuniao-plano-acao/) · [Release](https://github.com/rickbauch/mxmasters-skills/releases/tag/meeting-minutes-action-plan-v1.0.0) |
| [`security-code-review-checklist`](./skills/security-code-review-checklist/) | Código e Automação | Nível 1 — `TEXTO-PURO` | 81 / 1.956 tokens (Leve / Moderada) | `v1.0.0` | [Ficha](https://mxmasters.com.br/skill/checklist-code-review-seguranca/) · [Release](https://github.com/rickbauch/mxmasters-skills/releases/tag/security-code-review-checklist-v1.0.0) |
| [`spreadsheet-cleaner-analyst`](./skills/spreadsheet-cleaner-analyst/) | Dados e Documentos | Nível 1 — `TEXTO-PURO` | 79 / 1.570 tokens (Leve / Moderada) | `v1.0.0` | [Ficha](https://mxmasters.com.br/skill/analisador-limpador-planilhas/) · [Release](https://github.com/rickbauch/mxmasters-skills/releases/tag/spreadsheet-cleaner-analyst-v1.0.0) |
| [`scientific-paper-synthesizer`](./skills/scientific-paper-synthesizer/) | Estudos e Pesquisa | Nível 1 — `TEXTO-PURO` | 81 / 1.606 tokens (Leve / Moderada) | `v1.0.0` | [Ficha](https://mxmasters.com.br/skill/sintetizador-artigos-cientificos/) · [Release](https://github.com/rickbauch/mxmasters-skills/releases/tag/scientific-paper-synthesizer-v1.0.0) |
| [`brand-voice-enforcer`](./skills/brand-voice-enforcer/) | Escrita e Conteúdo | Nível 1 — `TEXTO-PURO` | 77 / 1.565 tokens (Leve / Moderada) | `v1.0.0` | [Ficha](https://mxmasters.com.br/skill/guia-tom-voz-estilo-marca/) · [Release](https://github.com/rickbauch/mxmasters-skills/releases/tag/brand-voice-enforcer-v1.0.0) |
| [`landing-page-copy-audit`](./skills/landing-page-copy-audit/) | Marketing e SEO | Nível 1 — `TEXTO-PURO` | 75 / 1.532 tokens (Leve / Moderada) | `v1.0.0` | [Ficha](https://mxmasters.com.br/skill/auditor-copy-landing-page/) · [Release](https://github.com/rickbauch/mxmasters-skills/releases/tag/landing-page-copy-audit-v1.0.0) |
| [`dated-video-scriptwriter`](./skills/dated-video-scriptwriter/) | Escrita e Conteúdo | Nível 1 — `TEXTO-PURO` | 79 / 1.824 tokens (Leve / Moderada) | `v1.0.0` | [Ficha](https://mxmasters.com.br/skill/roteirista-videos-curtos-youtube/) · [Release](https://github.com/rickbauch/mxmasters-skills/releases/tag/dated-video-scriptwriter-v1.0.0) |
| [`spaced-study-flashcards`](./skills/spaced-study-flashcards/) | Estudos e Pesquisa | Nível 1 — `TEXTO-PURO` | 81 / 1.878 tokens (Leve / Moderada) | `v1.0.0` | [Ficha](https://mxmasters.com.br/skill/gerador-plano-estudos-flashcards/) · [Release](https://github.com/rickbauch/mxmasters-skills/releases/tag/spaced-study-flashcards-v1.0.0) |
| [`weekly-kpi-executive-report`](./skills/weekly-kpi-executive-report/) | Negócios e Operações | Nível 1 — `TEXTO-PURO` | 78 / 1.956 tokens (Leve / Moderada) | `v1.0.0` | [Ficha](https://mxmasters.com.br/skill/relatorio-semanal-executivo-kpis/) · [Release](https://github.com/rickbauch/mxmasters-skills/releases/tag/weekly-kpi-executive-report-v1.0.0) |

---

## Como Instalar

### Sem abrir o terminal (Recomendado)

Baixe o pacote pronto na aba [Releases deste repositório](https://github.com/rickbauch/mxmasters-skills/releases) ou direto pela ficha da skill em [mxmasters.com.br/skills/](https://mxmasters.com.br/skills/):

- **ZIP Padrão (`<slug>-vX.Y.Z.zip`):** mantém a pasta `<slug>/SKILL.md` na raiz do arquivo. Use no Claude Web, Gemini Web ou para extrair em CLIs.
- **ZIP M365 Copilot (`<slug>-vX.Y.Z-m365.zip`):** coloca o `SKILL.md` direto na raiz, sem pasta pai, no formato exigido pelo Microsoft 365 Copilot.
- **`SKILL.md` avulso:** copie e cole em instruções personalizadas, projetos ou no próprio chat quando o seu plano não aceitar envio de `.zip`.

### Via Terminal / CLI (Versão Fixada)

Substitua `<slug>` e `<versao>` pela tag exata da release (por exemplo, `ptbr-human-editor` e `v1.0.0`):

```bash
# Claude Code
mkdir -p ~/.claude/skills/<slug> && \
  curl -fsSL "https://github.com/rickbauch/mxmasters-skills/releases/download/<slug>-<versao>/SKILL.md" \
  -o ~/.claude/skills/<slug>/SKILL.md

# Gemini CLI
mkdir -p ~/.gemini/skills/<slug> && \
  curl -fsSL "https://github.com/rickbauch/mxmasters-skills/releases/download/<slug>-<versao>/SKILL.md" \
  -o ~/.gemini/skills/<slug>/SKILL.md

# Codex / Padrão Geral
mkdir -p ~/.codex/skills/<slug> && \
  curl -fsSL "https://github.com/rickbauch/mxmasters-skills/releases/download/<slug>-<versao>/SKILL.md" \
  -o ~/.codex/skills/<slug>/SKILL.md
```

Toda GitHub Release acompanha um arquivo `SHA256SUMS.txt` para conferência de integridade antes de carregar a skill no seu ambiente.

---

## Padrão de Auditoria e Segurança

Diretórios automatizados costumam indexar skills sem revisão humana, abrindo margem para *prompt injection* indireto, caracteres Unicode ocultos, chamadas de rede não declaradas e gasto invisível de contexto. Aqui, cada pacote recebe uma classificação objetiva em 4 níveis:

1. **Nível 1 — `TEXTO-PURO`:** apenas `SKILL.md` e arquivos estáticos de leitura. Zero scripts, zero shell, zero escrita local e zero rede.
2. **Nível 2 — `LEITURA-LOCAL`:** leitura de arquivos do workspace ou scripts 100% offline com biblioteca padrão, revisados linha a linha.
3. **Nível 3 — `EXECUCAO-ATIVA`:** comandos de terminal, escrita no projeto, dependências fixadas ou MCP com efeito colateral. Exige aviso técnico e teste em ambiente descartável.
4. **Nível 4 — `ALTO-IMPACTO`:** acesso à rede externa, infraestrutura/cloud, CI/CD, autenticação ou finanças. Publicação restrita com revisão dupla independente e pinagem de hash.

Leia o protocolo completo e o canal de reporte em [SECURITY.md](./SECURITY.md).

---

## Estrutura do Repositório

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

## Sobre o MX Masters IA

O **MX Masters IA** ([mxmasters.com.br](https://mxmasters.com.br)) é um repositório brasileiro independente de skills auditadas no padrão `SKILL.md` para Claude, Gemini e ChatGPT/Codex, lançado em 2026 com curadoria de segurança e guias em português. Não possui vínculo com o campeonato ADAC MX Masters nem com os mouses Logitech MX Master.

## Licença

Todas as skills autorais deste repositório são distribuídas sob a [Licença MIT](./LICENSE).
