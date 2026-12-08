---
name: padroes-projeto-php
description: Seleciona e implementa padrões de projeto idiomáticos em PHP usando closures, interfaces, enums, composição e injeção por construtor. Use para planejar ou refatorar políticas, adaptadores, fábricas e transições de estado em PHP, inclusive em projetos legados ou sem framework.
---

# Padrões de projeto em PHP

Confira a restrição `require.php` no `composer.json`, `config.platform.php` quando definido e a versão em execução nos ambientes alvo. A versão emulada pelo Composer e a versão instalada podem diferir. Verifique também os pontos de entrada e o autoload antes de mudar a composição.

| Problema | Implementação a avaliar |
| --- | --- |
| Uma política muda por operação ou configuração | Use funções ou closures para Strategy quando houver uma única operação. Se a estratégia precisar ser armazenada em uma propriedade tipada, use `Closure`, pois `callable` é aceito em parâmetros e retornos, mas não como tipo de propriedade. Use uma interface quando houver várias operações relacionadas ou quando o consumidor precisar de um contrato nomeado. |
| Uma integração expõe vocabulário ou falhas próprias | Use Adapter com métodos que expressem as operações do consumidor. Traduza dados e exceções conhecidas na fronteira e preserve a causa ao lançar uma exceção de domínio. Preserve nomes de parâmetros públicos em APIs cujos consumidores usam argumentos nomeados. |
| Construção exige configuração, validação ou dependências | Use um construtor ou uma fábrica nomeada para cada forma de criação com significado próprio. Monte objetos com dependências no ponto de entrada ou no contêiner adotado. Considere Builder quando a montagem realmente for incremental ou combinar muitas opções independentes. |
| Variantes e transições são conhecidas | A partir do PHP 8.1, considere `enum` com `match`. Se o valor for persistido, mantenha estável o valor das variantes de um enum com valor associado. Trate valores externos ou legados na leitura. Em versões anteriores, use constantes com validação centralizada ou os tipos já usados pelo projeto. |
| Uma operação precisa de cache, medição ou outra etapa transversal | Use um wrapper que implemente a mesma interface para compor Decorators. Use o middleware existente quando o comportamento pertencer ao pipeline HTTP. Teste a ordem das camadas quando ela alterar o resultado. |

Compare a solução direta com a abstração proposta. Nomeie quem escolhe a estratégia, quem cria a dependência e quais contratos a mudança deve preservar. Use os [exemplos executáveis](references/exemplos.md) ao precisar de um ponto de partida para Strategy com closures ou transições com `enum`.

Em implementação, confirme a sintaxe com a versão alvo, execute os testes do projeto e confira as regras de análise estática já adotadas. Teste o erro ou a transição que motivou o padrão.

## Referências

- [Manual do PHP, callables](https://www.php.net/manual/en/language.types.callable.php)
- [Manual do PHP, interfaces de objetos](https://www.php.net/manual/en/language.oop5.interfaces.php)
- [Manual do PHP, enums](https://www.php.net/manual/en/language.enumerations.overview.php)
- [Manual do PHP, expressão `match`](https://www.php.net/manual/en/control-structures.match.php)
- [Composer, requisitos reais de plataforma](https://getcomposer.org/doc/03-cli.md#check-platform-reqs)
