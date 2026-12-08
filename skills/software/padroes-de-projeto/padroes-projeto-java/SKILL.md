---
name: padroes-projeto-java
description: Seleciona e aplica padrões de projeto idiomáticos em Java usando interfaces funcionais, composição, injeção por construtor e fábricas. Use ao projetar ou refatorar componentes Java, estratégias, adaptadores, entidades com estados ou provedores de extensão.
---

# Padrões de projeto em Java

Confira a versão do JDK configurada no build, o framework e o ponto em que as dependências são montadas. Em projetos com contêiner, use os mecanismos de composição já adotados para explicitar a seleção de implementações e os ciclos de vida.

| Problema | Implementação a avaliar |
| --- | --- |
| Uma política tem uma única operação | Use uma lambda ou referência de método com uma interface funcional. Use uma interface de domínio se ela precisar nomear a intenção, definir uma exceção checada ou representar um contrato com várias operações. |
| A criação tem regras ou parâmetros opcionais | Compare construtor ou fábrica estática com Builder. Use Builder quando houver montagem incremental ou muitas combinações válidas. Considere `record` para valores e verifique se invariantes e mutabilidade dos componentes foram tratadas. |
| Implementações são empacotadas por terceiros | Mantenha a composição explícita para dependências conhecidas. Considere `ServiceLoader` quando módulos ou JARs publicados separadamente precisam registrar provedores. Defina a regra para zero, um ou vários candidatos. |
| Código externo precisa falar o vocabulário da aplicação | Use Adapter que converta dados e propague falhas conforme o contrato de domínio. Em serviços gerenciados, mantenha a lógica de seleção fora da implementação do adaptador. |
| Estados têm variantes fechadas e dados diferentes | Na versão de JDK compatível, considere tipos `sealed` e `record`, com `switch` por padrão onde disponível. Modele transições e teste estados inválidos. Use classes de State se a distribuição de responsabilidades justificar. |

**Exemplo.** Um cotador pode receber `PoliticaDeFrete` pelo construtor. Cada política pode ser uma lambda enquanto o contrato for uma operação pura. Se clientes escolherem provedores por pedido, coloque a chave e a regra de seleção no serviço que conhece o pedido. Teste chave inválida e mantenha a conversão das exceções do SDK no adaptador.

Ao implementar, valide o build com o JDK alvo. Teste a composição quando algum container ou mecanismo de descoberta passar a escolher um provedor.

## Referências

- [Oracle, interfaces funcionais de `java.util.function`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/function/package-summary.html)
- [Oracle, `ServiceLoader`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ServiceLoader.html)
- [Oracle, classes record](https://docs.oracle.com/en/java/javase/21/language/records.html)
- [Oracle, pattern matching em `switch`](https://docs.oracle.com/en/java/javase/21/language/pattern-matching-switch.html)
