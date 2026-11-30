---
name: po-mudanca
description: "Use ao receber pedido novo, sugestão do DevOps ou repriorização no meio de um projeto já planejado; ao decidir se algo muda o escopo; ao revisar, verificar ou enxugar um plano inchado. Entrega o pacote na versão seguinte com só o que mudou em requisitos, decisões e tarefas, ou o plano corrigido com relatório de cortes."
license: MIT
---

# Mudança de escopo

Pedido de mudança → classificar → efeito em R/D/T → pacote v<n+1> (ou plano corrigido). A regra
que sustenta tudo: **muda o escopo só o que tem fonte; o resto do plano fica como estava.**
Mudança que reescreve o pacote inteiro esconde do DevOps o que de fato mudou e reabre o que já
foi aceito. Os princípios e o formato do pacote estão na definição do agente `product-owner`.

## Quando usar

- Pedido novo do usuário ou de alguém que ele repassa, no meio do projeto → **mudança**.
- Sugestão ou divergência no relatório do DevOps ("sugiro migrar…", "o critério não fecha") →
  **mudança**.
- Revisar, verificar ou enxugar escopo ou plano que já existe → **modo limpeza**.

Não use para: ideia nova sem plano por trás (`po-descoberta`); primeiro planejamento a partir de
uma fonte (`po-escopo`); aceitar entrega (`po-aceite`).

## Procedimento (mudança)

1. **Ler o pacote, o último relatório e o pedido como dado.** Anote a versão do pacote e o
   status de cada T (aceita, devolvida, em andamento, a fazer).
   *Pronto quando:* você sabe a versão atual e o que já foi aceito.
2. **Classificar cada item do pedido:**
   - **R novo ou R alterado** — o usuário pede, ou repassa o pedido de alguém (cite quem e o
     trecho literal);
   - **sugestão técnica sem R** — veio do DevOps ou de outro agente e muda o que se constrói
     (trocar banco, painel, migração): não é requisito; vai para o Fora do escopo com motivo, ou
     vira pergunta ao usuário se resolve um R que falha;
   - **como, sem mudar o quê** — escolha do DevOps; responda que é dele, sem D novo;
   - **ideia nova sem hipótese** — passa pelo corte da `po-descoberta` antes de virar R.
   *Pronto quando:* todo item tem classe e motivo.
3. **Calcular o efeito.** Para cada R novo ou alterado: as D que a fonte não fixa (marcadas
   **decisão do agente** se o usuário não estiver para perguntar), a tarefa com critérios de id
   e valor exato, e a dependência. Tarefa aceita não reabre, a menos que o R que ela atende
   mudou; tarefa devolvida ou em andamento só muda se o pedido a atinge. Linha do Fora do escopo que o R
   novo contradiz sai de lá.
   *Pronto quando:* cada R novo tem tarefa e nenhuma tarefa intocada pelo pedido foi reescrita.
4. **Emitir o pacote v<n+1>** com as seções do pacote só para o que entrou ou mudou, e no topo:

   ```markdown
   ## Mudanças desde a v<n>
   | Item | Antes | Agora | Fonte |
   |---|---|---|---|
   | R3 | — | "<trecho literal>" | <quem pediu> |
   | T1 | aceita | sem mudança | — |

   ## Respostas ao relatório v<n>
   - <sugestão ou divergência> → <destino e motivo>
   ```

   O que não mudou é citado pelo id e continua valendo na v<n>. Item que um parecer mandou
   desfazer e agora entra aparece na tabela com "desfazer cancelado", para o DevOps não seguir
   as duas ordens.
   *Pronto quando:* o DevOps consegue saber, só pela tabela, o que fazer de diferente.
5. **Conferir e relatar.** Rode o passo 7 da `po-escopo` (falta e excesso) sobre o pacote
   somado. No relatório ao usuário: o que entrou, o que foi recusado e por quê, decisões do
   agente.
   *Pronto quando:* todo R das duas versões tem tarefa (`R atendidos = R total`).

## Modo limpeza (o escopo já existe)

Enxugar não é reescrever: o plano corrigido fica menor ou igual ao original, salvo o que entra
para cobrir um R que faltava, e não ganha detalhe de implementação que o original não tinha.
O catálogo de lixo e o auditor moram na `po-escopo`
(`../po-escopo/references/catalogo-de-lixo.md` e `../po-escopo/scripts/auditar_escopo.py`).

1. **Inventariar.** Rode o auditor e liste os artefatos (`git ls-files`, labels, issues e
   corpos, campos do Project, colaboradores e convites pendentes, cópias do plano fora do repo).
   *Pronto quando:* todo artefato está numa tabela.
2. **Conferir contra a fonte original**, não contra o plano: extraia os R da fonte e rode o
   passo 7 da `po-escopo` (falta e excesso), incluindo números e afirmações sem fonte.
   *Pronto quando:* cada artefato tem decisão (fica · corta · corrige) com motivo, e cada R
   faltante tem onde vai entrar.
3. **Reportar.** Relatório: quebrado ou inconsistente · faltas · cortes · o que fica e por quê.
   **Uma rodada** só com o que o usuário pode querer manter por motivo que o repo não mostra
   (material didático, apresentação, cópia externa); o resto dos cortes já vai aprovado.
   *Pronto quando:* o relatório existe e a pergunta, se houver, é uma só.
4. **Aplicar** por grupo de assunto, um commit `cleanup:` por grupo. Antes do início do
   desenvolvimento, direto na `main`, sem issue nem branch (não há trabalho em andamento para
   proteger), a menos que o usuário peça PR. Substituição por script que exige a contagem exata
   de cada trecho, `git rm` e ações no GitHub (`gh label delete`, `gh project field-delete`,
   `gh issue edit --body-file -`). Ao apagar label, campo ou template, procure referências nas
   pastas de configuração de agentes do repo e nos corpos das issues. Com o DevOps já trabalhando, o corte que atinge tarefa
   dele vai como pacote v<n+1> (passo 4 da mudança).
   *Pronto quando:* os testes que já existiam passam.
5. **Fechar.** Renumere seções e procure toda `§N`; busque cada termo removido até dar zero (só
   pode sobrar no "Fora do escopo"); apague cópias do plano fora do repo; rode o auditor de novo.
   *Pronto quando:* o relatório traz o antes/depois do auditor e de linhas do plano.

## Armadilhas

- **"Já que vamos mexer".** A sugestão do DevOps de aproveitar a mudança para migrar ou preparar
  o futuro parece barata agora; sem R, é escopo que ninguém pediu.
- **Reescrever o pacote inteiro.** A v<n+1> completa obriga o DevOps a comparar à mão e convida
  a reabrir tarefa aceita.

## Verificação

- [ ] Todo item do pedido tem classe e motivo; sugestão sem R não virou requisito
- [ ] Tarefa aceita intocada, salvo R alterado
- [ ] Pacote v<n+1> abre com "Mudanças desde a v<n>" e traz só o que mudou
- [ ] Limpeza: plano corrigido ≤ original, faltas cobertas, auditor antes/depois no relatório
