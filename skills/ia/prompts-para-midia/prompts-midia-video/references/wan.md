# Wan

Confirme o modelo e o endpoint. Wan2.2 local, Wan 2.6, Wan 2.7 e Wan 3.0 no Model Studio têm combinações distintas de referências, controles de planos e áudio.

| Destino | Estrutura do texto e controles |
| --- | --- |
| Wan2.2 local | Em T2V, descreva sujeito, ação e ambiente. Em I2V, foque no movimento que parte da imagem recebida e em como a câmera muda, se solicitado. O repositório fornece expansão opcional. Preserve os requisitos e examine o texto expandido se a interface o expuser. |
| Wan 2.6 Model Studio | Para múltiplos planos em T2V, o guia documenta `shot_type: "multi"` e `prompt_extend: true`. Verifique controles de áudio e referências no endpoint da tarefa. |
| Wan 2.7 Model Studio | Em T2V, indique número, intervalo e conteúdo de cada plano no próprio prompt. O guia indica `Generate single shot.` quando for necessário pedir um plano contínuo. Em R2V, combine referências pelo identificador documentado. |
| Wan 3.0 Model Studio | Em múltiplos planos, use descrição global e blocos como `Shot 1 [0-3s]`. Na modalidade de referência, atribua o papel de `Image N`, `Video N` e `Audio N`. A API separa o modo de quadros inicial ou final do modo de referências multimodais. Escolha o modo compatível com os anexos. |

Na notação inglesa de referências do Model Studio, `Image 1` e `Video 1` são contados separadamente na ordem de envio por tipo. Em Wan 3.0, a mesma regra se aplica a `Audio N`. Indique o atributo que cada entrada fornece, como aparência, movimento, ambiente ou som. Para I2V com quadros inicial e final, descreva a trajetória que liga os dois e use as entradas próprias para os quadros.

Use durações coerentes com os intervalos dos planos. Associe cada fala ao personagem e mantenha seu texto literal. Se o briefing exigir ausência de diálogo ou música de fundo, o guia Wan em inglês documenta `No dialogue.` e `No background music.` para os fluxos de referência descritos. Verifique opções como `negative_prompt` e áudio pelo endpoint escolhido.

**Exemplo para R2V em inglês.** A primeira imagem fornece a caixa e a segunda fornece a mesa.

```text
The box from Image 1 rests on the table from Image 2. A hand slides the box to the center of the table. No dialogue. No background music.
```

- [Repositório Wan2.2 local](https://github.com/Wan-Video/Wan2.2)
- [Guia de prompts Wan 2.6 e 2.7](https://help.aliyun.com/en/model-studio/text-to-video-prompt)
- [R2V Wan 2.7 e o contrato de anexos](https://www.alibabacloud.com/help/en/model-studio/wan-video-to-video-api-reference)
- [Guia de prompts Wan 3.0](https://www.alibabacloud.com/help/en/model-studio/wan3-video-generation-prompt-guide)
- [API de vídeo Wan 3.0](https://www.alibabacloud.com/help/en/model-studio/wan3-video-generation-api-reference/)
