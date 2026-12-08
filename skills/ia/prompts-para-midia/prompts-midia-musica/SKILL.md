---
name: prompts-midia-musica
description: Estrutura prompts para Stable Audio 3 e YuE2 a partir de briefings de áudio e música. Use para separar descrição musical, letra literal, áudio ou partitura de referência e controles como duração ou intensidade de edição.
---

# Construir prompts de música e áudio

Parta do material fornecido pelo usuário. Estruture gênero, instrumentos, tempo, voz e forma musical quando constarem do briefing. Preserve a letra recebida e suas repetições e quebras de linha. Se a letra ou outra decisão criativa estiver pendente, indique o campo a preencher quando aquela entrada for necessária.

## Selecionar o formato

- [Stable Audio 3](references/stable-audio-3.md) para descrição de instrumental, sons ou edição com áudio de entrada, com controles separados.
- [YuE2](references/yue2.md) para letra e descrição musical em campos distintos e condicionamento por partitura em workflows compatíveis.

## Montar a entrada

1. Identifique a versão, a interface e a tarefa. Diferencie geração instrumental, canção com letra, efeito sonoro, edição de áudio e geração condicionada por partitura. Se o modelo escolhido não aceitar uma entrada essencial, aponte a limitação ou adapte para outro modelo por solicitação do usuário.
2. Separe a descrição e o conteúdo literal antes de serializar. Use a descrição para os atributos sonoros fornecidos e a progressão temporal quando definida. Envie a letra somente no campo destinado a ela, com as marcações de seção reconhecidas pelo workflow. Envie partitura, áudio e demais referências como entradas próprias.
3. Distinga tempo musical de duração. BPM descreve pulsação. Duração em segundos controla comprimento quando há campo próprio. Se houver uma exigência de tempo exato, identifique qual controle a interface oferece e qual parte precisa ser medida no áudio gerado.
4. Entregue os campos para colar ou um objeto no formato documentado quando solicitado. Liste anexos e parâmetros separados. Se houver uma amostra gerada para ajuste, corrija primeiro a instrução que afeta o problema observado, mantendo o restante do briefing.
