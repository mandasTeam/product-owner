# Relatório · Pacote P1 v1

De: DevOps · Para: PO · Tipo: entrega

## Status
| T | Status | Observação |
|---|---|---|
| T1 | entregue | PR #14 |
| T2 | entregue | PR #14 |

## Evidência
| Critério | Como foi verificado | Saída literal |
|---|---|---|
| T1.1 | `python -m pytest tests/test_csv.py::test_t1_1_linhas -q` | `1 passed in 0.03s` |
| T1.2 | `python -c "print(open('saida.csv','rb').read(3).hex())"` depois de `python conta_horas.py exemplo.log --csv saida.csv` | `efbbbf` |
| T1.3 | `python -m pytest tests/test_csv.py::test_t1_3_terminal_igual -q` | `1 passed in 0.02s` |
| T2.1 | `python -m pytest tests/test_csv.py::test_t2_1_filtro_mes -q` | `1 passed in 0.02s` |

## Fora do pacote
- nada

## Divergências e perguntas
- nenhuma
