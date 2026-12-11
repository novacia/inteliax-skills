---
name: criar-artefato-inteliax
description: Cria ou altera artefatos do Inteliax (dashboards HTML com dados de relatórios, para Home, link público ou TV) pelo MCP Inteliax. Use quando o pedido for montar um cockpit, painel, dashboard ou tela de indicadores no Inteliax, ou ajustar um artefato existente.
---

# Criar artefatos no Inteliax

Um artefato é um único arquivo HTML (CSS e JavaScript inline) que o Inteliax exibe isolado e alimenta com dados de **relatórios** vinculados como **fontes**. O HTML lê os dados pelo SDK `window.inteliax`, injetado pelo Inteliax; ele nunca acessa a rede.

## Pré-requisito

O MCP Inteliax precisa estar conectado nesta sessão (ferramentas `get_artifact_guide`, `save_artifact`, `list_reports` etc.). Se não estiver, peça ao usuário para conectar:

- Claude Code com o plugin `inteliax`: o MCP já vem configurado; rode `/mcp` para entrar com o usuário do Inteliax.
- Claude Code sem o plugin: `claude mcp add --transport http inteliax https://mcp.inteliax.com.br` e depois `/mcp`.
- Codex: `codex mcp add inteliax --url https://mcp.inteliax.com.br` e depois `codex mcp login inteliax`.

Em outro ambiente do Inteliax, use a URL do MCP mostrada em Artefatos > Claude / Codex.

## Fórmula

1. **Leia o guia**: `get_artifact_guide`. Ele é a fonte da verdade do contrato do SDK, das regras de segurança e do checklist de TV. Não invente API fora do guia.
2. **Artefato existente?** `list_artifacts` e `get_artifact`. Altere só o necessário.
3. **Dados**: `list_reports` / `get_report`. Se faltar, monte com `list_report_sources`, `list_report_filters` e `run_report_query` e salve com `create_report`.
   - Agregue no relatório (`totals`), não no JavaScript.
   - Use datas relativas nos filtros (`hoje`, `hoje-7`, `mes-1`); elas são recalculadas a cada execução.
4. **Rascunho e fontes**: `save_artifact` (pode ser com HTML provisório) e `bind_artifact_source` para cada relatório, com alias em camelCase e os campos que o HTML pode filtrar (`allowedFilters`).
5. **Formato real**: `query_artifact_source` para ver colunas e valores exatamente como o HTML recebe.
6. **HTML**: comece por um exemplo (`get_artifact_guide` com `example`: `cockpit-tv`, `tabela-filtro-periodo`, `grafico-serie`) e adapte o `CONFIG` às colunas reais. Use o alias como texto literal em `inteliax.assinar('alias', ...)`.
7. **Validação**: `validate_artifact` com a key. Corrija todos os erros e os avisos relevantes.
8. **Entrega**: `save_artifact` com o HTML final. Informe o link, as fontes e os relatórios criados.

## Testar localmente antes de salvar

Grave o HTML num arquivo local e, para abrir no navegador sem o Inteliax:

1. Declare `window.INTELIAX_MOCK` com dados de cada alias, copiados do retorno de `query_artifact_source`.
2. Logo depois, inclua o SDK de teste num `<script>`: o conteúdo de `get_artifact_guide` com `example = "sdk-local"`.

Dentro do Inteliax o mock e a cópia do SDK são ignorados. Remover os dois antes de salvar é opcional, mas deixa o HTML menor.

## Regras que não podem falhar

- Nada de `fetch`, `XMLHttpRequest`, `WebSocket`, `<form>` com submit, navegação, `localStorage` ou imagens por URL.
- Scripts só de `cdn.jsdelivr.net`, `unpkg.com` ou `cdnjs.cloudflare.com`, com versão fixa.
- Cada bloco trata carregando, vazio, zero, erro e desatualizado; uma fonte com falha não derruba as outras.
- Nunca coloque tokens, senhas ou chaves de API no HTML.
- Máximo de 1 MB.
