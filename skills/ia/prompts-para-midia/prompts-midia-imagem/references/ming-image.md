# Ming Image

Identifique a tarefa antes de escrever. `Ming-Image-0.2-Design` gera uma composição a partir do texto. `Ming-Image-0.2-Design-Layer` decompõe uma imagem fornecida. As variantes 0.1 também existem. Verifique a disponibilidade do modo antes de usar formatos específicos da 0.2.

## Design · texto para imagem

Use prosa para uma cena simples. Quando o briefing fixa uma composição estruturada, o repositório recomenda JSON no estilo Figma como **texto do prompt**, com `canvas_settings` para informações globais e `layers` do fundo para a frente. Use `description`, `coordinates`, `hierarchy_and_relation` e `color_specs` para registrar o layout, os vínculos e as cores fornecidos. Coordenadas de geração usam centro e dimensões normalizados quando o layout as define. Mantenha o `aspect_ratio` coerente com largura e altura na interface.

Associe cada texto visível a uma camada uma única vez e coloque o literal entre aspas dentro da descrição. Use escape de aspas quando entregar JSON. Se o briefing só especifica regiões relativas, descreva a relação e deixe coordenadas em aberto. Se usar o reescritor do fornecedor, confira se ele introduziu cores, textos ou outros elementos que não estavam aprovados.

**Exemplo estruturado.** Briefing quadrado com o título centralizado na região superior e sem especificação adicional de estilo.

```json
{
  "canvas_settings": { "aspect_ratio": "1:1" },
  "layers": [
    {
      "description": "Render the exact heading \"Inscrições abertas\".",
      "hierarchy_and_relation": "Heading centered horizontally in the upper region."
    }
  ]
}
```

## Design-Layer · decomposição

Envie a imagem achatada como entrada e descreva as camadas a extrair. Para o modo de caixas da 0.2, use `xyxy` com inteiros normalizados de `0` a `999`, ordene da frente para o fundo e liste o fundo restante por último. Preserve as caixas e a ordem fornecidas. O modo de caixas recebe essa instrução diretamente, sem reescrita. Use o arquivo oficial de exemplo correspondente quando o workflow exigir a lista de camadas completa.

- [Repositório oficial, tarefas, reescrita e decomposição](https://github.com/inclusionAI/Ming-Image)
- [Exemplo oficial do formato de geração em JSON](https://github.com/inclusionAI/Ming-Image/blob/main/assets/t2i_four_seasons_cabin_prompt.json)
- [Cartão do modelo Design 0.2](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design)
