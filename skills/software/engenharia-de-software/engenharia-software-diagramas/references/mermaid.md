# Modelos de diagramas em Mermaid

Os exemplos representam uma proposta de sistema de inscrições. Em um sistema real, indique a revisão analisada ou marque o diagrama como proposta.

## Contexto · quem usa o sistema

```mermaid
flowchart LR
    Pessoa["Pessoa participante"] -->|Solicita inscrição| Sistema["Sistema de inscrições"]
```

Para uma vista de contêineres, desenhe dentro da fronteira do sistema as aplicações e os armazenamentos pertinentes. Em C4, contêiner representa uma aplicação ou armazenamento, como uma API ou banco de dados. Use vista de implantação separada quando precisar mostrar em quais ambientes e unidades de execução eles rodam.

## Sequência · quem faz cada passo

```mermaid
sequenceDiagram
    actor P as Pessoa participante
    participant A as API de inscrições
    participant D as Banco de dados
    P->>A: Solicita inscrição na turma
    A->>D: Tenta reservar vaga e gravar inscrição em transação
    alt Vaga reservada e inscrição salva
        D-->>A: Identificador da inscrição
        A-->>P: 201 Inscrição criada
    else Capacidade atingida
        D-->>A: Nenhuma inscrição gravada
        A-->>P: 409 Turma lotada
    end
```

## Dados · entidades e cardinalidade

```mermaid
erDiagram
    TURMA ||--o{ INSCRICAO : possui
    TURMA {
        string id PK
        int capacidade
    }
    INSCRICAO {
        string id PK
        string turmaId FK
        string participanteId
    }
```

`o{` indica zero ou mais. A regra de capacidade depende do valor de `TURMA.capacidade`. Registre a regra junto ao diagrama, pois a cardinalidade sozinha informa apenas que uma turma pode ter várias inscrições.

## Estados · como uma solicitação termina

```mermaid
stateDiagram-v2
    [*] --> Recebida
    Recebida --> Aceita: inscrição criada
    Recebida --> Recusada: capacidade atingida
    Aceita --> [*]
    Recusada --> [*]
```

Aqui os estados descrevem a solicitação no cenário de capacidade. Em um sistema real, indique se são estados persistidos ou uma vista conceitual da execução.

- [C4, seleção de vistas](https://c4model.com/diagrams)
- [Mermaid, sintaxe de sequência](https://mermaid.js.org/syntax/sequenceDiagram.html)
- [Mermaid, relacionamentos entre entidades](https://mermaid.js.org/syntax/entityRelationshipDiagram.html)
- [Mermaid, estados](https://mermaid.js.org/syntax/stateDiagram.html)
- [GitHub, diagramas Mermaid em Markdown](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)
