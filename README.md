# Inteliax Skills

Skills para agentes de IA (Claude Code, Codex e outros) trabalharem com o [Inteliax](https://inteliax.com.br) pelo MCP Inteliax.

## Skills

| Skill | O que faz |
|---|---|
| [`criar-artefato-inteliax`](plugins/inteliax/skills/criar-artefato-inteliax/SKILL.md) | Cria ou altera artefatos: dashboards HTML com dados de relatórios, para a Home, link público ou TV. Segue a fórmula do Inteliax: consulta ou cria os relatórios, vincula as fontes, valida o HTML e salva o artefato. |

## Claude Code

O plugin `inteliax` instala as skills e já configura o MCP Inteliax.

```
/plugin marketplace add novacia/inteliax-skills
/plugin install inteliax@inteliax-skills
```

Depois rode `/mcp` e entre com o seu usuário do Inteliax.

Pelo terminal:

```bash
claude plugin marketplace add novacia/inteliax-skills
claude plugin install inteliax@inteliax-skills
```

Se você já conectou o MCP com `claude mcp add`, pode remover essa conexão com `claude mcp remove inteliax` para não ter as ferramentas em dobro.

## Codex

1. Conecte o MCP Inteliax e entre com o seu usuário:

   ```bash
   codex mcp add inteliax --url https://mcp.inteliax.com.br
   codex mcp login inteliax
   ```

2. Instale a skill em `~/.agents/skills`:

   macOS / Linux:

   ```bash
   mkdir -p ~/.agents/skills/criar-artefato-inteliax && curl -fsSL https://raw.githubusercontent.com/novacia/inteliax-skills/main/plugins/inteliax/skills/criar-artefato-inteliax/SKILL.md -o ~/.agents/skills/criar-artefato-inteliax/SKILL.md
   ```

   Windows (PowerShell):

   ```powershell
   New-Item -ItemType Directory -Force "$HOME\.agents\skills\criar-artefato-inteliax" | Out-Null; Invoke-WebRequest -UseBasicParsing "https://raw.githubusercontent.com/novacia/inteliax-skills/main/plugins/inteliax/skills/criar-artefato-inteliax/SKILL.md" -OutFile "$HOME\.agents\skills\criar-artefato-inteliax\SKILL.md"
   ```

Para chamar a skill direto no Codex, use `$criar-artefato-inteliax`.

## Outros agentes

Cada skill é uma pasta com um `SKILL.md`. Copie a pasta para o diretório de skills do seu agente e conecte o MCP Inteliax (`https://mcp.inteliax.com.br`, transporte HTTP, autenticação OAuth com o usuário do Inteliax).

## Exemplo de uso

> Crie um artefato com os atendimentos de hoje por fila para exibir na TV.

O agente lê o guia de artefatos pelo MCP, cria os relatórios que faltarem, vincula as fontes, valida o HTML e devolve o link do artefato salvo no Inteliax.

## Estrutura

```
.claude-plugin/marketplace.json        marketplace do Claude Code
plugins/inteliax/
  .claude-plugin/plugin.json           manifesto do plugin
  .mcp.json                            MCP Inteliax
  assets/icon.png                      ícone do plugin
  skills/<nome>/SKILL.md               uma pasta por skill
```

## Contribuindo

- Uma skill nova fica em `plugins/inteliax/skills/<nome>/SKILL.md`, com `name` e `description` no frontmatter.
- O contrato dos artefatos (SDK, regras de segurança, exemplos) vem do MCP pelo `get_artifact_guide`; a skill só orienta o passo a passo.
- Ao alterar o plugin, atualize `version` em `plugins/inteliax/.claude-plugin/plugin.json`.

## Licença

[MIT](LICENSE)
