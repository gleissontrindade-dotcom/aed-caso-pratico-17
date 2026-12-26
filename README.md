# 🧠 Saúde psicológica e bem-estar dos alunos: análise exploratória

**Análise Exploratória de Dados** · Licenciatura em Ciência de Dados (pós-laboral) · Iscte · 2026/27
Trabalho de grupo — Caso Prático 17

![R](https://img.shields.io/badge/R-276DC3?style=flat&logo=r&logoColor=white)
![Quarto](https://img.shields.io/badge/Quarto-39729E?style=flat)
![tidyverse](https://img.shields.io/badge/tidyverse-1A162D?style=flat)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)
![Jamovi](https://img.shields.io/badge/Jamovi-555?style=flat)

## Contexto

Excerto do estudo *Saúde Psicológica e Bem-estar* do Ministério da Educação (2022, depois da pandemia): **1125 alunos** do 3.º ciclo e do secundário da região Norte. Quatro perguntas:

1. Quem são os alunos que responderam?
2. Quão satisfeitos estão com a vida?
3. Com que frequência sentem sinais de ansiedade?
4. Como se relacionam bem-estar, ansiedade e atividade física?

## O que foi feito

| Ferramenta | Tarefas |
|---|---|
| **Excel** | Filtros, códigos de não resposta, correção de erros (com registo), regras de validação, tabelas de frequências com `CONTAR.SE` e tabelas dinâmicas |
| **Jamovi** | Tabela de medidas descritivas e gráfico de cruzamento de variáveis |
| **R + Quarto** | Importação, renomear variáveis, imputação pela mediana, índice de ansiedade (7 itens, 0–21), análise uni e bivariada, correlações de Spearman e relatório HTML automático |

## Principais resultados

- Satisfação média com a vida: **7,2 em 10**. Ainda assim, **18,5%** dos alunos têm ansiedade severa ou extremamente severa.
- A ansiedade é a variável mais ligada a uma satisfação mais baixa.
- As raparigas têm menos satisfação (7,0 contra 7,4), mais ansiedade (5,1 contra 2,9) e menos dias de atividade física (2,7 contra 3,8).
- Só **8,9%** cumprem a recomendação de atividade física diária da OMS.

| Satisfação por nível de ansiedade | Satisfação por género |
|---|---|
| ![](fig-sat-ans.png) | ![](fig-sat-genero.png) |

## Ficheiros

| Ficheiro | Conteúdo |
|---|---|
| `Relatorio_CP17_Saude.html` | Relatório final (descarrega e abre no browser) |
| `Relatorio_CP17_Saude.qmd` | Código R/Quarto que gera o relatório |
| `AED_CP17_Saude_Grupo.xlsx` | Dados tratados e tarefas de Excel |
| `AED_CP17_Jamovi.omv` | Análise em Jamovi |
| `Apresentacao_Grupo2.pdf` | Apresentação à turma |

Para gerar o relatório: instala `tidyverse`, `readxl` e `flextable`, põe o `.qmd` e o `.xlsx` na mesma pasta e faz *Render* no RStudio.

## Equipa

Grupo 2 · Turma CD-PL-A1 — Afonso Martim Branco Nunes, Duarte Tavares Alexandre, Gleisson Trindade, Pedro Moás Valente e Rafael Pereira Domingues.
