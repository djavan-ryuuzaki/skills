---
name: padroes-projeto-php-laravel
description: Aplica padrões de projeto em PHP com Laravel usando service providers, injeção por construtor, bindings contextuais, escopos e mecanismos do framework. Use ao projetar ou refatorar serviços, estratégias, adaptadores, jobs ou fronteiras com Eloquent em projetos Laravel.
---

# Padrões de projeto em Laravel

Confira a versão de `laravel/framework` no `composer.lock`, os providers existentes e onde o código roda. Requisições HTTP, workers de fila, comandos e Octane podem usar o mesmo serviço com ciclos de vida diferentes.

| Problema | Implementação a avaliar |
| --- | --- |
| A aplicação precisa de uma implementação padrão | Injete pelo construtor. Deixe o contêiner resolver classes concretas que ele consegue construir. Para uma interface, registre o binding no `register()` de um service provider e siga a convenção de registro de providers da versão do projeto. |
| Dois consumidores precisam de implementações fixas diferentes | Use um binding contextual como `when()->needs()->give()`. Se a escolha variar por pedido, locatário ou dado de negócio, use um seletor explícito no caso de uso. Um binding por classe consumidora resolve uma decisão diferente. |
| Uma instância precisa ser compartilhada | Escolha entre `bind`, `scoped` e `singleton` de acordo com a vida útil. Use `scoped` para uma instância por ciclo de requisição ou job. Em Octane e workers persistentes, evite capturar dados da requisição, do usuário ou do job em singletons. |
| A aplicação precisa traduzir uma API externa | Use Adapter com um contrato do consumidor e injete o SDK ou cliente HTTP. Traduza as falhas conhecidas e teste a tradução com o cliente simulado. Use middleware quando o comportamento pertencer ao pipeline HTTP. |
| O domínio precisa de operações de persistência próprias | Aproveite Eloquent e query scopes para consultas que seguem o modelo existente. Crie Repository quando houver uma fronteira de domínio que esconda operações de persistência relevantes. Delimite no caso de uso as gravações que precisam compartilhar a mesma transação. |

**Exemplo.** Um job e um controller podem receber o mesmo `CotadorDeFrete` pelo construtor. Se a transportadora depende dos dados de cada pedido, injete um seletor que receba o pedido e devolva a estratégia. Registre adaptadores no provider e teste a resolução pelo contêiner. Em worker persistente, execute dois jobs consecutivos com dados diferentes quando a mudança introduzir estado compartilhado.

## Referências

- [Laravel, contêiner de serviços e bindings](https://laravel.com/docs/12.x/container)
- [Laravel, service providers](https://laravel.com/docs/12.x/providers)
- [Laravel, ciclo de vida no Octane](https://laravel.com/docs/12.x/octane)
- [Laravel, transações de banco de dados](https://laravel.com/docs/12.x/database#database-transactions)
