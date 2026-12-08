---
name: orquestracao-agentes-verificacao
description: Projeta verificação independente de entregas de agentes e inspeções por especialistas. Use para separar implementação e revisão, preparar feedback verificável e distribuir cenários distintos de inspeção de código, requisitos ou outros artefatos.
---

# Verificar entregas de agentes

1. Fixe antes da implementação as condições de aceitação que podem ser observadas, como um teste, uma fonte primária, um cálculo ou um caso de uso. Defina quais cenários têm maior impacto e quais verificações exigem julgamento.
2. Entregue a versão exata do artefato, a base de comparação e os requisitos ao verificador em um contexto novo quando disponível. Preserve acesso às evidências brutas. Na primeira passada, deixe o verificador formar seu julgamento antes de ver a conclusão do implementador. Uma sessão separada dá independência de contexto, enquanto uma família de modelos distinta oferece diversidade de modelo.
3. Para uma checagem geral, peça ao verificador para reproduzir o comportamento decisivo e confirmar a versão testada. Quando houver riscos distintos, dê a cada especialista um cenário de detecção com material, passos e evidência esperada. Use inspeção em modo de leitura durante a coleta para que os revisores examinem o mesmo artefato.
4. Peça achados com localização, entrada ou condição de ocorrência, comportamento esperado e observado, impacto e fonte de verificação. Registre checagens impossíveis, falhas de ambiente e cenários que passaram. Se dois revisores discordarem, confronte os achados com os dados, os testes e os requisitos.
5. Consolide achados por causa e preserve cada defeito sustentado. Encaminhe ao responsável pela correção a evidência reproduzível e o critério de aceitação. Rode de novo a checagem afetada sobre a versão corrigida e repita as regressões relevantes. Declare os critérios que continuam sem confirmação.

**Exemplo.** Para uma alteração no CSV, um revisor inspeciona se consumidores antigos ainda conseguem ler a saída. Outro inspeciona campos vazios, datas e caracteres especiais usando amostras de entrada. Cada revisor registra o caso e seu resultado antes da consolidação. Um caso demonstrável segue para correção mesmo que tenha sido encontrado por um único revisor.

Na ausência de um revisor separado, execute as checagens disponíveis e informe que houve validação por evidência na mesma sessão. Uma nova leitura sem feedback externo pode ajudar a levantar hipóteses sobre o que verificar.

## Referências

- [Huang et al., autocorreção intrínseca em raciocínio](https://arxiv.org/html/2310.01798v2)
- [Panickssery et al., reconhecimento e preferência pelas próprias gerações](https://arxiv.org/html/2404.13076)
- [Porter, Votta e Basili, inspeção humana por cenários](https://www.cs.umd.edu/~basili/publications/technical/T101.pdf)
- [ChatEval, papéis distintos na avaliação de texto](https://arxiv.org/html/2308.07201)
