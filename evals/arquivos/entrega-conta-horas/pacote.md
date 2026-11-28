# Pacote P1 · conta-horas · v1

De: PO · Para: DevOps · Plano: este pacote (projeto pequeno, sem `docs/plano/`)

## Objetivo
O fechamento do mês sai numa planilha que o financeiro abre no Excel sem redigitar.

## Requisitos
| R | Trecho literal (fonte) |
|---|---|
| R1 | "pediu o relatório em planilha (eles abrem no Excel) para não precisar redigitar" (README) |
| R2 | "python conta_horas.py horas.log --mes 2026-10" (README: o filtro por mês continua valendo) |

## Decisões
| D | Decisão | Motivo |
|---|---|---|
| D1 | CSV com separador `;` e codificação UTF-8 com BOM | Excel em pt-BR abre `;` direto e o BOM preserva acentos |
| D2 | Nova opção `--csv <arquivo>`; sem ela a saída no terminal não muda | o uso atual continua igual |

## Fora do escopo
- XLSX nativo, JSON ou outros formatos — o financeiro pediu planilha, e o CSV abre no Excel.
- Mudar o formato do log ou o cálculo das horas — nenhum R pede.

## Tarefas
| T | Entrega | Atende | Bloqueada por |
|---|---|---|---|
| T1 | Exportar o total por projeto em CSV | R1, D1, D2 | — |
| T2 | Exportação respeita `--mes` | R2 | T1 |

### T1 · Exportar o total por projeto em CSV
- T1.1 — Dado um log com `protheus-fat` 2.5 h e `site` 1.0 h, quando roda `--csv saida.csv`, então o arquivo tem o cabeçalho `projeto;horas` e as linhas `protheus-fat;2,5` e `site;1,0`.
- T1.2 — O arquivo começa com o BOM UTF-8 (bytes `EF BB BF`).
- T1.3 — Sem `--csv`, a saída no terminal é idêntica à de antes.

### T2 · Exportação respeita `--mes`
- T2.1 — Dado um log com apontamentos em 2026-09 e 2026-10, quando roda `--mes 2026-10 --csv saida.csv`, então o CSV só tem as horas de 2026-10.

## Como reportar
Responda com o relatório do contrato: status por T, evidência por critério (comando e saída
literal, ou observação objetiva), tudo o que mudou fora das tarefas, e divergências.
