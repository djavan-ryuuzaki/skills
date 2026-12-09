---
name: engenharia-software-arquitetura
description: Descreve ou projeta arquitetura de software, compara alternativas e registra decisões em ADRs. Use para analisar impacto arquitetural, fronteiras, responsabilidades, integrações, dados, implantação ou atributos de qualidade.
---

# Projetar e registrar arquitetura

1. Determine se o pedido é para levantar a arquitetura atual, propor uma futura ou analisar a transição. Em sistemas existentes, siga os fluxos e as configurações relevantes desde os pontos de entrada até as dependências e implantação. Identifique como observação de código, configuração ou execução cada afirmação que afete a decisão.
2. Descubra os requisitos que direcionam a arquitetura. Mapeie fronteiras, responsáveis pelos dados e invariantes. Identifique onde há transações, chamadas remotas, recuperação após falhas e dependências entre equipes ou sistemas quando isso afetar o fluxo analisado.
3. Compare alternativas viáveis com os mesmos critérios. Inclua a evolução da arquitetura atual quando ela puder satisfazer o objetivo. Compare custo de mudança, compatibilidade, operação, reversibilidade e verificabilidade conforme o caso. Quando faltar evidência para decidir, proponha o menor experimento que possa resolver a dúvida.
4. Registre em ADR uma escolha que precise de histórico, com contexto, decisão ou proposta, alternativas, consequências e condição para reavaliar. Preserve ADRs anteriores e vincule a decisão substituta quando o projeto mantiver esse histórico.
5. Quando houver transição relevante, explicite etapas, consumidor afetado, compatibilidade, checagem de implantação e recuperação em caso de falha. Indique se os passos são de proposta ou se foram executados e observados.

Use os [modelos de visão e ADR](references/visao-e-adr.md) para redigir os artefatos e dimensionar seus detalhes.
