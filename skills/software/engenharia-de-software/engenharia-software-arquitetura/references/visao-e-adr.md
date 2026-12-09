# Visão de arquitetura e ADR

## Visão de arquitetura enxuta

- **Contexto e objetivos.** Descreva usuários, sistemas externos e o limite em análise. Indique o estado atual ou proposto e a revisão ou fonte usada.
- **Estrutura.** Liste unidades relevantes, suas responsabilidades, contratos e proprietários dos dados. Use vistas de contexto e contêineres para comunicar a estrutura quando elas ajudarem.
- **Comportamento.** Mostre um cenário decisivo em execução, com estados, consistência e falhas importantes. Vincule o diagrama correspondente quando necessário.
- **Qualidade e operação.** Registre a condição observável que dirige a escolha e como verificar o resultado. Acrescente implantação, observabilidade ou recuperação se forem parte da decisão.
- **Decisões e incógnitas.** Ligue ADRs e indique a próxima verificação para dúvidas que mudariam o desenho.

## Exemplo de ADR

### ADR-001 · Proteger a última vaga da turma

**Estado** · Proposto.

**Contexto.** A regra `RN-01` limita o número de inscrições. Duas solicitações podem disputar a última vaga. Uma falha entre a reserva e a criação da inscrição também pode perder uma vaga se as etapas forem confirmadas em separado.

**Decisão proposta.** Manter a capacidade e as inscrições no mesmo banco. Reservar a vaga com uma atualização condicionada à capacidade e criar a inscrição na mesma transação. Se a criação falhar, a transação desfaz a reserva. Se a condição de capacidade falhar, a API devolve a recusa de lotação.

**Alternativa.** Bloquear a linha da turma, recalcular a disponibilidade e inserir no mesmo escopo transacional. A abordagem mantém uma fonte de dados para a contagem, mas requer validar o custo da consulta e o tempo de contenção.

**Consequências.** A atualização condicionada exige que toda modificação relevante passe pelo mesmo caminho e que o contador permaneça coerente com as inscrições. Confirme a semântica de concorrência no banco alvo antes de aceitar o desenho.

**Verificação.** Dispare duas solicitações válidas para a última vaga e confira os resultados e o estado persistido. Em outro teste, provoque falha após a reserva e verifique se a capacidade disponível foi restaurada.

- [arc42, vistas, decisões e cenários de qualidade](https://docs.arc42.org/home/)
- [C4, vistas de arquitetura](https://c4model.com/diagrams)
- [Michael Nygard, Architecture Decision Records](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
