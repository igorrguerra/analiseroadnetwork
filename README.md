# 🛣️ Análise Topológica da Malha Viária da Pensilvânia

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1ST_nDwdlTcCyZ0kmYWg_N4BXaoDgvslJ#scrollTo=otZoB5yUsnrf)
*(Clique no botão acima para abrir e executar o código diretamente no navegador)*

## 📌 Sobre o Projeto
Este projeto tem como objetivo analisar a infraestrutura viária do estado da Pensilvânia (EUA) à luz da Teoria de Redes Complexas. A principal questão de pesquisa é: **Uma rede física, restrita pelo espaço bidimensional, obedece às mesmas leis topológicas de redes virtuais (como a Internet)?**

Para responder a isso, modelamos os dados como um Grafo Dirigido e Não-Ponderado, extraímos suas métricas estruturais e testamos o ajuste matemático da Lei de Potência (Power Law) para verificar a presença de propriedades de *Scale-Free* (Escala Livre).

## 📊 O Dataset
Os dados brutos foram extraídos do repositório oficial **Stanford Network Analysis Project (SNAP)**.
* **Rede:** `roadNet-PA`
* **Nós (Vértices):** Cruzamentos e interseções (Aprox. 1.08 M)
* **Arestas (Links):** Ruas e rodovias conectando as interseções (Aprox. 3.08 M)

## 🛠️ Tecnologias e Modelagem
* **Linguagem:** Python 3
* **Estrutura de Dados:** Biblioteca `algs4` (desenvolvida por Sedgewick & Wayne - Princeton). Utilizamos a classe `Digraph` otimizada com array de listas de adjacência para lidar com a natureza esparsa da rede em tempo $O(1)$.
* **Engenharia de Dados:** Implementação de *Two-pass parsing* para alocação segura de memória.
* **Análise Estatística:** Biblioteca `powerlaw` e `matplotlib` para visualização em escala Log-Log.

## 🔬 Principais Conclusões

1. **A Natureza Esparsa:** Com um grau médio de $\approx 2.8$ e densidade próxima a zero, comprovamos numericamente que malhas viárias são grafos extremamente esparsos.
2. **O Truncamento Espacial:** No gráfico Log-Log da distribuição de graus $P(k)$, observamos que a rede não possui a "cauda longa" (*fat tail*). O grau máximo atinge apenas $k=9$, despencando de forma abrupta.
3. **Rejeição do Modelo Scale-Free:** Ao aplicar o pacote `powerlaw`, obtivemos um erro de Kolmogorov-Smirnov (KS) elevado e um $X_{min}$ distorcido. Isso prova que a rede **não é de Escala Livre**. 
4. **O Veredito Físico:** Baseado na literatura de Barabási, concluímos que a malha viária é uma **Bounded Network (Rede Limitada)**. Diferente da Web, o espaço físico 2D impede a criação de "super-hubs" (ex: um cruzamento com milhares de avenidas). A topologia física rejeita categoricamente os modelos virtuais de crescimento infinito.

## 🚀 Como Reproduzir o Experimento
O código foi projetado para ser 100% reprodutível na nuvem, sem necessidade de baixar arquivos locais ou configurar ambientes.

1. Clique no botão **Open in Colab** no topo desta página.
2. No menu superior do Google Colab, vá em **Ambiente de execução** (Runtime).
3. Clique em **Executar tudo** (Run all).
4. O script fará o download automático do dataset do SNAP, instalará as bibliotecas necessárias, montará o grafo na memória e gerará todos os relatórios e gráficos.

---
*Projeto desenvolvido para a disciplina de Algoritmos / Grafos.*
