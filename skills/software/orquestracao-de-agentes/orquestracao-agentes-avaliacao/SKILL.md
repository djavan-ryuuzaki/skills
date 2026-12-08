---
name: orquestracao-agentes-avaliacao
description: Avalia fluxos com múltiplos agentes e diagnostica falhas de coordenação, desenho e verificação. Use para comparar uma orquestração com agente único, medir sucesso e custo, investigar execuções malsucedidas ou calibrar um fluxo antes de adotá-lo.
---

# Avaliar uma orquestração

1. **Defina o sucesso na entrega.** Monte tarefas representativas e estratifique as diferenças que afetam a topologia, como dependências sequenciais, partes decomponíveis, volume de ferramentas e disponibilidade de verificação objetiva. Congele critérios, dados, ferramentas e versões relevantes antes de comparar fluxos.
2. **Compare com uma linha de base.** Use um agente único com os mesmos requisitos e ferramentas nas mesmas tarefas. Em um teste de efeito da topologia, equipare o orçamento total entre configurações. Em um teste operacional, avalie também os fluxos como seriam executados e reporte seus custos reais. Para execuções estocásticas, repita quando o orçamento permitir e informe quantidade de casos e variabilidade.
3. **Meça o fluxo até a entrega.** Registre sucesso pelos critérios, custo total, tempo de ponta a ponta, tempo de espera, chamadas, retrabalho, resultados parciais e abandonos. Defina antes o tratamento de timeouts e falhas de infraestrutura para que eles apareçam no relatório. Compare as mesmas tarefas entre as configurações e mantenha exemplos de ganho e regressão.
4. **Localize a primeira quebra com evidência.** Use os registros para mapear o evento à categoria mais pertinente. Registre o contrato esperado, o evento observado, o efeito a jusante e o artefato ou log que permite confirmar a hipótese.

| Categoria inspirada em MAST | O que examinar |
| --- | --- |
| Desenho do sistema | Escopo ambíguo, ferramenta inadequada, etapa repetida, dependência omitida ou ausência de condição de término. |
| Desalinhamento entre agentes | Contrato interpretado de modo diferente, requisito perdido em um repasse, mudança feita sobre outra revisão ou promessa sem artefato que a confirme. |
| Verificação | Resultado aceito sem executar o critério, comparação de versões diferentes, checagem incompleta ou aprovação prematura. |

5. **Mude um fator e repita.** Ajuste a causa mais provável e rode o caso de falha e um caso que já passava. Para decidir se vale manter uma etapa, compare com e sem a etapa no mesmo subconjunto. Informe em que tipo de tarefa a mudança compensou e quais resultados continuam incertos.

**Exemplo.** Duas frentes passaram nos testes locais de CSV, mas discordaram sobre o formato de data. O merge automático foi bem-sucedido. Registre a versão do contrato que cada uma usou, corrija a fronteira compartilhada e inclua um teste com a saída real do exportador na entrada do consumidor.

## Referências

- [MAST, taxonomia de falhas em sistemas multiagentes](https://arxiv.org/html/2503.13657)
- [Kim et al., comparação de arquiteturas e linha de base](https://doi.org/10.1038/s42256-026-01268-y)
- [Li et al., custo e falhas da concorrência dinâmica](https://arxiv.org/html/2610.10263)
- [CooperBench, conflitos de merge e compatibilidade semântica](https://arxiv.org/html/2601.13295v2)
