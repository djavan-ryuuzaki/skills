# Exemplo integrado de análise e engenharia

Neste caso fictício, uma pessoa pode inscrever-se em uma turma com vagas. A turma nunca pode ultrapassar a capacidade. A API é a entrada do fluxo. A política para uma segunda inscrição da mesma pessoa ainda precisa ser definida.

## Conjunto mínimo de artefatos

| Artefato | Parte preenchida para o exemplo |
| --- | --- |
| Escopo | Inscrever uma pessoa em uma turma. Cancelamento e lista de espera ficam fora deste recorte. |
| Requisito `RF-01` | Quando uma turma existente tem vaga, uma solicitação válida cria uma inscrição e devolve seu identificador. |
| Regra `RN-01` | Uma turma lotada rejeita a solicitação sem criar inscrição. O limite vale também quando duas pessoas pedem a última vaga ao mesmo tempo. |
| Decisão `ADR-001`, proposta | Reservar a vaga e gravar a inscrição na mesma transação. Considerar alternativas para garantir a capacidade sob concorrência. |
| Contrato | `POST /turmas/{turmaId}/inscricoes` responde `201` quando cria e `409` com tipo `urn:problema:turma-lotada` quando a capacidade impede a inscrição. |
| Diagrama de sequência | Mostra pessoa, API e banco de dados. Uma alternativa mostra a criação. A outra mostra a recusa por falta de vaga. |
| Verificação | Teste de integração dispara duas solicitações válidas de pessoas diferentes com uma vaga livre. Deve haver um `201`, um `409` e uma única inscrição adicional persistida. |
| Guia de integração | Mostra como enviar a solicitação e como tratar `409` como resultado esperado quando a turma está cheia. |

## Revisão cruzada

- A regra de lotação aparece no requisito, no contrato, no ramo do diagrama e na verificação. Se o status ou o tipo do problema mudar, atualize os consumidores e os artefatos afetados.
- A política de repetição por uma mesma pessoa permanece aberta. Uma chamada repetida após timeout exige uma decisão de contrato antes de documentar reenvios automáticos como seguros.
- Se o projeto ainda estiver em análise, apresente o diagrama como proposta. Depois de implementar, valide o estado persistido no teste e confirme se a documentação reflete a resposta e os efeitos reais.
