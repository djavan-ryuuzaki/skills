---
name: engenharia-software
description: Conduz análise e engenharia de software para uma ideia, mudança ou sistema existente e escolhe os artefatos proporcionais ao trabalho. Use para transformar um briefing em entregas coerentes de requisitos, arquitetura, diagramas, contratos, documentação e critérios de verificação.
---

# Conduzir análise e engenharia de software

1. Identifique a decisão ou entrega, seu público, o escopo e o estado atual. Num sistema existente, siga um fluxo pelo ponto de entrada, regras, dados, integrações e testes relevantes. Registre a revisão ou fonte que sustenta o comportamento descrito. Para um produto novo, use o briefing e registre separadamente o que está definido, as hipóteses e as decisões em aberto.
2. Escolha os artefatos que resolvem dúvidas ou permitem revisar a entrega. Respeite o formato e o destino pedidos e as convenções do projeto. Use Markdown e Mermaid como opção de trabalho em repositórios que suportam esse formato. Preserve a fonte editável se também houver exportação.

| Pergunta que precisa de resposta | Artefato útil |
| --- | --- |
| Quem precisa do quê, por qual motivo, e quando estará atendido? | Escopo, requisitos e critérios de aceitação vinculados às fontes. |
| Quais responsabilidades, dados ou integrações mudam? | Visão de arquitetura e análise de impacto. Registre em ADR as decisões relevantes que merecem histórico. |
| Como visualizar a estrutura, uma interação ou um ciclo de vida? | Diagrama com a vista correspondente e o cenário identificado. |
| O que um consumidor pode enviar, receber ou assumir? | Contrato versionável para API, evento, arquivo ou dados compartilhados, com exemplos. |
| Como alguém usa, integra ou opera o sistema? | Guia de tarefa, referência técnica, explicação ou runbook para o público. |
| Que evidência demonstrará que a mudança funcionou? | Cenários de aceitação, verificações de contrato ou integração e rastreabilidade proporcional ao risco. |

3. Produza o artefato pedido. Quando uma dependência estiver em aberto, registre a hipótese e seu impacto. Em projetos maiores, vincule cada requisito decisivo ao cenário e ao contrato, decisão ou documento que o concretiza. Em trabalhos pequenos, links ou uma tabela curta bastam.
4. Revise as fronteiras entre os artefatos. Compare nomes, cardinalidade, estados, retornos, unidades e condições de sucesso e falha. Renderize diagramas e valide contratos na ferramenta do destino quando possível. Informe as verificações executadas e as decisões que continuam abertas.

Consulte o [exemplo integrado de inscrição em uma turma](references/exemplo-integrado.md) para um modelo enxuto de rastreabilidade e revisão cruzada.
