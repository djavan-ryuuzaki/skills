---
name: orquestracao-agentes-amostragem
description: Aplica best-of-N a respostas, transformações de dados, planos ou artefatos com candidatas isoladas e um critério de seleção verificável. Use quando abordagens alternativas podem ser comparadas por testes, validação de dados, fontes primárias ou outra métrica confiável.
---

# Escolher entre tentativas com best-of-N

1. Defina o que elimina uma candidata e como ordenar as válidas antes de gerar alternativas. Use primeiro requisitos, regressões e restrições obrigatórias. Use métricas pertinentes ao pedido ou diferenças de custo e simplicidade no desempate. Se o critério essencial exigir julgamento, use uma rubrica explícita e informe essa limitação da seleção.
2. Limite as tentativas por custo, tempo ou chamadas. Use a mesma referência, requisitos e limites por tentativa. Para medir o ganho de amostragem independente, gere candidatas sem acesso às anteriores. Use cópias, rascunhos ou simulações para alternativas que alteram estado, como planos de agenda ou atualizações de registros. Aplique no destino real somente a alternativa selecionada, se autorizada.
3. Execute as mesmas checagens a partir de um estado limpo por candidata. Mantenha invariantes e casos de verificação fora do controle das tentativas quando eles definem a escolha. Em um benchmark que mede generalização, reserve exemplos que não participam da geração ou do ajuste da rubrica. Registre o caso quando uma falha ou instabilidade do ambiente impedir a comparação.
4. Elimine candidatas que falham em critérios obrigatórios. Selecione uma candidata válida e repita as checagens depois de aplicá-la ao destino real. Se for preciso combinar partes de candidatas, trate o resultado como uma nova candidata. Se nenhuma passar e ainda houver orçamento, direcione a próxima tentativa com as falhas observadas. Encerre ao atingir um resultado suficiente ou o limite e registre o motivo.

**Exemplo.** Compare dois métodos de normalizar uma planilha de estoque. Rode ambos sobre a mesma cópia. Elimine resultados com chaves duplicadas ou linhas sem referência, reconcilie quantidades por unidade e compare contra uma amostra revisada. Se os dois passarem, use o critério de desempate definido antes do teste.

Em uma avaliação com resposta de referência, conte separadamente quantas tarefas tiveram ao menos uma candidata válida e quantas tiveram uma válida selecionada. Sem uma referência ou uma checagem confiável, reporte apenas o que o critério usado demonstra.

## Referências

- [Large Language Monkeys, cobertura da amostragem e precisão da seleção](https://arxiv.org/html/2407.21787)
- [BrowseComp, avaliação de busca de respostas verificáveis](https://openai.com/index/browsecomp/)
- [Huang et al., comparação com votação em amostras independentes](https://arxiv.org/html/2310.01798v2)
- [When Sub-Agents Work in Parallel, alternativas concorrentes e custo](https://arxiv.org/html/2610.10263)
