[![arckhe-webmcp-1-formacao — ARCKHÉ AI](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-webmcp-1-formacao/)

# Formação WebMCP — do Zero ao Expert

Repositório central da formação. Apresenta a visão completa das quatro fases, os
pré-requisitos, a progressão pedagógica e os critérios de certificação.

O diagnóstico inicial é realizado pelo **WebMCP Readiness**, aplicativo independente
que analisa um site e responde se ele está preparado para ser descoberto e operado
por agentes.

## As quatro fases

1. **WebMCP Builder** — fundamentos, ambiente e ferramentas declarativas e imperativas.
2. **WebMCP Integrator** — desenho de ferramentas, estado, migração e frameworks.
3. **WebMCP Agent Developer** — descoberta, execução e loop conversacional.
4. **WebMCP Expert** — segurança, backend/MCP, evals, produção e governança.

## Aplicativo WebMCP Readiness

O diagnóstico deve receber uma URL, abrir o site em um navegador controlado e gerar
um relatório com:

- compatibilidade do navegador e disponibilidade de `document.modelContext`;
- contexto seguro, origem e políticas de permissão;
- ferramentas declarativas e imperativas encontradas;
- validade dos nomes, descrições e schemas;
- classificação entre leitura, mutação e ação crítica;
- confirmações humanas e controles contra duplicidade;
- respostas estruturadas, cancelamento e tratamento de erros;
- sincronização entre execução da ferramenta e atualização da interface;
- riscos de segurança e conteúdo não confiável;
- fallback, observabilidade e prontidão para produção.

O resultado terá nota, evidências e recomendações, sem executar automaticamente
ações mutáveis ou irreversíveis.

Use o aplicativo em [webmcp.https://linnoff88-dev.github.io/arckhe-webmcp-1-formacao](https://webmcp.https://linnoff88-dev.github.io/arckhe-webmcp-1-formacao/) ou consulte o
[repositório público](https://github.com/linnoff88-dev/webmcp-readiness). Veja também
[docs/arquitetura-dos-repos.md](docs/arquitetura-dos-repos.md).

## Progressão entre repositórios

A passagem entre fases segue um manifesto comum e preserva o estado da camada de
aprendizagem ARCKHÉ AI. A arquitetura completa está em
[docs/progressao-automatica.md](docs/progressao-automatica.md).

## Executar o Repo 1

O conteúdo é estático. Abra `index.html` ou publique a raiz com qualquer servidor
HTTP. Para validar a estrutura, use `npm run check`.

## Entregas implementadas

- landing responsiva da formação;
- mapa das quatro fases e seis repositórios;
- progresso, jornada e preferências de leitura ARCKHÉ AI v2;
- integração com o WebMCP Readiness independente;
- diagnóstico, relatório e exportação JSON em `webmcp.https://linnoff88-dev.github.io/arckhe-webmcp-1-formacao`;
- testes estruturais com `npm run check`.

<!-- arckhe-backlink:v1 -->
## Mais no ARCKHÉ AI

- [Ficha completa deste curso](https://linnoff88-dev.github.io/arckhe-webmcp-1-formacao/cursos/246-formacao-webmcp-sites-e-agentes-do-zero-ao-expert/)
- [Guia: como aprender inteligência artificial](https://linnoff88-dev.github.io/arckhe-webmcp-1-formacao/aprender-inteligencia-artificial/)
- [Todos os cursos](https://linnoff88-dev.github.io/arckhe-webmcp-1-formacao/cursos/)
<!-- /arckhe-backlink:v1 -->
