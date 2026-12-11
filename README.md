# Alura Bootcamp — Data Science

Notebooks do módulo 1 do Bootcamp de Data Science da Alura: análise exploratória dos gastos com procedimentos hospitalares do SUS por Unidade da Federação (dados do DATASUS/TabNet, de 2008 em diante), com pandas e Matplotlib.

**Status:** projeto de estudo concluído, mantido como arquivo.

## Conteúdo

- `modulo1/aula1` … `modulo1/aula7/` — o mesmo caderno ("Agendamento Hospitalar") salvo ao fim de cada aula, com a análise ficando mais completa a cada etapa: leitura do CSV do TabNet, médias por estado, gráficos de linha e barras e comparação entre estados.
- `modulo1/desafios/` — versão do caderno com os desafios propostos nas aulas (preparada para o Google Colab, lendo o CSV de `/content/`).
- `modulo1/dados/` — dados usados nas aulas:
  - `A151346189_28_143_208.csv` e `A160324189_28_143_208.csv` — valor total dos procedimentos hospitalares do SUS por UF e ano/mês (processamento e atendimento), exportados do TabNet;
  - `obitos-registro-civil.csv`, `COVID19-BRASILIO-06-11-2020.csv.gz` e `estimativa_dou_2020.xls` — dados auxiliares (óbitos, COVID-19 e estimativa populacional), não lidos pelos cadernos atuais.

## Como executar

```bash
pip install jupyter pandas numpy matplotlib
cd modulo1/aula7
jupyter notebook
```

Os cadernos das aulas leem os dados por caminho relativo (`../dados/...`), então abra-os a partir da própria pasta da aula. Para o caderno de `desafios/`, envie o CSV ao Colab ou troque o caminho `/content/...` por `../dados/...`.
