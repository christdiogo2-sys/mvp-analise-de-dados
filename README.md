# Análise Exploratória e Pré-processamento — Emendas Parlamentares (MG, 2025)

Projeto de MVP da disciplina de Análise de Dados e Boas Práticas. O objetivo é investigar padrões de **execução financeira** e **concentração de recursos** nas emendas parlamentares de autores de Minas Gerais no exercício de 2025, com foco em reprodutibilidade, rigor descritivo e pré-processamento auditável.

## Perguntas / Hipóteses Investigadas
- **H1:** Como varia a proporção entre o valor efetivamente pago e o valor empenhado entre as principais funções orçamentárias (`Função`) e localidades (`Localidade do gasto (Regionalização)`)?
- **H2:** Em que medida o volume financeiro de emendas empenhadas e pagas se concentra em uma parcela reduzida de autores (`Autor da emenda`), funções orçamentárias ou localidades?

## Base de Dados
- **Fonte:** Portal da Transparência do Governo Federal — Emendas Parlamentares.
- **Recorte:** Exercício de **2025**, autores vinculados a **Minas Gerais (`UF do autor = MG`)**.
- **Dimensões:** 606 registros (emendas únicas) × 21 colunas brutas (`emendas.csv`), tratadas para 606 × 23 colunas (`df_clean`) sem valores ausentes ou duplicidades.

## Principais Achados
- **Execução geral e por Função (H1):** Taxa geral de **82,08%** sobre **2,59 bilhões de BRL** empenhados, com forte disparidade entre áreas — `Encargos especiais` (**99,00%**) e `Saúde` (**92,71%**) contrastam com `Educação` (**9,08%**) e `Segurança pública` (**0,00%**).
- **Limitação territorial (H1):** Não foi possível tirar conclusões sobre a variação territorial da execução devido às limitações de granularidade geográfica (**90,26%** das emendas concentram-se em categorias genéricas como `MÚLTIPLO`, `MINAS GERAIS (UF)` e `Nacional`).
- **Concentração financeira (H2):** Os **10% maiores registros (61 emendas)** concentram **51,07%** do total empenhado; os **Top 10 autores** respondem por **33,07%** do empenhado (puxados pela Bancada Estadual com **16,55%**); e as **Top 3 funções** absorvem **85,53%** do empenhado e **97,24%** do pago.
- **Decisão de pré-processamento (D2):** A comparação empírica comprovou que filtrar outliers por $1,5 \times IQR$ eliminaria **53,29%** do orçamento público, fundamentando a preservação integral dos 606 registros reais.

## Estrutura do Repositório
- `emendas.csv` — Base de dados bruta utilizada pelo notebook (carregada via URL pública `raw`).
- `MVP_Analise_de_Dados_e_Boas_Praticas.ipynb` — Notebook completo com diagnóstico, EDA, visualizações, pré-processamento (D1, D2, D3), conclusões e checklist.
- `README.md` — Documentação resumida do projeto e instruções de execução.

## Como Reproduzir
1. Abra o notebook diretamente no **Google Colab** (não requer credenciais nem arquivos locais, pois os dados são carregados diretamente deste repositório).
2. No menu superior, execute **Ambiente de execução > Executar tudo**.
