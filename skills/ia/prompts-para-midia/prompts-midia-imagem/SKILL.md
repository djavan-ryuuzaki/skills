---
name: prompts-midia-imagem
description: Estrutura prompts de geração e edição de imagens para Qwen-Image-2.1, Krea 2, Ming Image e outros modelos com interface documentada. Use para adaptar um briefing a um modelo, preservar texto visível, descrever edições e mapear referências e parâmetros.
---

# Construir prompts de imagem

Use o briefing e as referências como fonte das decisões criativas. Se um detalhe visual estiver em aberto, omita-o quando for opcional. Se for necessário para montar a entrada, explicite a lacuna ou ofereça um modelo preenchível. Preserve literalmente o texto que deve aparecer na imagem, incluindo idioma, acentos, pontuação e capitalização.

## Selecionar o formato

- [Qwen-Image-2.1](references/qwen-image-2-1.md) para geração, transparência, edição e composição com várias imagens.
- [Krea 2](references/krea-2.md) para geração com linguagem natural e referências aceitas pela interface escolhida.
- [Ming Image](references/ming-image.md) para geração com layout estruturado e instruções de decomposição em camadas.

## Montar a entrada

1. Identifique o modelo, a versão, a interface e o modo. Distingua gerar do zero, editar uma base, usar referências e decompor uma imagem. Para outro modelo, confira a documentação da interface e entregue uma versão portátil em prosa se o formato exato estiver em aberto.
2. Em geração, escreva primeiro o que deve aparecer e as relações essenciais de posição, quantidade ou hierarquia. Acrescente as características solicitadas. Em edição, indique a ação, o alvo e o que deve permanecer. Com várias imagens, atribua um papel a cada entrada e confira se os identificadores correspondem à ordem real dos anexos.
3. Quando houver texto visível, use o delimitador indicado na ficha, associe cada literal a um elemento e descreva sua posição se definida. Mantenha proporção, resolução, seed, força de referência e campos negativos na interface quando ela oferecer controles próprios. Use o texto para descrever o resultado visual esperado.
4. Entregue o prompt utilizável primeiro. Liste anexos na ordem de envio e indique os controles necessários separadamente, se aplicável. Se uma imagem gerada vier para revisão, compare-a com o briefing e altere a menor instrução capaz de corrigir a divergência observada.
