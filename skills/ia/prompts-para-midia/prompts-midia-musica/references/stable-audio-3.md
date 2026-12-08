# Stable Audio 3

Identifique a variante e o destino, como checkpoint local, interface hospedada ou API. Use uma descrição do áudio que deve ser gerado e os controles próprios do modo. O guia prioriza instrumentais e sons. Para uma letra inteligível que deve ser cantada literalmente, sinalize que a modalidade do Stable Audio 3 não fornece um campo de letra com esse contrato.

| Modo | Estrutura do prompt |
| --- | --- |
| Instrumental | Comece pelo gênero ou tipo de peça informado. Nomeie instrumentos e elementos rítmicos. Inclua BPM, forma e mudanças de arranjo quando o briefing definir. Use `instrumental` quando o pedido exigir ausência de canto e confira o resultado se isso for indispensável. |
| Efeito ou textura | Descreva fonte → ação sonora → evolução ou decaimento. Escolha o tempo de geração no campo de duração, se disponível. |
| Áudio para áudio | Descreva a transformação pretendida. Envie a origem como áudio inicial. Ajuste `init_noise_level` quando o workflow oferecer esse controle e o briefing indicar quanto do original deve permanecer. |
| Inpainting ou continuação | Descreva o som ou a transição na região a gerar. Passe o áudio e o intervalo de máscara por parâmetros próprios. Para extensão, alinhe o início da região ao fim do áudio original. |

No SDK oficial, `duration` é um parâmetro em segundos. Controles de máscara, áudio de entrada e seed pertencem à execução. Mantenha BPM no prompt quando for parte da descrição e confira o andamento efetivo se houver exigência de precisão. Para comparar redações, preserve referência, duração e outros ajustes quando possível.

**Exemplo.** Briefing de uma passagem instrumental de 20 segundos a 90 BPM, com piano seguido de contrabaixo.

```text
Instrumental piano and upright bass at 90 BPM. The piano begins alone, then the upright bass joins.
```

Use a duração de 20 segundos no campo da interface que controla o comprimento.

- [Guia oficial de prompts e sinais de controle](https://github.com/Stability-AI/stable-audio-3/blob/main/docs/guides/prompting.md)
- [Guia da Stability AI para produção e edição](https://kb.stability.ai/knowledge-base/stable-audio-3-prompt-guide)
- [Exemplos oficiais de inferência](https://github.com/Stability-AI/stable-audio-3/blob/main/docs/workflows/inference.md)
