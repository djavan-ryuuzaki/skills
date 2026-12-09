---
name: engenharia-software-diagramas
description: Escolhe, cria e revisa diagramas de engenharia de software. Use para representar contexto C4, contêineres, fluxos, sequências, entidades e relacionamentos, estados ou implantação em Mermaid ou no formato usado pelo projeto.
---

# Modelar diagramas de software

1. Identifique a pergunta, o público e a situação observada ou proposta. Defina a granularidade e o cenário. Use nomes que correspondam ao domínio e aos artefatos do projeto.
2. Escolha a vista. Use contexto para atores e sistemas externos, contêineres C4 para aplicações e armazenamentos, sequência para chamadas em ordem, fluxo para passos e bifurcações, ER para entidades e cardinalidade, estados para transições válidas e implantação para mapear unidades a ambientes e infraestrutura. Acrescente outra vista quando uma segunda pergunta exigir outra granularidade.
3. Escreva relações com direção e significado. Indique nos pontos relevantes o verbo da relação, protocolo, condição, multiplicidade ou unidade. Em vistas de sequência, mostre os ramos de erro e efeitos persistidos que mudam o comportamento do caso. Marque hipóteses e pontos ainda desconhecidos na legenda ou no texto adjacente.
4. Use o formato e o destino solicitados e as ferramentas existentes. Mermaid em Markdown facilita a revisão no repositório quando o destino o suporta. Preserve a fonte textual se também exportar imagem. Valide a sintaxe e renderize no destino ou em ferramenta compatível. Confira setas, labels e legibilidade, além da coerência com o sistema.

Abra os [modelos Mermaid](references/mermaid.md) para montar a vista escolhida. Os exemplos de contexto seguem o nível de abstração do C4 com sintaxe `flowchart`.
