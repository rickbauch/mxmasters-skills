# Contributing to MX Masters IA Skills / Como Contribuir

[English](#english) | [Português do Brasil](#português-do-brasil)

---

## English

Contributions that fix bugs, improve clarity, or add security-audited skills in the open **Agent Skills (`SKILL.md`)** format are welcome. Every Pull Request is reviewed manually before merge.

### `SKILL.md` Technical Standard

Before opening a PR, verify that your skill directory under `skills/<canonical-slug>/` meets all rules below:

1. **Directory and `name` field:** lowercase ASCII `kebab-case` (`1–64` characters, letters, digits, single hyphens), identical to the folder name (for example, `skills/ptbr-human-editor/` with `name: ptbr-human-editor`).
2. **File naming:** exact uppercase `SKILL.md` at the root of the skill folder, accompanied by `LICENSE` and a concise bilingual `README.md`.
3. **YAML frontmatter:** valid `name` and `description` written in third person (`≤ 1,024` characters).
4. **Size and token discipline:** keep `SKILL.md` under `500` lines; total uncompressed skill folder must stay within `≤ 5 MB` and `≤ 50` files, with zero symlinks pointing outside the folder.
5. **No OS junk or generated ZIPs in Git:** never commit `.DS_Store`, `Thumbs.db`, `.zip` archives, or `SHA256SUMS.txt` to `main`. Release ZIPs and checksums are generated and attached to versioned GitHub Releases.
6. **Zero fabricated facts or unsafe patterns:** include explicit scope limits, never invent statistics or URLs, and declare any required tool/network permission clearly (see [SECURITY.md](./SECURITY.md)).

### SPDX License Policy

We enforce a strict SPDX license gate to keep skills safe for personal, educational, and commercial use:

- **Approved (Green):** `MIT` (default for all first-party **MX Masters IA** skills), `Apache-2.0` (must preserve `NOTICE` and modification notes), `BSD-2-Clause`, `BSD-3-Clause`, `ISC`, `CC0-1.0`, `Unlicense` (preserving author credit), and `CC-BY-4.0` (text-only skills).
- **Approved with Restriction (Yellow):** `CC-BY-SA-4.0` and `GPL-3.0` (derivatives must keep the exact same license; avoid mixing with incompatible scripts).
- **Blocked (Red):** `CC-BY-NC`, `CC-BY-ND`, `AGPL-3.0` for web execution, and **any repository without an explicit `LICENSE` file** (all rights reserved by default).

### PR Checklist

- [ ] `name` in YAML matches folder name (`kebab-case` ASCII).
- [ ] `SKILL.md` tested in at least two platforms (for example, Claude and Gemini or ChatGPT/Codex).
- [ ] Explicit risk level declared (`TEXTO-PURO`, `LEITURA-LOCAL`, `EXECUCAO-ATIVA`, or `ALTO-IMPACTO`).
- [ ] Valid SPDX `LICENSE` file included in the skill folder.
- [ ] Zero hidden Unicode characters, zero undeclared network calls, zero committed `.zip` files.

---

## Português do Brasil

Contribuições para corrigir falhas, melhorar clareza ou propor novas skills auditadas no padrão aberto **Agent Skills (`SKILL.md`)** são bem-vindas. Todo Pull Request passa por revisão humana antes do merge.

### Padrão Técnico do `SKILL.md`

Antes de abrir um PR, confirme que a pasta da skill em `skills/<canonical-slug>/` cumpre todas as regras abaixo:

1. **Pasta e campo `name`:** sempre em inglês `kebab-case` ASCII minúsculo (`1–64` caracteres, letras, números e hífens simples), idêntico ao nome da pasta (ex.: `skills/ptbr-human-editor/` com `name: ptbr-human-editor`).
2. **Nomenclatura obrigatória:** arquivo `SKILL.md` em maiúsculas na raiz da pasta da skill, acompanhado de `LICENSE` e de um `README.md` técnico resumido (PT-BR + EN).
3. **Frontmatter YAML:** `name` válido e `description` em terceira pessoa com no máximo `1.024` caracteres.
4. **Limites de tamanho e contexto:** mantenha o `SKILL.md` abaixo de `500` linhas; a pasta completa descomprimida deve ter no máximo `5 MB` e `50` arquivos, sem symlinks externos.
5. **Sem lixo de sistema nem `.zip` no Git:** não versione `.DS_Store`, `Thumbs.db`, arquivos `.zip` ou `SHA256SUMS.txt` na branch `main`. Os pacotes `.zip` e hashes são publicados nas GitHub Releases versionadas.
6. **Rigor factual e segurança:** declare escopo e limites claros, nunca invente estatísticas ou URLs e explicite qualquer permissão de leitura, shell ou rede (consulte [SECURITY.md](./SECURITY.md)).

### Política de Licenças SPDX

Aplicamos critério rígido de licenças para garantir uso seguro em projetos pessoais, educacionais e comerciais:

- **Aprovadas (Verde):** `MIT` (padrão adotado em todas as skills autorais do **MX Masters IA**), `Apache-2.0` (preservando `NOTICE` e registro de modificações), `BSD-2-Clause`, `BSD-3-Clause`, `ISC`, `CC0-1.0`, `Unlicense` (mantendo crédito autoral conforme art. 27 da Lei nº 9.610/1998) e `CC-BY-4.0` (apenas texto).
- **Aprovadas com Restrição (Amarelo):** `CC-BY-SA-4.0` e `GPL-3.0` (exigem manter a mesma licença na tradução/adaptação; evitar mistura com scripts incompatíveis).
- **Bloqueadas (Vermelho):** `CC-BY-NC`, `CC-BY-ND`, `AGPL-3.0` em execução web e **qualquer repositório sem arquivo `LICENSE`** (todos os direitos reservados por padrão).

### Checklist do Pull Request

- [ ] Campo `name` do YAML idêntico ao nome da pasta (`kebab-case` ASCII).
- [ ] `SKILL.md` testado na prática em ao menos duas plataformas (ex.: Claude e Gemini ou ChatGPT/Codex).
- [ ] Nível de risco declarado (`TEXTO-PURO`, `LEITURA-LOCAL`, `EXECUCAO-ATIVA` ou `ALTO-IMPACTO`).
- [ ] Arquivo `LICENSE` compatível com a política SPDX incluído na pasta da skill.
- [ ] Zero caracteres Unicode ocultos, zero chamadas de rede não declaradas e zero arquivos `.zip` no commit.
