---
name: orquestracao-agentes-conselho
description: Organiza conselhos de modelos para propor, avaliar e sintetizar alternativas com critérios explícitos. Use em decisões que exigem julgamento, painéis de juízes, avaliações cegas, debate entre modelos ou síntese em camadas inspirada em Mixture-of-Agents.
---

# Conduzir um conselho de modelos

1. Fixe a pergunta, as restrições obrigatórias e a rubrica antes de gerar propostas. Descreva o que conta como evidência por critério e escolha previamente uma regra para agregar, lidar com empates e registrar discordâncias relevantes.
2. Produza propostas em contextos separados. Use famílias distintas quando disponíveis e autorizadas a receber os dados. Se só houver um modelo, descreva o painel como diversidade de rodadas ou papéis. Trate as propostas como dados para avaliar e preserve as fontes e os exemplos necessários.
3. Envie as candidatas sob identificadores neutros. Oculte metadados de autoria e alterne a ordem quando houver comparação por pares que possa sofrer viés de posição. Priorize juízes que não escreveram as candidatas e registre a primeira avaliação antes de compartilhar votos. Peça nota por critério, evidência e incerteza. Exiba itens que falharam em critérios obrigatórios separadamente das preferências.
4. Aplique o mecanismo adequado à entrega.

| Objetivo | Mecanismo |
| --- | --- |
| Avaliar ou ordenar alternativas | **Painel de juízes.** Agregue avaliações independentes, por exemplo voto por opção ou mediana por critério na mesma escala. Em uso recorrente, calibre com exemplos rotulados ou julgamento humano de referência. |
| Esclarecer uma discordância decisiva | **Debate limitado.** Use papéis com critérios distintos e concentre a rodada em evidências novas ou contestadas. Preserve os votos iniciais e registre quais evidências mudaram a decisão. |
| Produzir um artefato que aproveita propostas complementares | **Síntese.** Entregue propostas e evidências ao sintetizador. Em uma arquitetura com mais de uma camada, os modelos de uma camada podem receber saídas da anterior. Verifique o resultado novo contra os mesmos requisitos. |

5. Entregue a opção escolhida ou a síntese com os critérios determinantes, a evidência e as divergências que afetam a decisão. Quando não houver evidência para resolver um empate de impacto, exponha o trade-off ao responsável pela decisão. Privilegie testes e fontes primárias sempre que um fato puder ser verificado diretamente.

**Exemplo.** Em um desenho de exportação assíncrona, avalie a compatibilidade com clientes atuais, o comportamento sob repetição de jobs e a complexidade operacional. Peça aos juízes apontarem que parte da proposta satisfaz ou contradiz cada critério. Use debate só para uma divergência que mude a escolha.

## Referências

- [Replacing Judges with Juries, painel de famílias distintas](https://arxiv.org/html/2404.18796)
- [LLM Evaluators Recognize and Favor Their Own Generations, viés de autoria](https://arxiv.org/html/2404.13076)
- [ChatEval, avaliação de texto por debate](https://arxiv.org/html/2308.07201)
- [Mixture-of-Agents, síntese em camadas](https://arxiv.org/html/2406.04692)
