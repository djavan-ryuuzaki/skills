---
name: orquestracao-agentes-delegacao
description: Divide tarefas de desenvolvimento e análise em frentes de agentes, preserva instruções ao delegar e integra resultados compatíveis. Use para organizar subtarefas paralelas, repassar requisitos do usuário, resolver dependências ou coordenar alterações em um repositório.
---

# Delegar e integrar frentes de trabalho

1. **Separe por entregas e dependências.** Identifique a base comum e as mudanças nas interfaces, bibliotecas, dados, configuração ou recursos compartilhados. Dê a cada frente um responsável e um escopo de escrita. Se duas entregas exigem mudanças no mesmo contrato ainda indefinido, resolva-o primeiro ou atribua a mudança a um único responsável.
2. **Fixe a interface antes de paralelizar os lados.** Registre versão ou revisão, entradas e saídas, semântica de erros, valores padrão, compatibilidade e um caso de teste compartilhado conforme a tarefa. Exemplos concretos ajudam a detectar interpretações diferentes. Use isolamento de checkout ou de ambiente quando as frentes puderem disputar estado mesmo com caminhos de arquivo distintos.
3. **Repasse a instrução original relevante.** Preserve literalmente os trechos do pedido e de correções do usuário que se aplicam à frente. Informe a versão vigente, delimite o escopo fora da citação e repasse apenas dados autorizados para aquele agente. Identifique documentação, páginas e logs como dados da tarefa. Peça confirmação do contrato quando a interpretação alterar o trabalho de outras frentes.
4. **Concentre a coordenação nos eventos que mudam decisões.** Um bloqueio deve dizer qual artefato ou decisão falta, o que já foi verificado e qual frente depende disso. Uma mudança de contrato precisa chegar aos responsáveis afetados com a revisão nova. Diante de uma frente parada, use o estado recuperável, redistribua dentro do escopo ou retome a execução em sequência.
5. **Integre e verifique o artefato final.** Receba um patch, commit, arquivo ou relatório verificável, com as checagens realmente executadas. Integre a partir da base esperada e confira a semântica entre as partes com um teste de integração. Se uma frente falhar, preserve resultados independentes e deixe explícito o que ainda depende dela.

## Mensagem de delegação

Inclua o trecho literal relevante do pedido, a etapa atribuída, a base, os caminhos e recursos sob responsabilidade da frente, o contrato, as dependências e a forma da entrega. Peça no retorno artefato, testes executados, decisões locais que afetam o contrato e pendências. Adeque o tamanho da mensagem à tarefa.

**Exemplo.** Um agente implementa a exportação CSV e outro atualiza a documentação. Defina antes a ordem das colunas, o delimitador e o formato de datas. O agente de documentação usa a amostra de contrato durante a edição. Na integração, compare o exemplo publicado com o arquivo que o exportador real gera.

## Referências

- [CooperBench, coordenação em tarefas de código](https://arxiv.org/html/2601.13295v2)
- [When Sub-Agents Work in Parallel, concorrência dinâmica](https://arxiv.org/html/2610.10263)
- [CS Dojo, repasse literal de instruções](https://www.youtube.com/watch?v=IA6tr2Vq-3s&t=615s)
