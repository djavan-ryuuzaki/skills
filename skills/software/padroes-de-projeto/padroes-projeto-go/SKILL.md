---
name: padroes-projeto-go
description: Seleciona e aplica padrões de projeto idiomáticos em Go usando funções, interfaces pequenas, structs e composição. Use ao projetar ou refatorar políticas, middleware, adaptadores e a criação de serviços ou bibliotecas Go.
---

# Padrões de projeto em Go

Confira o `go.mod`, os pontos de entrada e os limites entre pacotes. Identifique os contratos existentes de erros, valor zero, cancelamento e segurança para uso concorrente.

| Problema | Implementação a avaliar |
| --- | --- |
| Uma política ou transformação varia | Passe uma função para Strategy quando houver uma operação. Quando o consumidor precisar de um conjunto de operações substituíveis, defina uma interface pequena no pacote que a usa. Prefira tipos concretos na construção quando o consumidor puder escolher sua própria interface. |
| Um cliente externo ou outra API precisa de tradução | Use uma struct que envolve o cliente e implementa o contrato local. Receba `context.Context` como primeiro parâmetro nas operações que o usam. Preserve a cadeia de erros com `%w` quando o erro subjacente fizer parte do contrato de inspeção. |
| Um handler ganha etapas transversais | Encadeie funções que recebem e devolvem `http.Handler`, ou use o mecanismo do roteador existente. Torne a ordem explícita e confirme que o contexto da requisição chega ao handler. |
| Há muitas opções independentes de criação | Comece com um construtor e uma struct de configuração. Considere opções funcionais quando elas simplificarem a API pública e a evolução dos parâmetros sem esconder validação nem defaults. |
| Uma entidade passa por estados finitos | Modele estados com constantes de um tipo nomeado e use transições explícitas. Use composição para políticas por estado quando elas tiverem dependências ou responsabilidades distintas. |

**Exemplo.** Um serviço de frete pode aceitar um cliente com a única operação `Cotacao(ctx, pedido)`. O adaptador chama o SDK e normaliza sua falha. Se o serviço só precisar de um cálculo puro, uma função tipada já permite substituição sem criar uma interface. Teste cancelamento e o comportamento que os chamadores esperam de `errors.Is` ou `errors.As`, quando aplicável.

Se a mudança introduzir uma instância compartilhada, descreva quem a inicializa e quem a encerra. Rode `go test` para os pacotes afetados e considere `-race` em caso de mudança no compartilhamento de estado, quando suportado pelo ambiente.

## Referências

- [Effective Go, interfaces e composição](https://go.dev/doc/effective_go)
- [Go, contrato de `context.Context`](https://pkg.go.dev/context)
- [Go, composição e inspeção de erros](https://go.dev/blog/go1.13-errors)
