<p align="center">
  <img src="assets/product-owner.svg" width="100%" alt="product-owner, do mandasTeam. Do escopo ao aceite, sem lixo no repo. Agente PO orquestrável, com contrato JSON de entrada e saída e quatro skills no formato SKILL.md. Ele decide o quê e o porquê, cita cada requisito, registra as decisões, manda o pacote de escopo ao agente DevOps e aceita ou devolve a entrega pela evidência, sem ler o código. Como funciona: fontes, requisitos, decisões, fatos, necessidade, proporção, spec, auditoria. Quatro skills: descoberta, escopo, aceite e mudança. Código, CI, PR e deploy são do agente DevOps: ele recebe o pacote e devolve o relatório. O que sai no repo: o plano em docs/plano, a spec de cada feature, issues e Project, o pacote para o DevOps, o parecer de aceite e um relatório curto. Instalação: clone o repo e use agents/product-owner.md como instrução do agente, com skills/po-* ao lado, em qualquer orquestrador ou assistente. Licença MIT.">
</p>

## Instalação num projeto

Requer Python 3.11+ e um clone deste repositório fora do projeto. A ficha
[`agents/product-owner.md`](agents/product-owner.md) é a fonte única; `.claude/agents/product-owner.md`
e `.codex/agents/product-owner.toml` são gerados a partir dela.

```bash
git clone https://github.com/mandasTeam/product-owner ../agentes/product-owner
cd <raiz-do-projeto>
python ../agentes/product-owner/tools/instalar.py . --plataforma claude   # ou codex, ou ambas
```

| Plataforma | Agente | Skills |
| --- | --- | --- |
| Claude Code | `.claude/agents/product-owner.md` | `.claude/skills/po-*/` |
| Codex | `.codex/agents/product-owner.toml` | `.agents/skills/po-*/` |

- As skills (`po-descoberta`, `po-escopo`, `po-aceite`, `po-mudanca`) ficam ao lado do agente, nas
  pastas que cada ferramenta lê; os links da ficha gerada apontam para lá a partir da raiz do projeto.
- Instalação de usuário, para todos os projetos: `python tools/instalar.py ~ --plataforma ambas`.
- No Codex, `.codex/agents/` só carrega em projeto confiável (`trust_level = "trusted"`).

**Atualizar:** `git -C ../agentes/product-owner pull` e o mesmo comando. Ele sobrescreve o que
instalou, apaga o que saiu do pacote e para diante de arquivo de outra origem (`--forcar`
sobrescreve). A lista fica em `.claude/.mandasteam/product-owner.json` e `.codex/.mandasteam/product-owner.json`.

## Rodar só este agente

**Claude Code:** `claude --agent product-owner` e o pedido, por exemplo:

```text
Tenho três ideias para o app da república (anexo ideias.md). O que entra no MVP? Monte o escopo, sem código.
```

Num projeto com o fluxo do time ligado, toda sessão já começa como o PO (`"agent": "product-owner"`).

**Codex:**

```text
Crie um subagente do tipo product-owner e peça a ele: tenho três ideias para o app da república (ideias.md). O que entra no MVP? Monte o escopo, sem código.
```

### Chamada de um orquestrador

Entrada e saída são as da [ficha](agents/product-owner.md#entrada). Diga que a chamada é de
orquestrador para receber só o JSON.

```bash
ENTRADA='{"tarefa":"O cardápio filtra itens por categoria","tipo":"escopo","nivel":"plano","fontes":["issue #12"],"repositorio":"."}'

claude -p --agent product-owner --output-format json \
  "Chamada de orquestrador: responda só com o objeto JSON da seção Saída da sua ficha. Entrada: $ENTRADA" \
  | jq -r .result > saida.json
```

A saída traz `status`, `resultado` (`tipo`, `resumo`, `artefatos`, `mensagem` com o pacote ou o
parecer em markdown), `evidencias`, `pendencias` e `destino`. Com `destino: "devops"`, a
`mensagem` é o pacote que vai no campo `pacote` da entrada do devops. No aceite, a entrada leva
`pacote` e `relatorio` (o `resultado.mensagem` que o devops devolveu).

## Fluxo do time, cada agente no seu contexto

O fluxo começa no **product-owner**, que fecha o escopo (o MVP) e manda o pacote ao **devops**. O
devops é o único que atribui tarefas aos executores (**frontend-autoral**, **frontend-code**,
**qa**) e devolve ao PO o relatório, que o PO aceita ou devolve. Cada agente roda no próprio
contexto: quem verifica não escreveu o código e quem aceita não fez a entrega.

```text
pessoa ─▶ product-owner ──pacote──▶ devops ──tarefa──▶ frontend-autoral
              ▲                       │    ──tarefa──▶ frontend-code
              └──────relatório────────┘    ──handoff─▶ qa (verifica o que o frontend-code fez)
```

### Instalar o time num projeto

```bash
for repo in product-owner devops-agent frontend-autoral frontend-code qa-agent; do
  git clone https://github.com/mandasTeam/$repo ../agentes/$repo
done
for repo in product-owner frontend-autoral frontend-code qa-agent; do
  python ../agentes/$repo/tools/instalar.py . --plataforma ambas
done
python ../agentes/devops-agent/tools/instalar.py . --plataforma ambas --fluxo-do-time
```

### Como o caminho é garantido

`--fluxo-do-time` instala uma guarda (`guarda_delegacao.py`, do devops-agent) como hook
`PreToolUse` na criação de subagentes. Ela lê quem chama e quem seria criado e nega, antes de o
subagente existir, qualquer par fora de `fluxo.json`. Em erro, ela nega (falha fechada).

| Quem chama | Pode criar |
| --- | --- |
| sessão principal sem agente | só `product-owner` |
| `product-owner` | só `devops` |
| `devops` | só `frontend-autoral`, `frontend-code`, `qa` |
| qualquer outro | ninguém |

- **Claude Code:** o instalador põe em `.claude/settings.json` o hook na ferramenta `Agent`,
  `"agent": "product-owner"` (toda sessão do projeto começa como o PO) e
  `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH=2` (PO → devops → executor; o executor não cria ninguém).
  Conferido no Claude Code 2.1.339: product-owner → qa, devops → product-owner e qa → devops foram
  negados pela guarda; product-owner → devops e devops → qa passaram.
- **Codex:** o instalador põe o hook na ferramenta `spawn_agent` em `.codex/hooks.json` e
  `[agents] max_depth = 3` em `.codex/config.toml` (sessão principal → PO → devops → executor). O
  Codex só roda hook de projeto depois que você o aprova: aprove o `guarda_delegacao.py` na
  primeira abertura. Formato conferido no código-fonte do Codex, **não executado** (o CLI do Codex
  não pôde ser instalado na sessão de validação).
- As skills instaladas só entram pelo agente dono delas: no Claude Code o `SKILL.md` instalado
  ganha `disable-model-invocation: true`, e no Codex a skill ganha `agents/openai.yaml` com
  `allow_implicit_invocation: false`. A sessão principal não carrega a skill do QA e "vira" o QA.

A guarda controla quem delega para quem; ela não impede uma sessão de editar arquivos por conta
própria. Por isso a sessão principal é o próprio PO, cuja ficha manda código, CI e deploy ao devops.

### Usar

**Claude Code:** abra o projeto (`claude`) e fale com o PO, que já é a sessão:

```text
Quero que o cardápio filtre os itens por categoria. Monte o MVP, mande ao devops e faça o aceite.
```

**Codex:** abra o projeto (`codex`) e peça à sessão para criar o PO:

```text
Crie um subagente do tipo product-owner e passe a ele: quero que o cardápio filtre os itens por categoria. Monte o MVP, mande ao devops e faça o aceite.
```

### Contratos entre os agentes

- PO → devops: o "Pacote de escopo" da ficha do PO, no campo `pacote` da entrada do devops.
- devops → frontend-code: a atribuição da ficha do frontend-code (`task_id` = T#, `approved_spec`
  com os critérios literais do pacote, `ownership`).
- devops → qa: a entrada da ficha do qa; o devops converte o handoff do frontend-code (acrescenta
  `"agent": "frontend-code"`, mapeia `ok` → `completed` e `parcial` → `partial`).
- devops → PO: o "Relatório" da ficha do PO em `resultado.mensagem`, com `destino: "product-owner"`.
- Toda chamada entre agentes leva o aviso "Chamada de orquestrador: responda só com o objeto JSON
  da seção Saída da sua ficha".
