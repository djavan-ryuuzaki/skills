# Qwen-Image-2.1

Use esta ficha para a família de imagem 2.1. Identifique se o destino é o checkpoint aberto, o Model Studio (`qwen-image-2.1-pro`, por exemplo) ou um workflow intermediário. A disponibilidade de controles varia entre eles.

| Modo | Ordem do texto |
| --- | --- |
| Texto para imagem | Composição ou assunto principal → relações espaciais → detalhes solicitados → literais no elemento correspondente. Use aspas duplas para texto visível. |
| Transparência | Peça uma imagem RGBA com canal alfa e descreva o objeto a preservar. No checkpoint aberto, o formato recomendado começa com `This is an RGBA image with transparency.`. Verifique se o workflow entrega arquivo com alfa. |
| Edição com uma imagem | Indique a alteração, seu alvo e o conteúdo que deve permanecer. Associe a base ao anexo real. |
| Composição com várias imagens | Identifique a imagem-base e o atributo a trazer de cada referência. O reescritor oficial de edição usa `<image1>`, `<image2>` e assim por diante para múltiplas imagens. Confirme a notação e a ordem no workflow utilizado. |

O JSON retornado pelo reescritor é uma estrutura intermediária. Encaminhe ao gerador o texto resultante e mapeie as recomendações de proporção aos controles que o destino aceitar. O Model Studio documenta que a série 2.1 não recebe `negative_prompt`. Formule restrições visuais no próprio texto nesse destino e só indique um campo negativo quando outro workflow o documentar.

**Exemplo no formato do reescritor de edição com múltiplas imagens.** A primeira imagem é a base e a segunda contém a etiqueta.

```text
Use <image1> as the base. Replace only the label on the box with the label from <image2>. The label must read "Amostra 03". Preserve the box, its position, and the rest of the frame.
```

- [Checkpoint e exemplos oficiais](https://huggingface.co/Qwen/Qwen-Image-2.1)
- [Reescritor oficial e modos](https://github.com/QwenLM/Qwen-Image-2.1/tree/main/prompt_rewrite)
- [Sintaxe do reescritor para edição](https://github.com/QwenLM/Qwen-Image-2.1/blob/main/prompt_rewrite/prompts/system_prompt_edit.txt)
- [Campos do Model Studio](https://help.aliyun.com/en/model-studio/qwen-image-generation-and-editing-api-reference)
