# Modelos de contratos

## API HTTP · recorte OpenAPI

Este contrato fictício mostra a criação e a recusa por lotação em uma API com autenticação Bearer e base `/api`. Adapte o servidor, a autenticação e os demais erros à API real. Use a versão de OpenAPI compatível com o repositório, clientes e validadores. Em OpenAPI 3.1, os exemplos de resposta devem concordar com o esquema definido para a mídia correspondente.

```yaml
openapi: 3.1.0
info:
  title: API de inscrições
  version: 0.1.0
servers:
  - url: /api
security:
  - sessaoBearer: []
paths:
  /turmas/{turmaId}/inscricoes:
    post:
      operationId: criarInscricao
      summary: Cria uma inscrição quando a turma tem vaga
      parameters:
        - in: path
          name: turmaId
          required: true
          schema:
            type: string
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [participanteId]
              properties:
                participanteId:
                  type: string
            example:
              participanteId: pessoa-01
      responses:
        '201':
          description: Inscrição criada
          content:
            application/json:
              schema:
                type: object
                required: [id, turmaId]
                properties:
                  id:
                    type: string
                  turmaId:
                    type: string
              example:
                id: inscricao-01
                turmaId: turma-01
        '409':
          description: Turma lotada. Nenhuma inscrição é criada.
          content:
            application/problem+json:
              schema:
                type: object
                required: [type, title, status]
                properties:
                  type:
                    const: urn:problema:turma-lotada
                  title:
                    type: string
                  status:
                    const: 409
              example:
                type: urn:problema:turma-lotada
                title: Turma lotada
                status: 409
components:
  securitySchemes:
    sessaoBearer:
      type: http
      scheme: bearer
```

Neste exemplo, diferencie o problema de lotação pelo `type`. A resposta HTTP e o `status` do corpo devem concordar. A política de reenvio da mesma inscrição depende de uma decisão de contrato.

## Eventos e arquivos

| Campo | Evento | Arquivo ou conjunto de dados |
| --- | --- | --- |
| Identidade | Nome, identificador, versão e produtor. | Nome, versão, chave de linha e origem. |
| Semântica | Fato que já ocorreu ou comando que deve ser executado, momento da publicação e consumidores. | O que cada linha representa, o período coberto e a granularidade. |
| Formato | Esquema, mídias, campos, unidades e exemplo. | Codificação, delimitador ou mídia, colunas, tipos, datas, unidades e exemplo. |
| Comportamento | Ordem e duplicatas, correlação e reprocessamento quando fizerem parte do fluxo. | Cabeçalho, campos vazios, registros inválidos e compatibilidade de versões quando aplicável. |
| Verificação | Exemplo validado e teste orientado ao efeito no consumidor. | Exemplo aberto por consumidor real e conferência de colunas, unidades e valores de fronteira. |

- [OpenAPI 3.1, especificação](https://spec.openapis.org/oas/v3.1.0.html)
- [JSON Schema, guia de esquemas](https://json-schema.org/understanding-json-schema/)
- [RFC 9457, detalhes de problemas HTTP](https://www.rfc-editor.org/rfc/rfc9457)
