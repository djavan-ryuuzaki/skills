# Composição de fluxos

## Contrato mínimo de execução

Registre a entrega, o estado inicial, os responsáveis por etapa e os critérios observáveis. Descreva cada dependência em termos de um artefato ou decisão, por exemplo “o contrato de saída do endpoint foi aprovado”. Para cada etapa distribuída, indique quem pode escrever, o limite de tempo ou tentativas, o próximo consumidor e como comunicar um impedimento. Separe conclusão, verificação pendente e encerramento por limite.

Escolha o menor grafo que respeite essas dependências. Dê um único responsável à decisão ou escrita compartilhada. Se a paralelização depende de simular outra frente, defina o contrato primeiro e substitua a simulação pela implementação real antes da aceitação. Trabalho que só será útil se todas as outras frentes terminarem merece uma estimativa do custo de integração antes da delegação.

## Ciclo combinado para mudanças amplas

O vídeo apresenta a composição a seguir como experiência do autor. Experimente o fluxo completo quando a tarefa tiver incerteza de design, esforço de implementação e riscos distintos de verificação.

1. **Escolha de design.** Fixe critérios e proponha alternativas de forma independente. Compare evidências e registre os trade-offs e a opção escolhida. Se a opção já decorre dos requisitos e do código, registre a decisão e prossiga.
2. **Implementação.** Execute com um responsável ou com frentes compatíveis. Preserve a instrução relevante do usuário literalmente e registre a decisão de design como contexto separado. Integre antes de verificar o comportamento de ponta a ponta.
3. **Verificação.** Entregue ao verificador a versão integrada, os requisitos e as evidências brutas. Se houver classes de falhas distintas, aplique inspeções por cenário e consolide a união dos achados comprovados.
4. **Correção direcionada.** Retorne ao responsável com a menor descrição reproduzível da falha e o contrato afetado. Repita a checagem afetada e a regressão necessária na nova versão. Encerre quando os critérios obrigatórios passarem ou quando o limite de execução for atingido. Comunique pendências e o estado do artefato.

## Casos de escolha

- **Alteração de formato com consumidores.** Mapeie quais destinatários recebem a saída nova e quais continuam no fluxo antigo. Fixe o esquema, os valores padrão e as regras de compatibilidade antes de separar as frentes. Teste o arquivo real nos consumidores do formato novo e preserve uma amostra histórica para verificar o fluxo antigo. Se o novo formato chegar também a um consumidor legado, inclua esse caminho na verificação de integração.
- **Correção com teste de regressão reproduzível.** Uma solução direta com verificação é a primeira referência. Se várias abordagens plausíveis persistirem, compare candidatas isoladas com o mesmo teste de regressão e os mesmos limites.
- **Escolha arquitetural com requisitos em tensão.** Um painel ajuda quando custo de mudança, compatibilidade e facilidade de operação apontam em direções diferentes. Antes de convocá-lo, declare os requisitos obrigatórios e qual decisão as avaliações precisam subsidiar.

## Validação de um fluxo novo

Compare com um agente único usando as mesmas tarefas, critérios e ferramentas. Para isolar a topologia, equipare o orçamento total de modelo e ferramentas. Registre também a configuração que de fato seria usada, com custo, tempo e qualidade observados. Se um padrão combinado vencer, retire uma etapa por vez para descobrir quais etapas justificam sua permanência.
