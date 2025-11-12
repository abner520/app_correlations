🧠 QuantMesh • Correlação de Ativos

QuantMesh é um aplicativo desenvolvido por mim, com o objetivo de analisar a correlação entre diferentes ativos financeiros globais.
O projeto nasceu da necessidade de integrar, em uma única interface, indicadores macroeconômicos, commodities, índices e criptomoedas para facilitar a interpretação das relações entre mercados.

💡 Propósito do Projeto

Durante as análises macroeconômicas, é comum observar que ativos como ouro, dólar, juros e bolsa se movem em correlação direta ou inversa, refletindo o comportamento institucional e o fluxo de capital global.
O QuantMesh foi criado justamente para visualizar essas interações de forma intuitiva, auxiliando na leitura das dinâmicas entre diferentes classes de ativos.

A aplicação permite:

Visualizar como cada ativo se relaciona com os demais ao longo de um período definido.

Observar mudanças estruturais nas correlações entre commodities, índices e moedas.

Apoiar a tomada de decisão estratégica em operações macro e de hedge.

⚙️ Conceito e Desenvolvimento

O projeto foi desenvolvido em Python, com base em três pilares:

Coleta de Dados de Mercado
A integração com o Yahoo Finance fornece dados históricos de preços e taxas de mercado de ativos como:

Dólar (DX-Y.NYB)

Ouro (GC=F)

Títulos do Tesouro Americano (ZN=F, ^TNX, ^FVX, ZT=F)

Nasdaq 100 (^NDX)

Índice de Volatilidade (^VIX)

Bitcoin (BTC-USD)

Análise Estatística de Correlação
Os dados coletados são processados para construir matrizes de correlação, que permitem identificar graus de convergência ou divergência entre ativos ao longo do tempo.

Interface Visual Interativa
A aplicação foi desenvolvida com CustomTkinter, unindo design moderno e usabilidade fluida, apresentando gráficos dinâmicos e intuitivos que transformam dados em insights visuais.

🧩 Tecnologias Utilizadas

Python 3.x – linguagem base

CustomTkinter – interface gráfica moderna

pandas – tratamento e organização dos dados

yfinance – coleta automatizada de cotações

seaborn e matplotlib – geração dos gráficos de correlação

📊 Visualização

Abaixo estão demonstrações do app em funcionamento:

<p align="center">
<img 
    src="./Visual/pg1.png"
    width="100%"
/>
</p>
<p align="center">
  <img src="./Visual/pg4.gif" width="1000" />
</p>

⌨️ com ❤️ por [Abner Neyeska](https://github.com/abner520/Abner-Neyeska)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Abner%20Neyeska%20Ramirez-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/abner-neyeska-ramirez/)