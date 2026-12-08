---
name: orquestracao-agentes-avaliacao
description: Avalia fluxos de agentes em diferentes domínios e diagnostica falhas de coordenação, desenho e verificação. Use para comparar uma orquestração com uma linha de base, medir resultado e custo, investigar falhas ou calibrar um fluxo antes de adotá-lo.
---

# Avaliar uma orquestração

1. **Defina sucesso por tipo de entrega.** Em pesquisa, meça cobertura e se as fontes sustentam as afirmações. Em dados, compare com referências ou reconcilie valores. Em produção editorial, calibre uma rubrica com exemplos do público ou do decisor. Em operações, verifique o estado final, efeitos indevidos e pedidos que ficaram pendentes. Use tarefas representativas e preserve a revisão das fontes e do ambiente.
2. **Compare com uma linha de base.** Use um agente único ou o fluxo determinístico disponível com os mesmos requisitos e dados. Para isolar o efeito da topologia, mantenha as demais condições comparáveis e equipare o orçamento total. Para adoção operacional, reporte também o custo real. Em operações com estado mutável, use cópias, simulações ou replays comparáveis. Em tarefas conversacionais, mantenha o mesmo protocolo de interação e documente o comportamento do simulador quando houver.
3. **Meça o fluxo até a entrega.** Registre sucesso, custo total, tempo de ponta a ponta, retrabalho e resultados parciais. Inclua, conforme a tarefa, ações indevidas, duplicatas, espera e esforço adicional do usuário. Defina como contar falhas de infraestrutura e timeouts. Em execuções estocásticas, repita quando o orçamento permitir e informe tamanho da amostra, variabilidade e exemplos de ganho e regressão.
4. **Localize a primeira quebra com evidência.** Use os registros para mapear o evento à categoria mais pertinente. Registre o contrato esperado, o evento observado, o efeito a jusante e o artefato ou log que permite confirmar a hipótese.

| Categoria inspirada em MAST | O que examinar |
| --- | --- |
| Desenho do sistema | Escopo ambíguo, ferramenta inadequada, etapa repetida, dependência omitida ou ausência de condição de término. |
| Desalinhamento entre agentes | Contrato interpretado de modo diferente, requisito perdido em um repasse, mudança feita sobre outra revisão ou promessa sem artefato que a confirme. |
| Verificação | Resultado aceito sem executar o critério, comparação de versões diferentes, checagem incompleta ou aprovação prematura. |

5. **Mude um fator e repita.** Ajuste a causa mais provável e rode o caso de falha e um caso que já passava. Para decidir se vale manter uma etapa, compare com e sem a etapa no mesmo subconjunto. Informe em que tipo de tarefa a mudança compensou e quais resultados continuam incertos.

**Exemplo.** Compare um fluxo de triagem de solicitações simuladas com uma versão que usa um agente e a tabela de encaminhamento. As duas versões recebem a mesma versão das regras e os mesmos casos. Meça classificação correta, registros duplicados, pedidos de esclarecimento e tempo. Se a versão multiagente gerar duplicatas, rastreie a primeira escrita e teste se atribuir a atualização a um responsável elimina a falha.

## Referências

- [MAST, taxonomia de falhas em sistemas multiagentes](https://arxiv.org/html/2503.13657)
- [Kim et al., comparação de arquiteturas e linha de base](https://doi.org/10.1038/s42256-026-01268-y)
- [Li et al., custo e falhas da concorrência dinâmica](https://arxiv.org/html/2610.10263)
- [CooperBench, conflitos de merge e compatibilidade semântica](https://arxiv.org/html/2601.13295v2)
- [Yang e Shi, comparação em atendimento simulado](https://arxiv.org/html/2610.27655)
