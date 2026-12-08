---
name: orquestracao-agentes-amostragem
description: Executa best-of-N para uma mesma tarefa com candidatas isoladas e seleção por verificações objetivas. Use quando houver múltiplas abordagens plausíveis para uma correção, um algoritmo ou uma resposta e for possível compará-las com testes, métricas ou um verificador confiável.
---

# Escolher entre tentativas com best-of-N

1. Defina o que elimina uma candidata e como ordenar as válidas antes de gerar alternativas. Use primeiro requisitos, regressões e restrições obrigatórias. Use métricas pertinentes ao pedido ou diferenças de custo e simplicidade no desempate. Se o critério essencial exigir julgamento, use uma rubrica explícita e informe essa limitação da seleção.
2. Parta do menor conjunto de tentativas que explore abordagens plausivelmente diferentes, com teto de custo, tempo ou chamadas. Comece da mesma revisão e dê a cada tentativa os mesmos requisitos, ferramentas permitidas e dados de comparação. Para patches, use worktrees, cópias ou branches isolados com ambientes de teste compatíveis. Para saídas textuais, gere candidatas sem acesso às respostas anteriores quando a meta for medir o ganho de amostragem independente.
3. Execute as mesmas checagens a partir de um estado limpo por candidata. Mantenha invariantes e casos de verificação fora do controle das tentativas quando eles definem a escolha. Em um benchmark que mede generalização, reserve exemplos que não participam da geração ou do ajuste da rubrica. Registre o caso quando uma falha ou instabilidade do ambiente impedir a comparação.
4. Elimine candidatas que falham em critérios obrigatórios. Selecione uma candidata válida e repita as checagens depois de aplicá-la ao destino real. Se for preciso combinar partes de candidatas, trate o resultado como uma nova candidata. Se nenhuma passar e ainda houver orçamento, direcione a próxima tentativa com as falhas observadas. Encerre ao atingir um resultado suficiente ou o limite e registre o motivo.

**Exemplo.** Compare duas correções para um erro de arredondamento de frete calculado em centavos. Fixe a regra de arredondamento, use casos na fronteira e inclua uma regressão de totais conhecidos. Execute a mesma suíte nas duas cópias e adote a menor alteração entre as que cumprem o contrato.

Em uma avaliação com resposta de referência, conte separadamente quantas tarefas tiveram ao menos uma candidata válida e quantas tiveram uma válida selecionada. Sem uma referência ou uma checagem confiável, reporte apenas o que o critério usado demonstra.

## Referências

- [Large Language Monkeys, cobertura da amostragem e precisão da seleção](https://arxiv.org/html/2407.21787)
- [Huang et al., comparação com votação em amostras independentes](https://arxiv.org/html/2310.01798v2)
- [When Sub-Agents Work in Parallel, alternativas concorrentes e custo](https://arxiv.org/html/2610.10263)
