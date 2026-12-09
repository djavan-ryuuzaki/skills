# Biblioteca pessoal de skills

Skills em português para agentes de IA que seguem o padrão [Agent Skills](https://agentskills.io/specification). Cada skill é uma pasta com `SKILL.md` e, quando necessário, referências próprias.

## Instalação pela linha de comando

Com Node.js e `npx` disponíveis, use a [CLI `skills`](https://github.com/vercel-labs/skills/blob/main/docs/commands.md). Os comandos de instalação abaixo usam Codex e escopo global. Para instalar só no projeto atual, remova `--global` e execute na raiz do projeto. Para outro agente compatível, mude o valor de `--agent`.

**Ver o catálogo**

```sh
npx --yes skills add djavan-ryuuzaki/skills --list
```

**Instalar toda a biblioteca no Codex**

```sh
npx --yes skills add djavan-ryuuzaki/skills --skill '*' --agent codex --global --yes
```

**Instalar apenas o conjunto de padrões de projeto**

```sh
npx --yes skills add djavan-ryuuzaki/skills --skill padroes-projeto 'padroes-projeto-*' --agent codex --global --yes
```

**Escolher skills específicas**, por exemplo a geral e a de Python, no projeto atual

```sh
npx --yes skills add djavan-ryuuzaki/skills --skill padroes-projeto padroes-projeto-python --agent codex --yes
```

**Instalar o conjunto de PHP** no projeto atual

```sh
npx --yes skills add djavan-ryuuzaki/skills --skill padroes-projeto-php 'padroes-projeto-php-*' --agent codex --yes
```

**Instalar o conjunto de orquestração de agentes** no projeto atual

```sh
npx --yes skills add djavan-ryuuzaki/skills --skill orquestracao-agentes 'orquestracao-agentes-*' --agent codex --yes
```

**Instalar o conjunto de prompts para mídia** no projeto atual

```sh
npx --yes skills add djavan-ryuuzaki/skills --skill 'prompts-midia-*' --agent codex --yes
```

**Instalar o conjunto de engenharia de software** no projeto atual

```sh
npx --yes skills add djavan-ryuuzaki/skills --skill engenharia-software 'engenharia-software-*' --agent codex --yes
```

Para testar a biblioteca a partir de um clone local, substitua `djavan-ryuuzaki/skills` pelo caminho do clone. No Prompt de Comando do Windows (`cmd.exe`), use aspas duplas nos curingas.

## Instalação por um agente de IA

Copie um pedido e ajuste o agente, o escopo e a seleção conforme necessário.

> Instale todas as skills de https://github.com/djavan-ryuuzaki/skills no Codex, no meu perfil de usuário. Use as instruções do README e me diga quais skills foram instaladas.

> Instale o conjunto de padrões de projeto de https://github.com/djavan-ryuuzaki/skills no Codex, apenas neste projeto. Use a CLI indicada no README e confirme os nomes instalados.

> Instale apenas `padroes-projeto-java` de https://github.com/djavan-ryuuzaki/skills no meu agente, apenas neste projeto.

Se o agente tiver um instalador nativo para repositórios GitHub, as pastas abaixo fornecem os caminhos de cada skill. No Codex, o `skill-installer` aceita vários caminhos em uma única chamada.

## Catálogo

| Skill | Uso |
| --- | --- |
| [`padroes-projeto`](skills/software/padroes-de-projeto/padroes-projeto/SKILL.md) | Escolher e justificar padrões, com um catálogo por problema e critérios de validação. Útil quando a linguagem ainda está em aberto. |
| [`padroes-projeto-javascript-typescript`](skills/software/padroes-de-projeto/padroes-projeto-javascript-typescript/SKILL.md) | Tipos estruturais, funções, módulos, estados discriminados e integração com frameworks. |
| [`padroes-projeto-python`](skills/software/padroes-de-projeto/padroes-projeto-python/SKILL.md) | Funções, `Protocol`, dispatch por tipo e gerenciamento de recursos. |
| [`padroes-projeto-php`](skills/software/padroes-de-projeto/padroes-projeto-php/SKILL.md) | Padrões em PHP sem depender de framework, com exemplos executáveis de Strategy e transições de estado. |
| [`padroes-projeto-php-laravel`](skills/software/padroes-de-projeto/padroes-projeto-php-laravel/SKILL.md) | Composição no Laravel, bindings contextuais, ciclos de vida em workers e fronteiras com Eloquent. |
| [`padroes-projeto-php-symfony`](skills/software/padroes-de-projeto/padroes-projeto-php-symfony/SKILL.md) | Composição no Symfony, aliases de autowiring, serviços com tags, decorators e handlers do Messenger. |
| [`padroes-projeto-java`](skills/software/padroes-de-projeto/padroes-projeto-java/SKILL.md) | Interfaces funcionais, estratégias, composição e descoberta de provedores. |
| [`padroes-projeto-csharp`](skills/software/padroes-de-projeto/padroes-projeto-csharp/SKILL.md) | Delegates, políticas, injeção de dependências e ciclos de vida no .NET. |
| [`padroes-projeto-go`](skills/software/padroes-de-projeto/padroes-projeto-go/SKILL.md) | Interfaces pequenas, composição, adaptadores e opções de construção. |
| [`padroes-projeto-rust`](skills/software/padroes-de-projeto/padroes-projeto-rust/SKILL.md) | Enums, traits, despacho estático e dinâmico, ownership e transições de estado. |

Cada skill funciona de forma independente. Em uma análise que envolva mais de uma linguagem, combine a geral com os guias relevantes. Você pode usar este pedido no Codex.

> Use `$padroes-projeto-csharp` para projetar a seleção de transportadoras neste serviço .NET. Compare uma função simples com Strategy e explique onde configurar as implementações e como testar o comportamento.

### Engenharia de software

| Skill | Uso |
| --- | --- |
| [`engenharia-software`](skills/software/engenharia-de-software/engenharia-software/SKILL.md) | Analisar um problema ou uma mudança, escolher os artefatos e manter a rastreabilidade entre eles. |
| [`engenharia-software-requisitos`](skills/software/engenharia-de-software/engenharia-software-requisitos/SKILL.md) | Levantar requisitos, regras, requisitos de qualidade e cenários de aceitação. |
| [`engenharia-software-arquitetura`](skills/software/engenharia-de-software/engenharia-software-arquitetura/SKILL.md) | Projetar ou descrever arquitetura, comparar alternativas e registrar decisões em ADRs. |
| [`engenharia-software-diagramas`](skills/software/engenharia-de-software/engenharia-software-diagramas/SKILL.md) | Escolher a vista e criar diagramas de contexto, contêineres, sequência, dados, estados ou implantação. |
| [`engenharia-software-contratos`](skills/software/engenharia-de-software/engenharia-software-contratos/SKILL.md) | Especificar APIs, eventos e dados com exemplos, compatibilidade e critérios de validação. |
| [`engenharia-software-documentacao`](skills/software/engenharia-de-software/engenharia-software-documentacao/SKILL.md) | Escrever documentação para usuários, desenvolvedores e operadores, incluindo guias e runbooks. |

> Use `$engenharia-software` para analisar a inscrição em turmas com limite de vagas. Entregue os requisitos e critérios de aceite, um diagrama de sequência e as decisões de arquitetura que precisam ser tomadas. Marque quais informações ainda dependem de confirmação.

As skills podem ser instaladas separadamente. O [exemplo integrado](skills/software/engenharia-de-software/engenharia-software/references/exemplo-integrado.md) mostra como relacionar requisitos, decisões, diagramas, contratos, documentação e testes.

### Orquestração de agentes

| Skill | Uso |
| --- | --- |
| [`orquestracao-agentes`](skills/ia/orquestracao-de-agentes/orquestracao-agentes/SKILL.md) | Escolher um fluxo de pesquisa, análise, produção ou operação de acordo com as dependências, o que pode ser verificado e o orçamento. |
| [`orquestracao-agentes-delegacao`](skills/ia/orquestracao-de-agentes/orquestracao-agentes-delegacao/SKILL.md) | Dividir frentes, repassar requisitos literalmente, definir contratos e integrar trabalho paralelo. |
| [`orquestracao-agentes-verificacao`](skills/ia/orquestracao-de-agentes/orquestracao-agentes-verificacao/SKILL.md) | Separar produção e verificação, inspecionar por cenário e confirmar efeitos no destino. |
| [`orquestracao-agentes-amostragem`](skills/ia/orquestracao-de-agentes/orquestracao-agentes-amostragem/SKILL.md) | Gerar alternativas para a mesma tarefa e fazer best-of-N com critérios verificáveis. |
| [`orquestracao-agentes-conselho`](skills/ia/orquestracao-de-agentes/orquestracao-agentes-conselho/SKILL.md) | Organizar propostas independentes, painéis de avaliação, debate limitado e síntese. |
| [`orquestracao-agentes-avaliacao`](skills/ia/orquestracao-de-agentes/orquestracao-agentes-avaliacao/SKILL.md) | Comparar fluxos com uma linha de base e diagnosticar falhas a partir dos registros da execução. |

> Use `$orquestracao-agentes` para organizar uma comparação de políticas de três municípios. Identifique quais pesquisas podem rodar em paralelo e como verificar se os indicadores e as fontes permitem comparar os resultados.

Os [exemplos por domínio](skills/ia/orquestracao-de-agentes/orquestracao-agentes/references/fluxos.md) cobrem pesquisa, planilhas, produção editorial, operações e software. A [síntese da palestra e dos estudos](skills/ia/orquestracao-de-agentes/orquestracao-agentes/references/evidencias.md) relaciona os padrões às evidências e aos limites de aplicação.

Se usar um instalador que recebe caminhos no repositório, a pasta do conjunto fica em `skills/ia/orquestracao-de-agentes`. Para instalação por nome, use os identificadores do catálogo.

### Prompts para mídia

| Skill | Modelos |
| --- | --- |
| [`prompts-midia-imagem`](skills/ia/prompts-para-midia/prompts-midia-imagem/SKILL.md) | Qwen-Image-2.1, Krea 2 e Ming Image. |
| [`prompts-midia-video`](skills/ia/prompts-para-midia/prompts-midia-video/SKILL.md) | LTX, Wan e MiniMax H3. |
| [`prompts-midia-musica`](skills/ia/prompts-para-midia/prompts-midia-musica/SKILL.md) | Stable Audio 3 e YuE2. |

Cada skill transforma um briefing em entradas compatíveis com o modelo. As referências cobrem geração, edição, sintaxe, arquivos e parâmetros por versão ou interface. A direção criativa, a escolha de estilo, o roteiro, a composição visual e a composição musical vêm do briefing ou das skills próprias para esses trabalhos.

> Use `$prompts-midia-video` para adaptar este briefing ao LTX 2.5 e ao MiniMax H3. Preserve as falas e as decisões do roteiro. Separe o texto para colar das referências e dos parâmetros do workflow.

## Organização da biblioteca

O caminho segue `skills/<área>/<categoria>/<nome-da-skill>/SKILL.md`. O nome da pasta final é o nome de instalação e deve ser único no repositório. Skills de um mesmo conjunto podem compartilhar um prefixo, como `padroes-projeto-`, para permitir seleção por curinga.

| Área | Categorias sugeridas |
| --- | --- |
| `software` | `engenharia-de-software`, `padroes-de-projeto`, `qa`, `banco-de-dados`, `revisao-de-codigo`, `git-flow` |
| `design` | `criacao-de-imagens`, `criacao-de-videos`, `design-de-interface` |
| `ia` | `orquestracao-de-agentes`, `prompts-para-midia` |

Crie a pasta de uma categoria quando ela receber a primeira skill. Mantenha em cada pasta tudo que o agente precisa para usar a skill após a instalação. Use `references/` para material que só precisa ser lido em certos cenários e inclua o caminho a partir do `SKILL.md`. Ao adicionar uma skill, atualize o catálogo e confira se `npx --yes skills add . --list` encontra o novo nome.
