# IAM
Rede Neural Multicamadas (MLP) com aprendizado por reforço construída 100% in-game (Vanilla Minecraft). Lógica processada via engine, sem arquivos de código tradicionais.

**Nota de Engenharia:** Este repositório documenta a arquitetura de um sistema executado nativamente dentro do motor do Minecraft. A IAM não utiliza arquivos de código tradicionais (.py, .js, .c). Toda a lógica, armazenamento em memória e processamento matemático operam através de estruturas de comandos e variáveis nativas da engine (scoreboards).

**Demonstração Prática e Funcionamento:** [Documentação em Vídeo no YouTube]([https://youtu.be/GGu_PixPlfc](https://youtu.be/GGu_PixPlfc?si=et_GZcxzLiw2XNcq))

## Visão Geral
Um sistema autônomo de Inteligência Artificial implementado do zero em um ambiente de execução com severas restrições computacionais (Minecraft Vanilla, 100% sem mods). O projeto consiste em uma Rede Neural Multicamadas (Multi-Layer Perceptron) arquitetada puramente através de lógica discreta.

## Arquitetura e Engenharia do Sistema

### 1. Processamento de Tensores e Forward Pass
O modelo processa parâmetros de entrada baseados em catalogação em tempo real (extração de features) e propaga esses dados através de múltiplas camadas de neurônios lógicos.
* Função de Ativação: Implementação manual de uma função ReLU (Rectified Linear Unit), garantindo que a rede consiga curvar sua lógica de decisão e solucionar problemas não-lineares durante a geração procedural.

### 2. Machine Learning e Backpropagation (Retropropagação)
O sistema não possui pesos estáticos. Ele aprende dinamicamente através de uma arquitetura de aprendizado por feedback (Reforço).
* Algoritmo customizado para calcular o gradiente de erro retroativo.
* O sistema navega da camada de saída (Output) de volta à camada de entrada (Input), ajustando automaticamente os Pesos (Weights) e Vieses (Biases).
* Distribuição proporcional de penalidades: neurônios que entregaram valores mais distantes do resultado esperado (erro) recebem correções matemáticas maiores.

### 3. Otimização e Contorno de Limitações de Engine
A restrição mais severa do ambiente de execução era a incapacidade do motor de processar números de ponto flutuante (floats), operando exclusivamente com inteiros.
* Solução Algorítmica: Desenvolvimento de um sistema de escalonamento matemático customizado. Os valores são multiplicados por fatores de 10, 100 ou 1000 antes das operações matriciais. Para evitar a perda de dados truncados na divisão, foi programada uma lógica de compensação de arredondamento (adição de fator médio antes da divisão final), garantindo precisão nas frações e na conservação dos dados durante o treinamento da rede.

## Fluxo de Dados (Pipeline)
1. Input / Feature Engineering: Parsing de inventários e conversão de arrays de itens em dados estruturados baseados em pesos semânticos.
2. Inferência (Rede Neural): Multiplicação dos tensores pelos pesos, adição de bias e passagem pela função ReLU.
3. Geração Procedural: Tradução da saída da rede (Output Layer) em chamadas de funções autônomas que combinam modelos estruturais e constroem arquiteturas complexas espacialmente no ambiente 3D.
