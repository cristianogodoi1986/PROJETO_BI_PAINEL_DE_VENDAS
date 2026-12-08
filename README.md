# 📊 Painel de Vendas — Business Intelligence (Power BI)

### Dashboard interativo de faturamento, formas de pagamento, cancelamentos e performance por vendedor

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://www.microsoft.com/excel)
[![DAX](https://img.shields.io/badge/DAX-Data%20Analysis%20Expressions-0078D4?style=for-the-badge)](https://learn.microsoft.com/dax/)
[![Portfolio](https://img.shields.io/badge/Portfolio-BI%20%26%20Analytics-6366f1?style=for-the-badge)](https://github.com/cristianogodoi1986)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

> Projeto de **Business Intelligence** desenvolvido em **Power BI Desktop**, com foco em acompanhamento comercial: faturamento por período, comparação anual, mix de pagamento, cancelamentos e ranking de vendedores.

---

## 🖼️ Preview do dashboard

![Painel de Vendas BI](docs/screenshot-painel-vendas.jpg)

*Visão geral do painel com gauges de faturamento, comparativos anuais, filtros por vendedor e tabela de resumo de vendas.*

---

## 🎯 Problema de negócio

Áreas comerciais precisam responder com agilidade:

- Quanto faturamos em cada ano e nos últimos dias?
- Qual o impacto de cancelamentos sobre o faturamento?
- Quais formas de pagamento concentram o volume?
- Quais vendedores lideram em vendas e em cancelamentos?

Este painel consolida essas respostas em **uma única tela interativa**, com filtros e indicadores visuais prontos para reunião de resultados.

---

## ✨ O que o painel entrega

| Bloco | Conteúdo |
|--------|-----------|
| **Gauges de faturamento** | Indicadores por ano (2017–2019) com escala visual |
| **Comparativo diário** | Faturamento 2017 vs 2018 ao longo dos dias do mês |
| **Faturamento por ano** | Barras comparativas de volume anual |
| **Formas de pagamento** | Distribuição (dinheiro, cartão débito, PIX, crédito, etc.) |
| **Faturamento vs cancelado** | Proporção e impacto de cancelamentos |
| **Ranking por vendedor** | Faturado vs cancelado por vendedor |
| **Resumo de vendas** | Tabela (Nº fiscal, vendedor, pagamento, valores, data) |
| **Filtros interativos** | Segmentação por vendedor e valor da venda |
| **Últimos 10 dias** | Cartão de acompanhamento de curto prazo |

---

## 🛠️ Stack e habilidades demonstradas

| Tecnologia / prática | Uso no projeto |
|----------------------|----------------|
| **Power BI Desktop** | Modelo visual, relacionamentos e arquivo `.pbix` |
| **Excel (.xlsx)** | Fontes de dados de faturamento/metas por ano |
| **Modelagem de dados** | Bases anuais + arquivo de **de-para** (códigos → nomes) |
| **Tratamento de dimensões** | Vendedores e formas de pagamento padronizados |
| **KPIs comerciais** | Faturamento, cancelado, comparativos e percentuais |
| **Visualizações** | Gauges, barras, linhas, cartões e tabela |
| **UX de dashboard** | Layout dark, hierarquia visual e filtros no topo |

### Exemplo de de-para aplicado

O arquivo `DEPARA 2020.txt` documenta o mapeamento usado no modelo, por exemplo:

- códigos de vendedor → nome (ex.: `JLP` → JULIO)
- códigos de forma de pagamento → descrição (ex.: `1` → DINHEIRO, `3` → CARTÃO DÉBITO)

Isso demonstra preocupação com **qualidade de dados** e legibilidade para o usuário final do painel.

---

## 📁 Estrutura do repositório

```text
PROJETO_BI_PAINEL_DE_VENDAS/
├── PAINEL DE VENDAS.pbix      # Dashboard principal (Power BI)
├── 4_1_meta_2017.xlsx         # Base 2017
├── 4_1_meta_2018.xlsx         # Base 2018
├── 4_1_meta_2019.xlsx         # Base 2019
├── meta_2020.xlsx             # Base 2020
├── DEPARA 2020.txt            # Mapeamento códigos → descrições
├── docs/
│   └── screenshot-painel-vendas.jpg
├── README.md
├── LICENSE
└── .gitignore
```

---

## 🚀 Como abrir o projeto

1. Instale o [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (gratuito)
2. Baixe ou clone este repositório
3. Abra o arquivo **`PAINEL DE VENDAS.pbix`**
4. Se o Power BI pedir origem dos dados, selecione os `.xlsx` desta mesma pasta
5. Explore os filtros de **Vendedor** e os visuais do painel

> Mantenha o `.pbix` e as planilhas na **mesma pasta** para facilitar a atualização das fontes.

---

## 💼 Por que este projeto no portfólio

Este repositório evidencia capacidade de:

1. **Traduzir dados comerciais em decisões** — KPIs e comparativos acionáveis
2. **Entregar um painel completo** — visão macro + ranking + detalhe transacional
3. **Trabalhar com múltiplas fontes** — Excel por ano + regras de de-para
4. **Documentar a entrega** — README claro para recrutadores e gestores

Perfil alinhado a vagas de **Analista de BI**, **Analista de Dados**, **Business Intelligence** e apoio à **operação comercial**.

---

## 👤 Autor

**Cristiano de Godoi Franciscano**  
Business Intelligence · Análise de dados · Ferramentas de apoio à operação  

🔗 [github.com/cristianogodoi1986](https://github.com/cristianogodoi1986)

---

## 📄 Licença

Distribuído sob a licença [MIT](LICENSE).

---

⭐ Se este painel servir de referência de portfólio em Power BI, deixe uma **star** no repositório.
