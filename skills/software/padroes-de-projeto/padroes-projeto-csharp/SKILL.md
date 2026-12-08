---
name: padroes-projeto-csharp
description: Seleciona e aplica padrões de projeto idiomáticos em C# e .NET usando delegates, interfaces, composição e injeção de dependências. Use ao projetar ou refatorar serviços .NET, políticas, adaptadores, middleware ou componentes com ciclo de vida próprio.
---

# Padrões de projeto em C# e .NET

Confira `TargetFramework`, a versão da linguagem, o host e o contêiner já usados. Identifique se a variação acontece na inicialização, no escopo da requisição ou em cada operação.

| Problema | Implementação a avaliar |
| --- | --- |
| Uma regra de negócio intercambiável tem uma operação | Use `Func` ou um delegate de domínio para Strategy. Use uma interface quando várias operações ou dependências associadas compuserem o contrato. Preserve `CancellationToken` nos contratos assíncronos que admitem cancelamento. |
| Há várias implementações de um serviço | Registre implementações no ponto de composição e mantenha a regra de seleção perto do caso de uso. Considere serviços com chave se o alvo os suportar e a seleção for adequada ao contêiner. Para escolhas de domínio, uma fábrica tipada ou um mapa explícito pode tornar as opções e falhas visíveis. |
| O framework precisa gerenciar instâncias e descarte | Escolha entre `Transient`, `Scoped` e `Singleton` pelo tempo de uso. Um singleton deve ser seguro para concorrência e não deve capturar dependências scoped. Um serviço em segundo plano pode criar um escopo explícito por unidade de trabalho. |
| Uma camada acrescenta comportamento transversal | Use middleware para o fluxo HTTP ou um Decorator de interface para chamadas de serviço. Teste a ordem das camadas, o tratamento de exceções e o alcance da política. |
| O domínio precisa representar estados definidos | Use `enum` ou tipos que carreguem os dados próprios de cada estado, com `switch` e transições centralizadas. Considere classes de State se cada fase passar a ter comportamento independente. |

**Exemplo.** Um worker singleton processa lotes com um `DbContext` scoped. Crie um escopo por lote e resolva o processador nesse escopo. Passe o token de cancelamento pelo contrato do processador. Teste descarte após falha ou cancelamento e verifique se lotes independentes ficam isolados.

Ao implementar, valide registros, seleção e escopos pela composição real do host quando o contêiner for parte do comportamento.

## Referências

- [Microsoft Learn, visão geral da injeção de dependências e serviços com chave](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/overview)
- [Microsoft Learn, ciclos de vida dos serviços](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/service-lifetimes)
- [Microsoft Learn, diretrizes de injeção de dependências](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)
