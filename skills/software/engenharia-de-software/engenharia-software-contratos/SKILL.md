---
name: engenharia-software-contratos
description: Especifica e revisa contratos de APIs, eventos, arquivos e dados compartilhados. Use para criar OpenAPI ou esquemas de integração, documentar entradas, saídas, erros e exemplos e analisar compatibilidade com produtores e consumidores.
---

# Projetar contratos de integração

1. Identifique produtores, consumidores, versão, fronteira e fonte de verdade. Em sistemas existentes, compare especificação, comportamento observado e testes de contrato. Trate um contrato novo como proposta e destaque discrepâncias com comportamentos em uso.
2. Especifique tipos, requisitos, significados, unidades, enumerações e exemplos. Distinga campo ausente, valor nulo e valor padrão quando mudarem o comportamento. Descreva efeitos e erros observáveis. Para operações sujeitas a retries, registre o que acontece com duplicatas, ausência de resposta e entrega fora de ordem quando forem relevantes.
3. Para HTTP, documente operação, mídia, autenticação aplicável, sucesso e condições de erro com a versão de OpenAPI adotada. Para eventos, documente esquema e semântica de publicação e consumo. Para arquivos, indique codificação, colunas, tipos, ordenação e como o leitor trata formatos legados.
4. Compare a mudança com o contrato anterior e com consumidores reais. Avalie campos obrigatórios novos, remoções, enumerações ampliadas, mudanças em códigos ou semântica e diferenças entre leitura e escrita. Planeje a transição quando consumidores precisarem migrar.
5. Valide o documento e seus exemplos na ferramenta apropriada. Compare-os com o comportamento do produtor e do consumidor quando houver implementação. Para mudanças arriscadas, inclua pelo menos um cenário que demonstre a compatibilidade ou reproduza a incompatibilidade.

Leia a [referência de modelos de API, evento e arquivo](references/modelos.md) para partir de um formato reutilizável.
