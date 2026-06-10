# Avaliação de Teste A/B e Auditoria de Funil de Conversão: Recommender System

## Descrição do Projeto
Este projeto foi desenvolvido com foco em Data-Driven Decision Making e Auditoria de Dados Experimentais para uma plataforma de e-commerce. O desafio consistiu em avaliar a viabilidade técnica e os resultados práticos de um novo sistema de recomendação (recommender_system_test). A análise envolveu uma profunda auditoria de qualidade na coleta de dados, mapeamento não-linear da jornada do usuário através de funis de conversão corporativos e a condução de testes de hipóteses estatísticas para determinar o impacto real da nova funcionalidade no faturamento e nas taxas de conversão do negócio.

---

## Tecnologias e Ferramentas Utilizadas
* **Linguagem:** Python
* **Análise e Manipulação de Dados:** Pandas e NumPy
* **Análise Estatística e Testes de Hipotheses:** SciPy (Módulo Stats) e Math
* **Visualização de Dados:** Matplotlib e Seaborn
* **Ambiente de Desenvolvimento:** Jupyter Notebook

---

## Pipeline de Dados e Metodologia

### 1. Auditoria de Qualidade e Saneamento dos Dados
* Conversão de atributos temporais registrados como formato de texto (object) para o tipo primitivo datetime, viabilizando cálculos cronológicos e filtragens avançadas.
* Investigação analítica de valores ausentes na base de eventos, constatando que os nulos na coluna de detalhes eram estruturais e condicionados unicamente ao evento de compra (purchase), validando a integridade da coleta.
* Saneamento e cruzamento de bases usando o método de pertencimento (.isin) para validar os critérios de isolamento do experimento.

### 2. Análise Estrutural e Temporal de Inconsistências Críticas
* Verificação de isolamento entre os grupos experimentais, garantindo a ausência de sobreposição direta de usuários entre as variantes A e B.
* Identificação de contaminação amostral por testes corporativos paralelos simultâneos, rastreando participantes impactados por ruídos externos ao experimento principal.
* Modelagem de distribuição diária de eventos para avaliar a homogeneidade da coleta, revelando um desbalanceamento volumétrico severo e uma queda abrupta de interações nos dias finais do teste.

### 3. Modelagem de Funil de Conversão Não-Linear
* Mapeamento do comportamento de usuários únicos através das etapas do produto digital: login, visualização de produto (product_page), adição ao carrinho (product_cart) e conclusão da compra (purchase).
* Cálculo da Taxa de Conversão Total (CR) e taxas de conversão passo a passo de forma agregada e segmentada por grupo experimental.
* Identificação de fluxos alternativos e atalhos de checkout rápido na plataforma, motivados pelo fato de o volume de compras superar o volume de acessos à página do carrinho.

### 4. Testes Estatísticos de Hipóteses (Z-Test)
* Aplicação de engenharia de atributos temporais para implementar uma janela de conversão móvel estrita, limitando a validade das ações a até 14 dias pós-inscrição do usuário.
* Implementação matemática do Teste Z de Proporções para amostras independentes com nível de significância de 5% (alpha = 0.05).
* Condução de testes de hipóteses estatísticas bicaudais para avaliar se a variante do novo sistema de recomendação atingiu a meta corporativa de expansão de faturamento.

---

## Principais Insights & Impacto de Negócio
* **Quebra da Linearidade:** A análise do topo do funil provou que o processo de vendas não é estritamente sequencial, revelando a existência de um mecanismo de compra rápida que ignora a revisão final do carrinho na plataforma.
* **Gargalo no Engajamento:** O principal ponto de fricção na jornada do cliente ocorre na transição inicial, onde mais de um terço dos usuários abandona o e-commerce logo após acessar a plataforma, antes mesmo de visualizar qualquer página de produto.
* **Desbalanceamento Crítico:** A auditoria revelou que o grupo de controle (Grupo A) acumulou quase o triplo de usuários ativos em relação ao grupo de teste (Grupo B), indicando uma falha na alocação automatizada e reduzindo o poder estatístico original da análise.
* **Queda Real de Conversão:** O teste estatístico Z de Proporções gerou um P-value de 0.0185, forçando a rejeição da hipótese nula e provando matematicamente que o novo sistema de recomendação piorou a performance da plataforma, reduzindo a conversão de compras de 31.74% para 27.62%.
* **Tomada de Decisão Decisiva:** Ao contrário das expectativas do produto, que estimavam uma alta de 10%, a evidência analítica forneceu embasamento seguro para a liderança **abortar imediatamente a implementação da ferramenta**, blindando a operação de perdas financeiras continuadas e preservando a receita base do e-commerce.

---

