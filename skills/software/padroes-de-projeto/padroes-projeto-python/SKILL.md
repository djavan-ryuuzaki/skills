---
name: padroes-projeto-python
description: Seleciona e aplica padrões de projeto idiomáticos em Python usando funções, protocolos, composição, dispatch por tipo e gerenciadores de contexto. Use ao projetar ou refatorar políticas, adaptadores, plugins ou componentes com ciclo de vida.
---

# Padrões de projeto em Python

Confira a versão mínima no `pyproject.toml` ou na configuração de execução, o uso de type checking e a convenção do projeto para dependências. Distinga bibliotecas síncronas de APIs assíncronas antes de desenhar o contrato.

| Problema | Implementação a avaliar |
| --- | --- |
| O algoritmo varia por configuração ou chamada | Passe um `Callable` ou use um dicionário de funções para Strategy. Considere `Protocol` quando o consumidor depender de várias operações do mesmo colaborador. Use uma classe abstrata se houver um requisito nominal ou comportamento compartilhado com invariantes. |
| A operação varia conforme o tipo do dado | Use `functools.singledispatch` quando a extensão deva ser por tipo do primeiro argumento. Se a escolha for por valor, chave de configuração ou estado do domínio, use uma condição ou registro por chave. |
| A aplicação integra um SDK ou serviço externo | Use uma função ou objeto que adapte dados e exceções à interface do consumidor. Modele o `Protocol` na borda que usa o colaborador e preserve as convenções de erros e de `async` do projeto. |
| Um wrapper adiciona comportamento transversal | Use decorador de função ou composição de objetos. Use `functools.wraps` para preservar metadados e implemente o wrapper como assíncrono quando precisar aguardar a operação. |
| Uma operação adquire e libera recursos | Use `with`/`async with` e `contextlib` para manter aquisição e liberação no mesmo contrato. Use `ExitStack` ou `AsyncExitStack` quando a quantidade de recursos for decidida em runtime. |

**Exemplo.** Para exportar CSV e JSON, um mapa `formato → função` atende a dois formatos internos com a mesma assinatura. Se um destino assíncrono passar a gerenciar uma conexão, modele o ciclo de vida na borda proprietária e estabilize quando o exportador deve receber o destino aberto. Teste formato desconhecido e liberação após falha.

Registre como são selecionadas as estratégias e quem fecha os recursos. Em implementação, teste o contrato síncrono ou assíncrono que os chamadores já usam e aproveite o type checker existente quando houver.

## Referências

- [Python, `functools`](https://docs.python.org/3/library/functools.html)
- [Python, `typing.Protocol`](https://docs.python.org/3/library/typing.html#typing.Protocol)
- [Python, `contextlib`](https://docs.python.org/3/library/contextlib.html)
