---
name: padroes-projeto-php-symfony
description: Aplica padrões de projeto em PHP com Symfony usando autowiring, aliases, serviços com tags, decoração e Messenger. Use ao projetar ou refatorar serviços, coleções de estratégias, adaptadores, decorators e handlers em projetos Symfony.
---

# Padrões de projeto em Symfony

Confira as versões dos componentes `symfony/*` em `composer.lock` e onde o projeto define serviços. Identifique a convenção local de YAML, configuração PHP ou atributos e confirme a disponibilidade dos recursos na versão alvo. Verifique se os serviços são usados em HTTP, comandos ou workers.

| Problema | Implementação a avaliar |
| --- | --- |
| Um serviço depende de uma interface | Injete pelo construtor e configure um alias para a implementação padrão quando necessário. Para consumidores com dependências fixas diferentes, configure o argumento explicitamente ou use um alias de autowiring nomeado compatível com a versão. |
| Vários plugins implementam a mesma operação | Use serviços com uma tag e injete um iterável de estratégias quando novos serviços precisarem aderir ao conjunto. Defina como selecionar a chave, o que fazer com chaves duplicadas e se a ordem faz parte do contrato. Para uma lista curta e fixa, compare com a composição explícita. |
| Um serviço precisa de cache, medição ou outra etapa transversal | Use decoração de serviço para envolver o original. Injete o serviço interno no decorator e preserve o contrato público. Quando houver várias camadas, use prioridade explícita se a ordem importar e verifique a cadeia efetiva. |
| Mensagens desacoplam quem dispara e quem executa | Use o Messenger quando houver necessidade de roteamento, filas ou um pipeline de mensagens. Para handlers assíncronos, trate possível reentrega quando produzirem efeitos e evite manter estado de uma mensagem em instâncias reaproveitadas. |

**Exemplo.** Se novos exportadores podem chegar por módulos, injete os serviços com uma mesma tag em um seletor de formato. Valide o formato e selecione pelo contrato do exportador. Use aliases para as escolhas fixas do contêiner. Em implementação, use `debug:container` e `lint:container` quando disponíveis para checar a composição e teste a seleção pelo ponto de entrada da aplicação.

## Referências

- [Symfony, autowiring e aliases](https://symfony.com/doc/current/service_container/autowiring.html)
- [Symfony, tags de serviços](https://symfony.com/doc/current/service_container/tags.html)
- [Symfony, decoração de serviços](https://symfony.com/doc/current/service_container/decoration.html)
- [Symfony, Messenger e processamento de mensagens](https://symfony.com/doc/current/messenger.html)
