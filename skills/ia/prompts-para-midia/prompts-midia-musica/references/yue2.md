# YuE2

Identifique a versão e o modo de geração. Esta ficha segue o projeto oficial YuE2 do M·A·P. Confirme o mapeamento de campos para ComfyUI, SDK ou outro intermediário.

| Entrada | O que enviar |
| --- | --- |
| `style` | Descrição dos atributos definidos no briefing. Use idioma, gênero, instrumentação, característica vocal e BPM quando fornecidos. |
| `lyrics` | Letra literal em linhas, com tags de seção documentadas, como `[Verse]` e `[Chorus]`, quando houver seções correspondentes. Preserve acentos, grafia e repetições. Mantenha as instruções de arranjo fora da letra. |
| Partitura ABC | Envie a partitura fornecida pela entrada de condicionamento documentada pelo workflow. Verifique a compatibilidade da partitura e do modo de planejamento. A métrica, o tempo e as durações de nota condicionam a geração. Confirme os tempos no áudio quando forem requisitos. |

Para instrumental, o runtime oficial aceita `lyrics` vazia. O workflow instrumental do projeto também orienta mover a melodia para a parte `Ins` quando houver partitura. Confira se o resultado está livre de voz quando isso for requisito. Para edição, defina a mudança pedida e forneça os artefatos de origem pelo workflow correspondente.

**Exemplo de campos.** A primeira linha é descritiva e o restante é o texto exato a cantar.

```json
{
  "style": "Brazilian Portuguese, piano and voice, 90 BPM",
  "lyrics": "[Verse]\nA janela se abriu\nA rua ficou clara"
}
```

O JSON mostra os dois campos relevantes para o texto. Acrescente configurações somente se o workflow exigir ou o usuário solicitar. Se a interface receber campos separados em vez de JSON, entregue a letra com quebras de linha reais.

- [Guia oficial de geração do YuE2](https://github.com/multimodal-art-projection/YuE/blob/main/docs/generation.md)
- [Exemplo oficial de entrada](https://github.com/multimodal-art-projection/YuE/blob/main/examples/song.json)
- [Workflow instrumental oficial](https://github.com/multimodal-art-projection/YuE/blob/main/skills/yue2-music/instrumental/README.md)
