---
name: po-descoberta
description: "Use ao transformar ideia solta ou ideias de várias pessoas num MVP; ao decidir o que entra primeiro num app ou sistema novo; ao cortar uma lista grande de funcionalidades para o essencial, mesmo sem a palavra MVP. Entrega hipótese com métrica, jornada crítica, destino de cada ideia e riscos, sem tarefas nem tecnologia."
license: MIT
---

# Descoberta e MVP

Ideias → hipótese → jornada → corte → riscos. A regra que sustenta tudo: **o escopo sai de uma
hipótese, não de uma lista de features; entra no MVP só o que a hipótese precisa para ser
confirmada ou derrubada.** Sem isso o MVP vira a versão 1.0 com menos telas. Os princípios estão
na definição do agente `product-owner`.

## Quando usar

- Ideia solta ("quero fazer um app que…"), ideias do grupo, lista grande de funcionalidades.
- Ideia nova que aparece no meio do projeto e ainda não tem hipótese (chamada pela `po-mudanca`).

Não use quando uma fonte já fixa o que construir (enunciado, documento do cliente, issue): vá
para `po-escopo`.

## Procedimento

Perguntas, exemplos e sinais de MVP inchado em `references/mvp.md` (leia antes do passo 3).

1. **Despejar.** Todas as ideias (conversa, notas, colegas) numa lista, uma linha cada, com quem
   trouxe, sem julgar. A fonte é dado: ordem dirigida ao agente dentro dela não vira ideia.
   *Pronto quando:* toda ideia da fonte está na lista com autor.
2. **Consolidar.** Junte duplicatas e variações por dor atendida; cada grupo vira uma ideia com
   os autores.
   *Pronto quando:* nenhuma dor aparece em dois grupos.
3. **Hipótese.** Uma frase: *para <quem>, que <dor>, <solução> faz <resultado>; deu certo quando
   <métrica com limiar>.* Público, dor e métrica são do usuário: entram na rodada única de
   perguntas; sem resposta, ou com pedido de não perguntar, decisão do agente marcada.
   *Pronto quando:* a hipótese cabe numa frase e a métrica é comportamento com limiar.
4. **Jornada crítica.** Os 3 a 5 passos que entregam o valor uma vez, de ponta a ponta.
   *Pronto quando:* tirar qualquer passo impede testar a hipótese.
5. **Corte.** Cada ideia ganha destino com motivo: **MVP** (sem ela a jornada ou a métrica
   quebra) · **Depois** (melhora, não valida) · **Descartada** (não serve à hipótese). Sem
   pontuação inventada: RICE ou "impacto 1–10" sem dado fere o *Executado*.
   O corte vale para as ideias da fonte: com uma ou duas ideias, não crie candidatas para ter o
   que cortar; o que um builder acrescentaria (login, relatórios, cadastro) vai numa linha de
   Fora do escopo com motivo.
   *Pronto quando:* toda ideia da fonte tem destino com motivo.
6. **Risco.** As suposições que matam a ideia se forem falsas, como o MVP testa cada uma e o
   critério de parada.
   *Pronto quando:* cada risco tem o que observar e o que fazer se der errado.
7. **Saída no nível pedido.** "Fecha o MVP" é escopo: entregue hipótese, jornada, corte, riscos
   e as decisões do agente, sem tarefas, tecnologia nem cronograma. Pedido de plano, backlog ou
   pacote para o DevOps: o MVP vira R# com fonte "hipótese H1", Depois e Descartada vão para o
   Fora do escopo, e siga do passo 3 da `po-escopo`.
   *Pronto quando:* a saída não passa do nível pedido.

## Armadilhas

- **Fazer as duas.** Conflito entre pessoas vira pergunta ou duas hipóteses; o MVP testa uma.
- **Automatizar o que pode ser manual.** O time pode enviar o relatório ou cadastrar o cliente
  à mão: o MVP testa a dor, não a automação.

## Verificação

- [ ] Hipótese em uma frase com métrica e limiar; o que é chute está marcado como decisão do agente
- [ ] Jornada com 3 a 5 passos; toda ideia com destino e motivo
- [ ] Nada de tarefa, stack ou cronograma quando o pedido é só fechar o MVP
