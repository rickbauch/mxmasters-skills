# Security Policy / Política de Segurança — MX Masters IA

[English](#english) | [Português do Brasil](#português-do-brasil)

---

## English

### 4-Level OWASP Risk Classification

Every skill published by **MX Masters IA** goes through a manual line-by-line review aligned with OWASP Agentic Security guidance (checking against indirect prompt injection, hidden Unicode characters, undeclared network calls, credential harvesting, and the Lethal Trifecta of private data + untrusted input + external exfiltration).

| Risk Level | Badge | Technical Criteria | Publication Policy |
| :--- | :--- | :--- | :--- |
| **Level 1 — Text Only** | `TEXTO-PURO` | `SKILL.md` and static read-only references only. Zero scripts, zero shell commands, zero file writes, zero network calls. | Standard publication after static inspection and functional check. |
| **Level 2 — Local Read / Offline Script** | `LEITURA-LOCAL` | Reads local workspace files or runs 100% offline deterministic scripts (standard library only), with no network or privileged tools. | Allowed after line-by-line script review and offline sandbox validation. |
| **Level 3 — Active Execution or MCP** | `EXECUCAO-ATIVA` | Runs terminal commands, modifies project files, requires pinned external dependencies, or orchestrates MCPs with side effects. No arbitrary network access. | Requires full audit, manual invocation notice (`disable-model-invocation`), prominent safety warning, and disposable-environment testing. |
| **Level 4 — External Network / High Impact** | `ALTO-IMPACTO` | Performs external network requests or touches cloud/infra, CI/CD, authentication, finance, or private data with external output. | Restricted publication: requires dual independent review, mandatory hash/version pinning, top-of-page warning, and explicit domain/scope allowlist. |

### Artifact Integrity

Every versioned release in `rickbauch/mxmasters-skills` publishes a `SHA256SUMS.txt` manifest covering the standard ZIP, the M365 Copilot ZIP, and the raw `SKILL.md`. Verify checksums locally with `shasum -a 256 -c SHA256SUMS.txt` (macOS) or `sha256sum -c SHA256SUMS.txt` (Linux).

### Reporting a Vulnerability, Credit Issue, or Removal Request

If you spot prompt injection, hidden characters, unsafe instructions, a license attribution error, or a privacy concern (LGPD):

- **Dedicated email:** `privacidade@mxmasters.com.br`
- **Do not** open a public GitHub Issue for active security vulnerabilities or sensitive data exposure.
- Include the skill slug, release tag, affected line(s), and reproduction steps.

### Technical Disclaimer

Skills and scripts in this repository are provided "as is" for educational and productivity use after editorial review on the published audit date. Language models can still produce inaccurate outputs. Review commands and permissions before running any instruction against sensitive data or production systems.

---

## Português do Brasil

### Classificação de Risco em 4 Níveis (Alinhada ao OWASP)

Toda skill publicada pelo **MX Masters IA** passa por inspeção humana linha a linha contra *prompt injection* indireto, caracteres Unicode invisíveis, chamadas de rede não declaradas, coleta de credenciais e combinações da Tríade Letal (dados privados + entrada não confiável + saída externa).

| Nível de Risco | Selo | Critérios Técnicos Objetivos | Política de Publicação |
| :--- | :--- | :--- | :--- |
| **Nível 1 — Somente Texto** | `TEXTO-PURO` | Apenas `SKILL.md` e arquivos estáticos de leitura. Zero scripts, zero comandos de terminal, zero escrita e zero rede. | Publicação padrão após inspeção estática e teste funcional. |
| **Nível 2 — Leitura Local / Script Offline** | `LEITURA-LOCAL` | Lê arquivos do workspace ou traz scripts determinísticos 100% offline (biblioteca padrão), sem rede nem ferramentas privilegiadas. | Permitida após revisão linha a linha dos scripts e teste em sandbox sem rede. |
| **Nível 3 — Execução Ativa ou MCP** | `EXECUCAO-ATIVA` | Executa comandos no terminal, altera arquivos do projeto, exige dependências fixadas ou orquestra MCPs com efeito colateral. Sem rede arbitrária. | Exige auditoria completa, recomendação de disparo manual (`disable-model-invocation`), aviso técnico destacado e teste em ambiente descartável. |
| **Nível 4 — Rede Externa / Alto Impacto** | `ALTO-IMPACTO` | Faz requisições de rede externa ou toca infraestrutura/cloud, CI/CD, autenticação, finanças ou dados privados com saída externa. | Publicação restrita: exige revisão dupla independente, pinagem obrigatória de hash/versão, aviso no topo e lista explícita de domínios/escopos. |

### Integridade dos Artefatos

Cada release versionada em `rickbauch/mxmasters-skills` inclui o arquivo `SHA256SUMS.txt` com os hashes do ZIP Padrão, do ZIP M365 Copilot e do `SKILL.md` avulso. Confira localmente com `shasum -a 256 -c SHA256SUMS.txt` (macOS) ou `sha256sum -c SHA256SUMS.txt` (Linux).

### Como Reportar Vulnerabilidades, Créditos ou Remoção (LGPD)

Caso identifique falha de segurança, caractere oculto, instrução insegura, erro de atribuição de licença ou queira exercer qualquer direito previsto no art. 18 da LGPD (Lei nº 13.709/2018):

- **Canal dedicado:** `privacidade@mxmasters.com.br`
- **Não** abra uma Issue pública para vulnerabilidades ativas ou exposição de dados sensíveis.
- Informe o slug da skill, a versão da release, as linhas afetadas e como reproduzir o problema.

### Isenção de Responsabilidade Técnica

As skills e scripts publicados pelo **MX Masters IA** são fornecidos para fins educacionais e de produtividade no estado em que se encontram ("as is"), após revisão editorial na data indicada. Modelos de linguagem podem gerar saídas imprecisas. Revise comandos e permissões antes de executar qualquer instrução em ambientes com dados sensíveis ou sistemas de produção.
