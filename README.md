# 📊 Dashboard de Performance - Call Center

Este projeto apresenta uma análise detalhada da eficiência operacional de um Call Center, transformando dados brutos em indicadores estratégicos (KPIs) para suporte à tomada de decisão.

![Dashboard Final] (Projeto_Dados_CallCenter.png)

## 🛠️ Tecnologias e Conceitos
* **Power BI**: Modelagem e visualização de dados.
* **DAX (Data Analysis Expressions)**: Criação de métricas personalizadas.
* **Lógica de Dados**: Conversão de tipos e tratamento de erros de divisão.

## 🚀 Desafios Técnicos Resolvidos
Como foco em engenharia de dados, apliquei os seguintes conceitos:
* **Normalização de Tempo**: Os dados originais de espera estavam no formato `DateTime`. Utilizei lógica DAX para converter esses valores em segundos inteiros, permitindo o cálculo matemático correto da média de tempo.
* **KPIs Dinâmicos**: Implementação de medidas para **Taxa de Atendimento** (89,07%) e **Taxa de Abandono** (10,93%), utilizando tratamento para evitar divisões por zero.

## 💡 Insights do Projeto
Através das visualizações, é possível identificar uma correlação direta onde picos no tempo médio de espera (acima de 1.000s) geram quedas críticas na taxa de atendimento, permitindo identificar gargalos operacionais específicos por ordem cronológica (Index).
