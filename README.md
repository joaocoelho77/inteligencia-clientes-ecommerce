# Inteligência de clientes em e-commerce

Projeto 2 de **Mineração de Dados** (aprendizado não supervisionado).
Integrantes: João Pedro Coelho, Théo Henrique Seraphim e Kaique Munhoz.

Um ano de vendas de uma loja online britânica de presentes e decoração (base Online Retail II, UCI,
01/12/2010 a 09/12/2011, 541.910 linhas) transformado em decisões para marketing e operações. Cada bloco
responde a uma pergunta e termina numa ação:

| bloco | pergunta | técnica | resultado principal |
|---|---|---|---|
| Preparação | que linhas são vendas e como resumir cada cliente? | limpeza passo a passo, 6 atributos, log1p + padronização | 4.334 clientes; 3,6% das linhas descartadas |
| A | quem são os nossos clientes? | K-Means, Mean-Shift, Affinity Propagation | 4 segmentos estáveis; 16% dos clientes geram 64,5% do faturamento |
| B | como mostrar os clientes num mapa? | PCA e t-SNE | eixos "intensidade do relacionamento" e "jeito de comprar" (73,8% da variação) |
| C | quem foge do padrão? | z-score, Isolation Forest, LOF, One-Class SVM | grandes contas, atacado e estornos; sem evidência de fraude |
| D | o que oferecer junto? | Apriori e regras de associação | 60 regras (lift 5 a 18): variações da mesma coleção saem juntas |
| Bônus | que temas de compra existem? | aprendizado por dicionário | 8 temas para personalizar a vitrine |

## Arquivos

| arquivo | o que é |
|---|---|
| `Projeto2_JoaoPedro_Theo_Kaique.ipynb` | notebook com o código e as saídas, do CSV bruto à tabela achado → ação |
| `Relatorio_Executivo.pdf` | relatório executivo para marketing e operações (6 páginas) |
| `figuras/` | figuras gravadas pelo notebook e usadas no relatório |
| `requirements.txt` | versões das bibliotecas usadas na execução |

## Como executar

1. Coloque o CSV da base em `dados/vendas_online_2010_2011.csv` (a pasta `dados/` não é versionada).
2. Instale as dependências: `pip install -r requirements.txt`.
3. Abra o notebook e rode *Kernel → Restart & Run All* (cerca de 3 minutos).

Todos os métodos aleatórios usam `random_state=42`.

## Histórico

- **27/11/2026 — primeira versão completa:** todos os blocos resolvidos, relatório executivo e figuras.
- **03/12/2026 — revisão:** notebook documentado (capa, instruções, leitura dos resultados); teste de
  estabilidade do k; leitura das métricas internas e externas; interpretação da concordância entre
  detectores; teste da correção dos pedidos cancelados por inteiro; tabela de recomendação por produto;
  temas de compra cruzados com os segmentos; tabela achado → ação com área e prioridade; limitações.
