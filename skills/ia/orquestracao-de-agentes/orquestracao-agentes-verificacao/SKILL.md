---
name: orquestracao-agentes-verificacao
description: Projeta verificação independente de entregas e ações de agentes. Use para separar produção e revisão, validar afirmações e cálculos em fontes primárias, inspecionar documentos, dados ou código por cenário e confirmar efeitos no sistema de destino.
---

# Verificar entregas de agentes

1. Fixe condições de aceitação observáveis antes do trabalho. Para afirmações, consulte a fonte primária e confirme data e contexto. Para dados, recalcule ou reconcilie a partir dos insumos. Para ações externas, verifique o estado resultante e o identificador esperado no destino. Use rubrica com exemplos quando a qualidade depender de julgamento.
2. Entregue a versão exata do objeto revisado, a base de comparação e os requisitos ao verificador em um contexto novo quando disponível. Preserve o acesso autorizado às evidências brutas. Na primeira passada, deixe o verificador formar sua conclusão antes de ver a avaliação do produtor. Registre a independência de sessão e de modelo que houve de fato.
3. Para uma checagem geral, peça ao verificador que reproduza a evidência decisiva e confirme a versão testada. Quando houver riscos distintos, dê a cada especialista um cenário com material, passos e evidência esperada. Congele o artefato durante a coleta ou registre a revisão examinada. Para confirmar uma ação já realizada, prefira consultar o efeito a repetir a ação.
4. Peça achados com localização, entrada ou condição de ocorrência, comportamento esperado e observado, impacto e fonte de verificação. Registre checagens impossíveis, falhas de ambiente e cenários que passaram. Se dois revisores discordarem, confronte os achados com os dados, os testes e os requisitos.
5. Consolide achados por causa e preserve cada defeito sustentado. Encaminhe ao responsável pela correção a evidência reproduzível e o critério de aceitação. Rode de novo a checagem afetada sobre a versão corrigida e repita as regressões relevantes. Declare os critérios que continuam sem confirmação.

**Exemplo.** Em um relatório de inscrições, um revisor verifica se definições, datas e números têm respaldo nas fontes citadas. Outro recalcula os totais a partir das planilhas originais, com a mesma regra de deduplicação. Cada um registra evidência e lacunas antes da consolidação. Uma divergência comprovada segue para correção mesmo que só um revisor a tenha encontrado.

Na ausência de um revisor separado, execute as checagens disponíveis e informe que houve validação por evidência na mesma sessão. Uma nova leitura sem feedback externo pode ajudar a levantar hipóteses sobre o que verificar.

## Referências

- [Huang et al., autocorreção intrínseca em raciocínio](https://arxiv.org/html/2310.01798v2)
- [Panickssery et al., reconhecimento e preferência pelas próprias gerações](https://arxiv.org/html/2404.13076)
- [Porter, Votta e Basili, inspeção humana por cenários](https://www.cs.umd.edu/~basili/publications/technical/T101.pdf)
- [ChatEval, papéis distintos na avaliação de texto](https://arxiv.org/html/2308.07201)
- [OSWorld, verificação pelo estado resultante](https://arxiv.org/html/2404.07972)
