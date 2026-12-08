---
name: prompts-midia-video
description: Estrutura prompts de vídeo para LTX, Wan e MiniMax H3. Use para converter briefings e roteiros em entradas de texto, imagem ou referência para vídeo, com ações ordenadas, cortes, falas, som e parâmetros próprios da versão escolhida.
---

# Construir prompts de vídeo

Transcreva as decisões do briefing para a sintaxe do modelo. Preserve falas, letras e texto em cena no idioma e na grafia recebidos. Use a duração, os planos, as transições e o áudio solicitados. Se um campo de áudio estiver em aberto, indique a decisão pendente quando a interface exigir o campo ou quando o preenchimento alterar a intenção do briefing.

## Selecionar o formato

- [LTX](references/ltx.md) para prosa em ordem temporal, plano contínuo e múltiplos planos no LTX 2.5.
- [Wan](references/wan.md) para distinguir o workflow local Wan2.2 das interfaces gerenciadas Wan 2.6, 2.7 e 3.0.
- [MiniMax H3](references/minimax-h3.md) para os formatos próprios de geração audiovisual, alinhamento a quadros e referências completas.

## Montar a entrada

1. Identifique a versão, a interface e o modo de geração. Classifique cada anexo como quadro inicial ou final, referência de identidade, movimento, cena ou áudio segundo o workflow escolhido. Verifique se a combinação existe no destino. Para modelos sem ficha, confira os campos documentados antes de usar marcações próprias.
2. Organize o que se vê e ouve na ordem de reprodução. Explicite quem faz cada ação, a condição de início e o resultado esperado. Se houver câmera, cortes ou tempo definidos, associe-os à ação correspondente. Verifique a continuidade de identidade, lugar e som entre planos. Para imagem inicial, descreva a ação que se desenvolve a partir dela.
3. Separe fala, sons da cena, música de fundo e áudio de referência quando forem relevantes. Associe fala ao personagem e som ao evento correspondente. Verifique se as falas e ações cabem na duração. Use a sintaxe temporal do modelo e mantenha duração, proporção, resolução e controles de áudio no campo próprio quando a interface os expuser. Quando um corte ou sincronismo precisar cair em um quadro exato, indique o controle que o workflow oferece ou a marca que precisa ser conferida na saída.
4. Entregue o prompt primeiro, pronto para o campo escolhido. Liste anexos e controles separados. Se o mesmo roteiro for destinado a mais de um modelo, adapte a organização e os identificadores mantendo as mesmas ações, falas e decisões criativas.
