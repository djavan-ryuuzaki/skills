---
name: padroes-projeto-javascript-typescript
description: Seleciona e aplica padrões de projeto idiomáticos em JavaScript e TypeScript para políticas, estados, adaptadores, composição e eventos. Use ao projetar ou refatorar módulos e componentes JS ou TS no navegador, Node.js ou em frameworks.
---

# Padrões de projeto em JavaScript e TypeScript

Confira o runtime, a versão e o sistema de módulos do projeto. Identifique onde o framework monta dependências e quais fronteiras precisam de validação, como requisições, mensagens e configuração. Tipos do TypeScript não executam essa validação em runtime.

| Problema | Implementação a avaliar |
| --- | --- |
| Uma política varia por chamada | Passe uma função tipada ou use um mapa local de funções para Strategy. Use objetos quando a política também possuir estado ou várias operações relacionadas. |
| Uma entidade tem variantes fechadas com dados distintos | Em TypeScript, use uma união discriminada com verificação de exaustividade por `never`. Em JavaScript, use objetos com um discriminante e valide entradas externas. Centralize as transições. |
| Uma integração externa tem contrato próprio | Monte um Adapter por função ou objeto que satisfaça o contrato estrutural do consumidor. Normalize falhas e preserve o contrato de cancelamento quando ele existir, por exemplo com `AbortSignal`. |
| Chamadas precisam de telemetria ou outra camada transversal | Use middleware do framework ou uma função de ordem superior. Preserve retorno, rejeição assíncrona e, ao envolver métodos, o contexto de `this` quando necessário. |
| Consumidores assinam eventos locais | Use a API de eventos adequada ao runtime ou ao framework. Defina quem remove a assinatura e como falhas de handlers serão observadas. |

**Exemplo.** Para calcular frete com fórmulas distintas por região, modele as fórmulas como funções e selecione a política no serviço que conhece a região. Se uma cotação passar a vir de um fornecedor externo, use um adaptador na borda. Defina se o contrato será assíncrono para todos os chamadores e cubra região desconhecida e rejeição do fornecedor.

Apresente a solução direta e a alternativa com abstração em termos do contrato do módulo. Se implementar, confira a compatibilidade com os chamadores, o typecheck em TypeScript e os testes para o erro que cruza a fronteira.

## Referências

- [MDN, módulos JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)
- [TypeScript Handbook, narrowing e uniões discriminadas](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
- [TypeScript Handbook, tipos estruturais para programadores JavaScript](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html)
