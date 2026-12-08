---
name: orquestracao-agentes
description: Escolhe como orquestrar agentes de IA para tarefas de software, pesquisa e análise. Use para decidir entre agente único, delegação em paralelo, verificação independente, best-of-N, conselho de modelos ou um fluxo combinado, considerando dependências, custo e critérios de sucesso.
---

# Escolher uma arquitetura de orquestração

1. Identifique a entrega, suas condições de aceitação, o estado a preservar e as ferramentas que podem verificar o resultado. Mapeie o que depende de decisões anteriores, o que disputa escrita no mesmo estado e o que pode produzir um resultado útil por si só. Confira as capacidades, autorizações e o orçamento disponíveis antes de propor execução distribuída.
2. Escolha o fluxo mais simples que trate o problema observado. Use a tabela para escolher e a [referência de composição](references/fluxos.md) para modelos de execução e exemplos. Consulte a [síntese dos estudos](references/evidencias.md) para justificar escolhas e delimitar as conclusões.

| Estrutura da tarefa | Fluxo a avaliar |
| --- | --- |
| Mudança delimitada, caminho principalmente sequencial ou estado compartilhado que muda a cada etapa | Um agente executa em sequência e usa checagens no ponto em que geram evidência. |
| Partes com entregas independentes e compatibilidade verificável | Responsáveis por frente em paralelo, com contratos explícitos e um responsável pela integração. |
| Uma entrega pronta precisa de verificação crítica | Implementador e verificador em momentos distintos. Dê ao segundo acesso ao artefato e aos critérios e peça evidência verificável. |
| Uma entrega tem classes distintas de defeitos plausíveis | Inspeções por cenário, independentes na primeira passada, seguidas de consolidação por evidência. |
| Existem soluções alternativas e um teste separa candidatas válidas | Best-of-N com tentativas isoladas sobre a mesma base e um seletor verificável. |
| A escolha exige julgamento sobre trade-offs | Propostas independentes e um painel com rubrica comum. Use debate ou síntese em camadas quando o resultado justificar o custo adicional. |

3. Defina quem decide, quem pode escrever, como entram e saem os artefatos e quando parar. Reserve tempo para checar a entrega integrada. Reúna trabalho paralelo no ponto em que a próxima decisão depende dele. Se uma dependência mudar, reavalie apenas as frentes afetadas.
4. Em um pedido de planejamento, entregue a topologia escolhida, os contratos e o critério de verificação. Em um pedido de execução, aplique as etapas viáveis dentro do escopo. Se não houver subagentes, use uma execução sequencial com testes e declare quais checagens tiveram independência de contexto ou de modelo de fato.
