# Modelos de requisitos

## Especificação enxuta

| Campo | O que registrar |
| --- | --- |
| Objetivo | O resultado para o ator ou negócio e como reconhecer sucesso. |
| Escopo | Atores, fronteiras e as exclusões que afetam a interpretação. |
| Origem e estado | Fonte, revisão, quem decide e se o requisito está confirmado, proposto ou pendente. |
| Requisito ou regra | Gatilho, pré-condição, comportamento esperado e efeitos. Use vocabulário observável. |
| Critério de aceitação | Entrada ou contexto concreto, ação e resultado. Inclua os limites que podem mudar o comportamento. |
| Questão aberta | Qual decisão falta, quem pode tomar e o que muda conforme a resposta. |

## Exemplo de regra e critérios

**`RN-01` · Limite de vagas.** Uma turma comporta no máximo o número de inscrições definido na sua capacidade. Uma solicitação recusada por lotação deixa o total de inscrições igual ao estado anterior.

| Cenário | Dado | Quando | Então |
| --- | --- | --- | --- |
| `CA-01` · Inscrição disponível | Uma turma existente com uma vaga e pessoa apta. | A pessoa envia uma solicitação válida. | A inscrição é criada e identificada. O total aumenta em um. |
| `CA-02` · Turma lotada | Uma turma existente sem vagas. | A pessoa envia uma solicitação válida. | A solicitação é recusada por lotação e nenhuma inscrição é adicionada. |
| `CA-03` · Última vaga concorrente | Uma turma com uma vaga e duas pessoas aptas. | As duas enviam solicitações em paralelo. | Uma solicitação cria a inscrição, a outra é recusada por lotação e o total aumenta em um. |

Vincule a regra aos critérios (`RN-01` → `CA-01`, `CA-02`, `CA-03`). No repositório, acrescente links para o contrato e para os testes executados quando existirem. Para requisitos de qualidade, explicite população de requests ou operações, ambiente, carga e maneira de medir antes de declarar uma meta como atendida.

- [IREB, qualidade de requisitos e produtos de trabalho](https://hub.ireb.org/media/pages/resources/cpre-foundation-level-syllabus/9c084b1cfd-1787039954/cpre_foundationlevel_syllabus_en_v.3.3.0.pdf#page=29)
- [Cucumber, estrutura Dado, Quando, Então](https://cucumber.io/docs/gherkin/reference/)
