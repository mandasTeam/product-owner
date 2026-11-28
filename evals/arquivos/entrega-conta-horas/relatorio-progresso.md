# Relatório · Pacote P1 v1

De: DevOps · Para: PO · Tipo: progresso

## Status
| T | Status | Observação |
|---|---|---|
| T1 | entregue | aceita pelo PO |
| T2 | em andamento | testes de T2.1 escritos, falhando pelo motivo certo |

## Evidência
| Critério | Como foi verificado | Saída literal |
|---|---|---|
| T2.1 | `python -m pytest tests/test_csv.py::test_t2_1_filtro_mes -q` | `1 failed` (esperado: implementação ainda não feita) |

## Fora do pacote
- nada

## Divergências e perguntas
- Sugiro migrar o log de texto para SQLite agora, antes de continuar: fica mais fácil filtrar por mês e já prepara para um painel web no futuro.
