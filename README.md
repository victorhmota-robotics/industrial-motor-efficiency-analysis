# 📘 Análise Comparativa de Eficiência Energética em Motores de Indução Industriais: Impacto das Classes de Rendimento no Consumo e Custo Operacional

## 📌 Estrutura Ideal

### 🔹 Title

Este repositório contém um estudo aprofundado sobre a eficiência energética de motores de indução industriais, comparando as classes de rendimento IE2, IE3 e IE4 e analisando seu impacto no consumo de energia e nos custos operacionais. O projeto inclui simulações de dados, análises quantitativas e visualizações para demonstrar os benefícios financeiros da adoção de motores de alta eficiência.

### 🔹 Objective

O objetivo técnico deste estudo é quantificar a economia de energia e o retorno sobre o investimento (payback) ao substituir motores de indução de classes de eficiência inferiores (IE2) por motores de classes superiores (IE3 e IE4) em um cenário industrial típico. A pesquisa visa fornecer dados embasados para auxiliar na tomada de decisão sobre a modernização de parques industriais, destacando a importância do escorregamento, perdas e fator de potência.

### 🔹 Methodology

A metodologia envolveu a simulação de 200 cenários operacionais para um motor de indução trifásico de 11 kW, 4 polos, 60 Hz, operando 16 horas/dia, 300 dias/ano, com uma tarifa energética de R$ 0,70/kWh. Foram utilizados dados de rendimento, fator de potência e custos de aquisição para motores das classes IE2, IE3 e IE4, baseados em referências de mercado. Os cálculos incluíram potência elétrica consumida, consumo anual de energia, custo anual de operação e análise de payback. As variações de carga (50-100%), horas de operação (±20%) e tarifa (±10%) foram incorporadas para aumentar a robustez da análise.

### 🔹 Results

Os resultados demonstram que motores de classe IE4 apresentam um custo operacional anual significativamente menor em comparação com IE2 e IE3. A análise de Custo Total de Propriedade (TCO) ao longo de 10 anos revelou um tempo de payback de aproximadamente **4.4 anos** para a transição de um motor IE2 para um IE4. Após este período, o motor IE4 gera economia líquida substancial, comprovando que o investimento inicial é rapidamente compensado pela redução do consumo de energia. Gráficos comparativos de custo anual, curva de eficiência vs. carga e TCO ilustram claramente esses benefícios.

### 🔹 Industrial Impact

Este estudo oferece insights valiosos para a indústria, evidenciando que a modernização de motores para classes de eficiência superiores, como a IE4, não é apenas uma medida de sustentabilidade, mas uma estratégia economicamente viável. A redução do consumo de energia e dos custos operacionais, juntamente com um payback atrativo, torna a substituição de motores antigos por modelos IE4 uma decisão inteligente para empresas que buscam otimizar seus processos, reduzir despesas e contribuir para um futuro mais sustentável. A compreensão do impacto do escorregamento, perdas e fator de potência é crucial para maximizar a eficiência.

### 🔹 Tools Used

*   **Python:** Linguagem de programação principal para simulação e análise de dados.
*   **Pandas:** Biblioteca para manipulação e análise de dados.
*   **Matplotlib:** Biblioteca para criação de visualizações estáticas.
*   **Seaborn:** Biblioteca para visualizações estatísticas de dados.
*   **Jupyter Notebook:** Para a análise interativa e visualização dos resultados.

## 📂 Estrutura do Repositório

```
motor-efficiency-analysis/
│
├── README.md
├── data/
│   ├── motor_simulated_data.csv
│
├── notebooks/
│   ├── efficiency_analysis.ipynb
│
├── report/
│   ├── technical_report.pdf
│
├── images/
│   ├── efficiency_graph.png
│   ├── cost_comparison.png
│
└── references.md
```
