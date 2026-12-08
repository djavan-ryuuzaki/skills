---
name: padroes-projeto-rust
description: Seleciona e aplica padrões de projeto idiomáticos em Rust usando enums, traits, genéricos, composição, ownership e typestate. Use ao projetar ou refatorar componentes Rust com variantes, estratégias, integração externa ou transições de estado.
---

# Padrões de projeto em Rust

Confira `Cargo.toml`, features, edição e versão mínima do compilador quando declarada. Identifique quem possui dados e recursos, se a troca de implementação ocorre em compilação ou execução e quais valores cruzam tarefas ou threads.

| Problema | Implementação a avaliar |
| --- | --- |
| As variantes são conhecidas pelo domínio | Use `enum` com os dados de cada variante e `match` exaustivo. Para transições escolhidas em execução, retorne `Result` quando a ação puder ser inválida. |
| Uma política tem implementações intercambiáveis | Use uma closure quando o contrato for uma operação. Use genéricos e traits quando cada instância ou chamada puder manter o tipo concreto. Use `Box<dyn Trait>` ou `&dyn Trait` para despacho dinâmico quando precisar ocultar ou misturar implementações e o trait for compatível com `dyn`. |
| O tipo pode impedir uma chamada fora da fase correta | Considere typestate com tipos distintos e transições que consomem `self` quando a sequência é verificável em compilação. Em fluxos retomados de dados persistidos, um enum costuma representar a fase com menos conversões. |
| É necessário adaptar uma integração ou acrescentar comportamento | Use uma struct que contém a dependência e implementa o trait da aplicação. Defina conversões e erros na fronteira com `Result`. Avalie borrowing e lifetimes antes de tornar o wrapper proprietário dos dados. |
| O recurso precisa de encerramento | Modele o proprietário com RAII e faça limpeza síncrona em `Drop` quando apropriado. Disponibilize uma operação explícita de encerramento quando houver trabalho assíncrono ou erro que o chamador deve receber. |

**Exemplo.** Um publicador que carrega artigos do banco pode representar `Rascunho`, `EmRevisao` e `Publicado` como variantes. Valide a transição após ler o estado, mantenha no erro a informação necessária ao chamador e cubra estados gravados por versões anteriores quando o formato mudar. Para uma sequência construída no mesmo fluxo, avalie tipos distintos para impedir chamadas fora de ordem em compilação.

Compile e teste com as features e o toolchain relevantes. Se a solução usar tipos genéricos ou trait objects, verifique o contrato nos chamadores que dependem de `Send` ou `Sync`.

## Referências

- [The Rust Programming Language, enums e pattern matching](https://doc.rust-lang.org/book/ch06-00-enums.html)
- [The Rust Programming Language, trait objects](https://doc.rust-lang.org/book/ch18-02-trait-objects.html)
- [The Rust Programming Language, o padrão State e alternativas com tipos](https://doc.rust-lang.org/book/ch18-03-oo-design-patterns.html)
