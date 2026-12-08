---
name: orquestracao-agentes
description: Escolhe como orquestrar agentes de IA em pesquisa, análise de dados, produção de conteúdo, operações e software. Use para desenhar ou revisar um fluxo e decidir entre agente único, etapas determinísticas, delegação em paralelo, verificação independente, best-of-N ou conselho de modelos.
---

# Escolher uma arquitetura de orquestração

1. Identifique a entrega, o que pode comprová-la e quem tem autoridade para decidir ou agir. Mapeie as dependências, o estado compartilhado e quem pode alterá-lo, inclusive o usuário. Separe trabalho independente de etapas que precisam da mesma conversa, do resultado anterior ou da visão atual do ambiente. Confira ferramentas, autorizações e orçamento antes de distribuir a execução.
2. Escolha o fluxo pela estrutura da tarefa. Use a tabela e os [exemplos por domínio](references/fluxos.md) para projetar a execução. Consulte a [síntese dos estudos](references/evidencias.md) quando precisar justificar a escolha ou entender o alcance dos resultados.

| Estrutura da tarefa | Fluxo a avaliar |
| --- | --- |
| Regra estável e verificável automaticamente, como validar um esquema ou somar valores | Use uma ferramenta determinística para essa etapa. Use um agente onde for necessário interpretar entradas ou decidir o próximo passo. |
| Tarefa delimitada, caminho sequencial ou conversa e estado que mudam a cada ação | Um agente mantém o contexto, verifica o estado nos pontos de decisão e usa ferramentas para confirmar o resultado. |
| Partes com entregas independentes e integração verificável | Responsáveis por frente em paralelo, com entradas, saídas e critérios compartilhados. Um responsável integra o resultado. |
| Uma entrega pronta precisa de verificação crítica | Separe produção e verificação. Dê ao verificador acesso à entrega e às evidências primárias necessárias para testá-la. |
| Uma entrega tem classes distintas de defeitos plausíveis | Inspeções por cenário, independentes na primeira passada, seguidas de consolidação por evidência. |
| Existem alternativas e uma checagem consegue distinguir candidatas válidas | Best-of-N com tentativas isoladas e um seletor verificável. Produza candidatas sem repetir ações externas reais. |
| A escolha exige julgamento sobre preferências ou trade-offs | Propostas independentes com rubrica comum. Use um painel quando as perspectivas adicionais puderem mudar a decisão. Encaminhe ao decisor divergências de preferência que a evidência não resolve. |

3. Defina fronteiras de acesso, a sequência de integração e quando parar. Quando houver uma ação externa sobre estado compartilhado, atribua a execução a um responsável autorizado, confirme o estado antes de agir e verifique o efeito depois. Se houver dependência de uma ação do usuário, mantenha a execução seguinte condicionada à confirmação dessa mudança.
4. Em um pedido de planejamento, entregue o fluxo escolhido, os contratos e os critérios de verificação. Em execução, aplique as etapas viáveis dentro do escopo. Se não houver subagentes, mantenha as checagens cabíveis na execução sequencial. Ao relatar uma revisão independente, indique se houve contexto ou modelo separado.
