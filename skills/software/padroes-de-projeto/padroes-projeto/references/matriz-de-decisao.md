# Matriz de decisão

| Pressão observada | Caminho direto | Padrão quando a variação justifica |
| --- | --- | --- |
| O algoritmo muda por chamada ou configuração | Passe uma função ou use uma condição local para poucos casos fechados. | **Strategy** quando políticas intercambiáveis têm configuração, contratos ou testes próprios. Defina quem seleciona a política. |
| O domínio tem transições e comportamentos por fase | Modele os estados com um enum ou uma união e concentre as transições. | **State** quando cada fase tem comportamento significativo e extrair esse comportamento reduz condicionais espalhadas. Teste transições inválidas. |
| O tipo de objeto a construir varia | Use um construtor ou uma função de fábrica na composição. | **Factory Method** quando subclasses precisam determinar o tipo criado em uma etapa de um criador extensível. **Abstract Factory** quando a troca envolve famílias de objetos que precisam funcionar juntas. |
| Construir um objeto envolve muitas combinações | Use parâmetros nomeados, um objeto de configuração ou um construtor que valida. | **Builder** quando há etapas de montagem, opções independentes ou invariantes que precisam ser validadas na finalização. Para invariantes simples, valide na criação. |
| A API de um fornecedor diverge do contrato local | Traduza dados e erros perto de uma chamada isolada. | **Adapter** quando a tradução tem um contrato estável ou vários chamadores. Teste a tradução de falhas, além dos dados. |
| Um subsistema exige uma sequência de operações | Extraia uma função que represente a operação do chamador. | **Facade** quando vários chamadores precisam de um ponto de entrada estável que coordene o subsistema. |
| O mesmo contrato precisa ganhar comportamento adicional | Use um wrapper ou o ponto de extensão existente. | **Decorator** quando as camadas precisam ser combináveis, como medição e cache. Documente a ordem e quem possui os recursos. **Proxy** quando o wrapper controla acesso, carregamento ou comunicação remota. |
| Vários consumidores precisam reagir a uma mudança | Faça chamadas diretas enquanto a lista de colaboradores for fixa e curta. | **Observer** quando assinantes independentes entram ou saem. Defina descarte da assinatura, ordem e efeito das falhas. Para entrega entre processos, explicite as garantias do transporte. |
| A operação precisa ser enfileirada, registrada ou desfeita | Use uma chamada ou função local quando a execução for imediata. | **Command** quando a operação precisa ser representada como dado ou objeto. No caso de persistência, defina o contrato dos dados, os efeitos da repetição e como tratar falhas parciais. |
| Regras do domínio precisam buscar ou gravar agregados | Use a API de persistência existente para CRUD simples. | **Repository** quando o domínio precisa de uma fronteira de persistência com operações que expressem sua intenção. Defina quem delimita a transação e confira o que o ORM já oferece. |
| A aplicação precisa compartilhar uma instância | Passe uma instância montada no ponto de entrada. | Use o ciclo de vida da instância no framework ou runtime quando houver um dono claro. Se ela mantiver estado mutável, trate concorrência, isolamento dos testes e encerramento. |

## Decisões de exemplo

- **Frete com dois provedores.** Se um seletor da configuração decide qual provedor vive durante a execução, basta compor o adaptador na inicialização. Se a escolha ocorre por pedido e cada política tem regras próprias, use Strategy para a escolha e Adapter para cada integração. Teste o erro do fornecedor e a decisão para um pedido que se enquadre em mais de uma política.
- **Pedido com fases definidas.** Modele `rascunho`, `confirmado` e `cancelado` com o tipo de dados da linguagem e uma função de transição. Se ações de cada fase se espalharem por vários pontos, compare mover o comportamento para modelos distintos com manter as transições centralizadas. Quando os valores são persistidos, verifique a leitura de estados produzidos pela versão anterior.
- **Mudança em código legado.** Antes de substituir condicionais por polimorfismo, identifique os chamadores e caracterize os comportamentos em uso. Extraia primeiro a regra que varia, mantenha o contrato público e introduza o ponto de extensão perto de quem decide a variação.

## Leituras

- [Refactoring.Guru, catálogo de padrões GoF](https://refactoring.guru/design-patterns/catalog)
- [Martin Fowler, Yagni](https://martinfowler.com/bliki/Yagni.html)
- [Martin Fowler, catálogo de padrões de aplicações corporativas](https://martinfowler.com/eaaCatalog/)
