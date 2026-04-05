# 📊 Dashboard de Inteligência de Vendas Global (BI)

Este projeto apresenta um Dashboard interativo desenvolvido no **Power BI** para monitoramento e análise de performance de uma rede de varejo tecnológica com operações internacionais. O relatório consolida os dados de faturamento do primeiro trimestre de 2026, abrangendo cinco países estratégicos.

## 📌 Visão Geral do Dashboard

O objetivo principal deste dashboard é fornecer uma visão 360º das receitas, permitindo que gestores identifiquem tendências de consumo, a relevância de cada categoria de produto e o desempenho geográfico das filiais.



## 📈 Indicadores e Métricas (KPIs)

De acordo com o relatório analisado, os dados estão segmentados da seguinte forma:

### 1. Faturamento por Categoria (Market Share Interno)
Um gráfico de setores (Pizza/Rosca) que revela a dominância de produtos móveis no faturamento:
* **Mobile:** R$ 98,06 Mil (46,11%) - *Principal motor de receita.*
* **Hardware:** R$ 47,75 Mil (22,45%).
* **Periféricos:** R$ 40,89 Mil (19,23%).
* **Smart Home:** R$ 25,98 Mil (12,22%).

### 2. Análise Geográfica (Distribuição Global)
Mapa interativo utilizando **Microsoft Bing** para plotar a origem das vendas:
* **Países Monitorados:** Brasil, Estados Unidos, Portugal, Alemanha e Japão.
* **Funcionalidade:** Permite visualizar a densidade de faturamento em diferentes regiões e continentes de forma intuitiva.



### 3. Faturamento Total por País (Ranking)
Gráfico de colunas que compara a performance entre as nações:
* **Líder:** EUA (apresenta a coluna mais alta de faturamento).
* **Seguidores:** Portugal, Brasil, Alemanha e Japão, nesta ordem de relevância.

### 4. Evolução Mensal (Tendência Temporal)
Gráfico de barras horizontais que segmenta a receita pelos meses do primeiro trimestre de 2026:
* **Meses:** Janeiro, Fevereiro e Março.
* **Insight:** Monitoramento da constância de vendas e identificação de crescimento ou retração sazonal.

---

## 🛠️ Funcionalidades Técnicas e Interatividade

O arquivo foi estruturado para suportar análise exploratória de dados (EDA) através de:

* **Cross-Filtering:** Ao clicar em um país no gráfico de barras ou no mapa, todos os outros visuais (categorias e mensal) filtram-se automaticamente para refletir apenas os dados daquela localidade.
* **Tooltips Dinâmicos:** Ao passar o mouse sobre as categorias, o usuário tem acesso aos valores exatos e percentuais detalhados.
* **Escalabilidade:** O modelo está pronto para receber novos dados (através do arquivo `.pbit`), bastando atualizar a fonte de dados para que os gráficos se recalculem.

---

## 🚀 Como Utilizar o Projeto

1.  **Requisitos:** Possuir o **Power BI Desktop** instalado.
2.  **Conexão:** Ao abrir o modelo, conecte a fonte de dados (Excel/CSV) que contenha as colunas: `Data`, `País`, `Categoria` e `Faturamento`.
3.  **Visualização:** Navegue pelos filtros para obter insights específicos por região ou linha de produto.

