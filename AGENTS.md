# Para quem mantém este repositório

O produto é a ficha `agents/product-owner.md` e as skills `skills/po-*`. A ficha é a fonte única:
`.claude/agents/product-owner.md` e `.codex/agents/product-owner.toml` saem dela e não se editam à mão.

## Comandos

```bash
python tools/gerar_adaptadores.py                 # regenera os arquivos de Claude Code e Codex
python tools/gerar_adaptadores.py --verificar     # a CI roda este: falha se divergirem da ficha
python -m unittest discover -s tests -v           # instalação, adaptadores e auditor de escopo
python tools/instalar.py <projeto> --plataforma ambas   # instala num projeto de teste
python <agent-author>/skills/agent-author/scripts/auditar_agente.py agents/product-owner.md
```

## Ao mudar a ficha

Siga o [agent-author](https://github.com/mandasTeam/agent-author): rode `evals/casos.json` (e os
casos das skills em `evals/po-*`) com a versão atual e com a nova, cada execução em contexto limpo,
pontue com o `pontuar_evals.py` de lá e só aceite a mudança se nenhum caso piorar. Depois,
`python tools/gerar_adaptadores.py` e comite a ficha com os arquivos gerados.
