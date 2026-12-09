# Modelos de documentação de software

## README ou guia de tarefa

Comece pelo objetivo e pelo leitor. Em um README de desenvolvimento, ofereça o caminho mínimo de ambiente, execução e testes, com links para decisões e tarefas detalhadas. Em um guia de integração, apresente pré-requisitos, passos, resultado esperado e os erros que alteram o próximo passo. Use as mesmas versões e nomes exibidos pela interface.

**Exemplo de guia de integração.** Na API de exemplo, use a base `/api` e uma credencial Bearer válida. Para inscrever uma pessoa, envie `POST /turmas/{turmaId}/inscricoes` com `participanteId` no corpo JSON. Guarde o `id` retornado em `201`. Se a API devolver `409` com `type` igual a `urn:problema:turma-lotada`, informe que a turma não tem vagas. A recusa deixa o total de inscrições intacto. Consulte o contrato para os campos e demais condições.

## Referência e explicação

- **Referência.** Identifique a interface e sua versão. Documente entradas, efeitos, saídas e erros. Para contratos legíveis por máquina, prefira manter os dados no esquema e ligar a referência a ele.
- **Explicação.** Descreva o problema ou conceito e as razões pelas quais o desenho foi escolhido. Aponte para o ADR quando o leitor precisar do histórico e das consequências.

## Runbook de diagnóstico

| Bloco | Conteúdo |
| --- | --- |
| Gatilho | Sinal observável e impacto que justificam acionar o procedimento. |
| Preparação | Ambiente, acessos e identificadores para localizar o caso. |
| Diagnóstico | Checagens de leitura e evidências que distinguem causas plausíveis. |
| Resposta | Ação por condição, responsável e caminho aprovado de recuperação quando aplicável. |
| Encerramento | Como confirmar o estado final, registrar o resultado e encaminhar o que continuar pendente. |

**Exemplo de triagem.** Um `409` de uma turma cheia é um resultado previsto. Se a aplicação reportar lotação para uma turma que deveria ter vagas, identifique a turma e o horário, confira a capacidade configurada e compare o número de inscrições com os registros do período. Encaminhe a divergência com os identificadores e a evidência do estado observado.

- [Diátaxis, tutorial, guia de tarefa, referência e explicação](https://diataxis.fr/)
