---
name: padroes-projeto
description: Seleciona e justifica padrões de projeto de software a partir de pontos reais de variação, contratos e restrições da linguagem. Use ao projetar ou refatorar componentes, comparar padrões GoF e opções idiomáticas, ou decidir se um padrão agrega valor quando a stack ainda está em aberto.
---

# Selecionar padrões de projeto

1. Identifique o comportamento que precisa variar e quem decide a variação. Exemplos incluem política escolhida por operação, provedor configurado na inicialização, fluxo com transições explícitas e integração com uma API externa.
2. Num projeto existente, inspecione implementações, chamadores, testes, versão da linguagem e mecanismos de composição do framework. Registre os contratos relevantes, como semântica de erros, transações, cancelamento ou ciclo de vida. Quando faltarem dados para decidir, declare a hipótese e mostre o que a invalidaria.
3. Compare a solução idiomática mais direta com um padrão que resolva a mesma pressão. Consulte a [matriz de decisão](references/matriz-de-decisao.md) para distinguir intenções parecidas e testar os limites da proposta. Verifique se funções, tipos, módulos ou extensões do framework já expressam a decisão com menos manutenção.
4. Escolha onde a variação entra e onde ocorre a composição. Diferencie seleção de comportamento, construção de dependências e tradução de contratos. Em projetos com várias linguagens, preserve o contrato entre componentes e adapte a implementação a cada ecossistema.
5. Ajuste a entrega ao pedido. Em análise, descreva o problema, a proposta, uma alternativa concreta, os custos e como confirmar a decisão. Em implementação, faça a menor mudança que cobre o caso, preserve os chamadores e execute os testes relevantes. Cubra a seleção, a falha ou a transição que motivou a abstração.
