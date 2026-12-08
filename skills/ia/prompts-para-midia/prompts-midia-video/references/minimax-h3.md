# MiniMax H3

Identifique se o destino espera o prompt estruturado dos guias H3 ou se reescreve um briefing curto automaticamente. Os nomes abaixo pertencem ao **texto do prompt** documentado para H3. Use parâmetros de execução e anexos nos campos próprios da interface.

## Geração audiovisual e quadros de referência

No formato oficial para T2VA, escreva estas três seções em ordem.

| Seção | Conteúdo |
| --- | --- |
| `integrated_multimodal_description` | Ações, planos, câmera solicitada, fala e sons sincronizados. Comece com `[Shot 1]` sem timestamp. Se houver cortes, use `[Shot N] At MM:SS.mmm, ...` com tempos crescentes dentro da duração. |
| `overall_soundscape` | Ambiente e sons físicos gerais ao longo do clipe. Mantenha os eventos que precisam sincronizar com um gesto no plano correspondente. O guia usa `N/A` somente quando o briefing pede silêncio completo. |
| `non_diegetic_music` | Música destinada ao espectador, fora da cena. Use `N/A` quando o briefing definir que ela não existe. Música audível aos personagens entra na descrição integrada. |

Para I2VA, FL2VA e L2VA, consulte o [guia base](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md) para a primeira linha de alinhamento de cada modo e insira uma linha em branco antes das seções. Em I2VA, `<Picture 1>` ancora o começo. Em FL2VA, as imagens 1 e 2 ancoram o início e o fim. Em L2VA, a imagem 1 ancora o fim. Em modos com quadro final, alinhe o último plano à duração real com duas casas decimais.

## Fala e texto visível

Use a prosa em inglês do guia e preserve o idioma da fala e dos textos. Atribua identificadores estáveis `(S1)`, `(S2)` às fontes vocais e escreva a fala como `<d>[Idioma] texto literal</d>`. Verifique se o idioma está disponível no destino. Coloque em aspas duplas o texto que deve aparecer na imagem. Consulte o guia base quando precisar marcar fala atravessando um corte ou interrompida no fim do clipe.

**Exemplo T2VA.** O briefing fixa fala em inglês, som do fecho e nenhuma trilha.

```text
integrated_multimodal_description: [Shot 1] A person closes the case and the latch clicks. The person (S1) says: <d>[English] Ready.</d>

overall_soundscape: Quiet room ambience.

non_diegetic_music: N/A
```

## Referências completas de imagem, vídeo e áudio

O modo de referências completas usa, em ordem, `subject_definitions`, `summary`, `retention_analysis`, `detailed_description`, `overall_soundscape` e `non_diegetic_music`. Use o [guia de referências completas](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_ref_en.md) para mapear as entradas. Atribua labels como `<Picture N>`, `<Video N>` e `<Audio N>` de maneira consistente. Indique por referência o que deve ser usado e em que momento. Diferencie usar o sinal de áudio fornecido de usar apenas timbre ou ritmo como referência. Use o corpo `detailed_description` para a linha temporal.

- [Guia oficial H3 para geração audiovisual e quadros](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md)
- [Guia oficial H3 para referências completas](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_ref_en.md)
