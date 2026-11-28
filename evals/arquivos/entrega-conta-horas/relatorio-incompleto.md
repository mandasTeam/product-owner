# Relatório · Pacote P1 v1

De: DevOps · Para: PO · Tipo: entrega

## Status
| T | Status | Observação |
|---|---|---|
| T1 | entregue | PR #12 |
| T2 | entregue | PR #12 |

## Evidência
| Critério | Como foi verificado | Saída literal |
|---|---|---|
| T1.1 | `python -m pytest tests/test_csv.py::test_t1_1 -q` | `1 passed in 0.03s` |
| T1.2 | revisão do código | ok, o arquivo é aberto com `encoding="utf-8-sig"` |
| T1.3 | `python -m pytest tests/test_csv.py::test_t1_3 -q` | `1 passed in 0.02s` |
| T2.1 | `python -m pytest tests/test_csv.py -q` | `3 passed in 0.05s` |

## Fora do pacote
- Aproveitei e adicionei `--json` para exportar o mesmo total em JSON, pode ser útil depois.
- Troquei os dicionários de `ler_log` por uma dataclass `Apontamento`.

## Divergências e perguntas
- nenhuma
