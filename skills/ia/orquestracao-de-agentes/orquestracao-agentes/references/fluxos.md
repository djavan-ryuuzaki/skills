# Composição de fluxos

## Contrato mínimo de execução

Registre a entrega, o estado inicial, os responsáveis por etapa e os critérios observáveis. Descreva cada dependência em termos de um artefato, fato, decisão ou mudança confirmada. Para cada etapa distribuída, indique quem pode escrever, o limite de tempo ou tentativas, quem recebe a entrega e como comunicar impedimentos.

Escolha o fluxo mais simples que respeite essas dependências. Dê um responsável à decisão ou escrita compartilhada. Se uma frente trabalhar com amostra ou simulação, verifique o resultado com o insumo real antes da aceitação. Quando várias frentes precisarem da mesma decisão, forneça a versão vigente em um lugar comum. Se um dado ainda pode mudar, registre o intervalo ou a hipótese usados. Quando o dado mudar, atualize a referência e refaça as comparações afetadas.

Ao lidar com efeitos externos, distribua levantamentos que possam ocorrer em modo de leitura e ordene as ações que dependem do estado anterior. Confirme o estado no destino antes da ação e verifique o resultado pelo identificador ou pela alteração esperada. Se uma chamada falhar sem resposta conclusiva, consulte o destino antes de tentar novamente. Confirme uma alteração feita pelo usuário antes de executar ações que dependam dela.

## Ciclo combinado para mudanças amplas

O vídeo apresenta a composição como experiência do autor no desenvolvimento de software. Em outros domínios, use-a como hipótese quando a tarefa tiver uma escolha inicial relevante, uma etapa substancial de produção e riscos distintos de verificação.

1. **Decisão de abordagem.** Fixe critérios. Quando houver alternativas relevantes, compare propostas independentes por evidências e preferências autorizadas. Se os requisitos já determinarem a opção, prossiga com ela.
2. **Produção ou execução.** Trabalhe com um responsável ou frentes compatíveis. Preserve as instruções relevantes do usuário literalmente e forneça a decisão de abordagem como contexto separado. Integre antes da validação final.
3. **Verificação.** Forneça a versão integrada, os requisitos e as evidências primárias. Havendo classes de falha distintas, use inspeções por cenário e preserve os achados sustentados.
4. **Correção direcionada.** Entregue ao responsável evidência reproduzível e o requisito afetado. Repita a verificação relevante. Encerre com os critérios atendidos ou com as pendências identificadas ao atingir o limite.

## Casos de escolha

| Tarefa | Divisão ou padrão possível | Evidência de conclusão |
| --- | --- | --- |
| Comparar políticas ou indicadores entre regiões | Divida por região ou por fonte independente. Fixe período, população, unidade e formato de citação. Mantenha as decisões de síntese com um responsável. | Cada alegação aponta para fonte primária. Períodos e denominadores permitem a comparação ou a diferença está explícita. |
| Consolidar planilhas de inscrições | Separe leitura de fontes independentes quando o volume justificar. Use regras fixas para validar, unir e deduplicar. Use best-of-N em cópias apenas se houver métodos plausíveis de extração com uma referência que os distinga. | Totais reconciliados com as origens, chaves conferidas e casos ambíguos identificados para resolução. |
| Produzir um guia ou uma comunicação editorial | Gere alternativas quando houver escolhas reais de tom ou organização. Use uma rubrica para comparar adequação ao público e um revisor para conferir afirmações. | Fatos ligados às fontes, itens obrigatórios cobertos e versão final conferida segundo a rubrica. |
| Atender um pedido que muda um registro | Preserve a conversa e as ações dependentes com um responsável. Se ajudar, delegue consultas independentes, como localizar uma regra ou resumir uma política. | Estado final confirmado pela identificação do registro. Se a ação depender do usuário, o resultado distingue o que foi concluído do que aguarda sua intervenção. |

- **Alteração de formato com consumidores.** Mapeie quais destinatários recebem a saída nova e quais continuam no fluxo antigo. Fixe o esquema, os valores padrão e as regras de compatibilidade antes de separar as frentes. Teste o arquivo real nos consumidores do formato novo e preserve uma amostra histórica para verificar o fluxo antigo. Se o novo formato chegar também a um consumidor legado, inclua esse caminho na verificação de integração.

## Validação de um fluxo novo

Compare com um agente único ou uma sequência determinística usando tarefas e critérios equivalentes. Para isolar a topologia, equipare o orçamento total. Registre também a configuração que seria adotada, com custo, tempo e qualidade observados. Se um padrão combinado vencer, retire uma etapa por vez para identificar sua contribuição.
