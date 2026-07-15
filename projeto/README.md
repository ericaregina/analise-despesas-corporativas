# Analytics de Despesas Corporativas (Travel & Expense)

Projeto de análise de dados em Python, simulando um cenário real de BI/Analytics
para um sistema de despesas corporativas, no estilo de plataformas como Concur
ou Paytrack.

## Ciclo completo do projeto

1. **Geração do dataset bruto** — simulação de uma extração real de sistema de
   despesas, com problemas de qualidade de dados propositalmente inseridos
   (nulos, duplicidades, outliers, valores negativos, formatos mistos de
   moeda, datas fora do período fiscal).
2. **Tratamento e limpeza dos dados** — cada regra de negócio é documentada
   (padronização monetária, remoção de duplicidades, padronização de texto,
   tratamento de nulos, correção de valores negativos, sinalização de
   outliers para auditoria, remoção de datas inválidas).
3. **Análise exploratória e visualização** — geração de gráficos (gasto por
   categoria, evolução mensal, gasto por departamento, participação
   percentual, top fornecedores, lançamentos sinalizados para auditoria).
4. **Resumo executivo** — síntese dos principais indicadores.

## Estrutura do repositório

```
.
├── analise_despesas_corporativas.ipynb   # Notebook completo (código + análise)
├── data/
│   ├── data_raw.csv                       # Dataset bruto (com problemas de qualidade)
│   └── data_clean.csv                     # Dataset tratado
├── charts/                                # Gráficos gerados na análise exploratória
├── resumo_executivo.txt                   # Síntese dos indicadores finais
└── requirements.txt
```

## Como rodar

```bash
pip install -r requirements.txt
jupyter notebook analise_despesas_corporativas.ipynb
```

## Tecnologias

- Python (pandas, numpy)
- Matplotlib / Seaborn
- Jupyter Notebook

## Sobre

Projeto desenvolvido para praticar o ciclo completo de um trabalho de
BI/Analytics: da geração de dados brutos com problemas reais de qualidade,
passando pela documentação de regras de tratamento, até a análise
exploratória e comunicação de resultados.
