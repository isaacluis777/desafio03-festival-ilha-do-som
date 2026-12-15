# Desafio 03: O Mistério do Festival Ilha do Som

Análise de Ciência de Dados e Automação para investigar a causa raiz do prejuízo inesperado (~25%) na operação de bares e praça de alimentação do **Festival Ilha do Som** (São Luís/MA, 14 e 15 de novembro de 2026), cruzando registros de vendas por horário com os 49 relatos do público.

---

## Squad

* Isaac Luis Campos Moreira — Ciência de Dados
* Jônatas Galdino Louzada — Ciência de Dados
* Francivaldo da Silva Alves — Ciência de Dados
* Mayra Jamilly Silva Aguiar  — Ciência de Dados
* Nayra Giselle da Silva Oliveira — Automação e IA

## Ferramenta usada

* **Python** (`pandas`, `matplotlib`, `seaborn`, `scipy`) + **Google Sheets** (`planilha_squad.xlsx` pronta para importação).
* **Link da planilha do squad (Leitor):** https://docs.google.com/spreadsheets/d/1ZrF78sNmUZi6R30huPPb9kcfWBIhb7HTuceqyVz5NQo/edit?usp=sharing

---

## Como fizemos

1. **Tratamento das vendas (`dados/vendas_original.csv` → `dados/vendas_tratada.csv`):**
   * Padronização dos 4 setores (`bar central` → `Bar Central`, `Bar Principal` → `Bar Palco Principal`, `Praca de Alimentacao` → `Praça de Alimentação`) e das 4 faixas horárias (`16:00-18:00` → `16h - 18h`, etc.).
   * Remoção de **6 linhas duplicadas** (de **134** para **128** registros válidos) e conversão da coluna `valor_vendido` de texto (`"R$ 710,78"`) para número decimal.
   * Validação 100% aderente aos números de conferência do `LEIA-ME`: **R$ 225.993,47** em vendas totais e **339** transações recusadas.
2. **Preparação dos relatos (`dados/relatos.csv`):**
   * Extração da hora e classificação nas 4 faixas horárias a partir de `data_hora` (`dd/mm/aaaa às hh:mm`).
   * Filtro dos **39 relatos de problema** (`Fila`, `Estoque` e `Pagamento`) nos 4 pontos de venda, descartando os 8 elogios e 2 relatos classificados como `Outro`.
3. **Cruzamento e variação de vendas:**
   * Agrupamento somando os dois dias de festival (14/11 e 15/11) por `setor` e `faixa_horaria` (16 combinações) e cálculo da variação percentual em relação à faixa imediatamente anterior do mesmo local.
4. **Mapas de calor e diagnóstico:**
   * Geração dos mapas de calor de vendas e reclamações e aplicação do roteiro *"Do mapa ao ponto crítico"*, confirmando os achados com os indicadores operacionais (`estoque_zerado`, `transacoes_recusadas` e `caixas_abertos`).

---

## Mapas de Calor

### Mapa de Calor — Vendas por Setor e Faixa Horária
![Mapa de vendas](imagens/mapa_vendas.png)

### Mapa de Calor — Relatos de Problema por Setor e Faixa Horária
![Mapa de relatos](imagens/mapa_relatos.png)

### Análises Bônus — Evolução da Noite e Correlações
![Evolução das vendas ao longo da noite](imagens/grafico_vendas_noite.png)
![Correlação e distribuição de motivos](imagens/grafico_correlacao.png)

---

## Respostas às 3 Perguntas

### 1. Em qual horário e setor houve mais reclamação?
* **Horário com mais reclamações:** **20h - 22h**, concentrando **22 dos 39 relatos de problema (56,4%)** — mais do que todas as demais faixas somadas (`22h - 00h`: 10; `18h - 20h`: 7; `16h - 18h`: 0).
* **Setor com mais reclamações no total da noite:** **Bar Central**, com **12 relatos (30,8%)**, seguido de perto pela **Praça de Alimentação** (11 relatos, 28,2%), **Bar Palco Principal** (9 relatos, 23,1%) e **Bar Lagoa** (7 relatos, 17,9%).
* **Maior concentração em um único local e horário:** **Praça de Alimentação, 20h - 22h**, com **10 relatos de problema** (o dobro do segundo maior foco).

### 2. Qual foi o principal motivo das reclamações em cada local?

| Local | Principal Motivo | Estoque | Fila | Pagamento | Total |
|---|---|---:|---:|---:|---:|
| **Bar Central** | **Fila** | 4 | **5** | 3 | 12 |
| **Praça de Alimentação** | **Estoque** | **5** | 3 | 3 | 11 |
| **Bar Palco Principal** | **Pagamento** | 2 | 3 | **4** | 9 |
| **Bar Lagoa** | **Fila e Pagamento (empate)** | 1 | **3** | **3** | 7 |
| **Total Geral** | **Fila** | **12** | **14** | **13** | **39** |

### 3. Onde e quando as reclamações coincidem com a queda nas vendas (o que mais fez o festival perder dinheiro)?
Embora **Fila** seja a tag mais frequente no festival inteiro (14 relatos), o prejuízo financeiro concentra-se na **Praça de Alimentação entre 20h e 22h**, responsável por **43,1% de todo o faturamento do evento** (R$ 97.455,65 de R$ 225.993,47):
* Enquanto os três bares **cresceram de +66,8% a +91,8%** das 18h–20h para as 20h–22h, a **Praça de Alimentação sofreu uma queda brusca de -18,5%** (de **R$ 33.803,26** para **R$ 27.538,66**, perda direta de **R$ 6.264,60** apenas nessa transição), concentrando **10 relatos de problema** e média de **1,60 estrela**.
* O **principal motivo** no ponto crítico foi **Estoque** (**4 relatos** de `Estoque`, contra 3 de `Fila` e 3 de `Pagamento`), confirmado na base de vendas: **`estoque_zerado = Sim` em 100% dos 8 períodos** das 20h às 22h (e também em 100% das 22h às 00h, quando o faturamento caiu outros **-21,0%**). Os pratos de maior giro (arroz de cuxá, torta de camarão, peixe frito e caranguejo) esgotaram já às 20h–21h.
* **Agravante operacional:** às **21h00** dos dois dias ocorreu um apagão no sistema de pagamentos/fichas, elevando `transacoes_recusadas` de **9** (18h–20h) para **58** (20h–22h) — sendo **51 recusas só no horário das 21h00** —, além de queda no número de caixas abertos (de 6 para 4). A correlação entre `transacoes_recusadas` e relatos de Pagamento foi **$r = 0,94$**, e entre períodos com `estoque_zerado` e relatos de Estoque foi **$r = 0,83$**.

---

## Resumo (Contrato de Saída — Aba `Resumo`)

| Campo | Valor |
|---|---|
| `ponto_critico` | `Praça de Alimentação, 20h - 22h` |
| `principal_motivo` | `Estoque` |
| `qtd_relatos_ponto_critico` | `10` |
| `variacao_vendas` | `-18,5%` |
| `recomendacoes` | `1) Reforçar o estoque e criar reabastecimento programado às 19h30 na Praça de Alimentação (pratos regionais como arroz de cuxá, torta de camarão, peixe frito e caranguejo), onde 100% dos períodos entre 20h e 00h registraram estoque zerado e as vendas caíram -18,5% no pico (20h - 22h). 2) Implantar link de internet redundante (backup 4G/5G dedicado) e terminais de contingência para maquininhas, Pix e pulseiras cashless, sobretudo na Praça de Alimentação (58 recusas entre 20h e 22h, com apagão às 21h00 nos dois dias) e no Bar Palco Principal (94 recusas entre 20h e 00h). 3) Manter 100% dos caixas abertos nos horários de pico e separar filas de pagamento e retirada na Praça de Alimentação (onde os caixas caíram de 6 para 4 no pico) e no Bar Central (que operou com média de 2,25 caixas entre 18h e 20h e concentrou 12 reclamações).` |

---

## Recomendações para a Diretoria

1. **Planejamento e reposição de estoque na Praça de Alimentação (antes das 20h):** aumentar o estoque inicial em pelo menos 40% e instituir janela de reabastecimento obrigatório às 19h30 para itens âncora (arroz de cuxá, torta de camarão, peixe frito e caranguejo), evitando o cenário de 100% de períodos com `estoque_zerado = Sim` entre 20h e 00h e a queda de -18,5% no horário de pico.
2. **Redundância de conectividade e contingência de pagamento:** contratar link dedicado com failover 4G/5G e contingência offline para o sistema cashless/fichas e maquininhas, priorizando a Praça de Alimentação (58 transações recusadas das 20h às 22h, com colapso às 21h00 nos dois dias) e o Bar Palco Principal (94 transações recusadas entre 20h e 00h), onde a nota média das reclamações de pagamento chegou a **1,23 estrela**.
3. **Dimensionamento de caixas e separação de filas nos horários de pico:** proibir a redução de caixas entre 18h e 22h — garantindo 6 caixas ativos na Praça de Alimentação (que caiu para 4 no pico) e 4 caixas no Bar Central (que operou com média de 2,25 caixas das 18h às 20h e liderou reclamações totais com 12 registros) — além de separar fisicamente o fluxo de pagamento e retirada de pedidos.

---

## Achados Bônus

* **Média de estrelas:** **2,33★** no geral (49 relatos) e **1,79★** nos relatos de problema; **Pagamento** gerou a experiência mais severa (**1,23★**), seguido de **Estoque** (**1,92★**) e **Fila** (**2,21★**). Os elogios alcançaram **4,75★** (8 relatos).
* **Concentração de autores:** **49 autores distintos** para 49 mensagens (nenhum autor repetido), descartando viés de poucos usuários reclamando várias vezes.
* **Correlação reclamações × vendas:** correlação negativa moderada entre volume de relatos de problema e variação percentual de vendas (**$r = -0,35$**), reforçada por fortíssimas correlações operacionais entre `transacoes_recusadas` e relatos de Pagamento (**$r = 0,94$**) e entre períodos com `estoque_zerado` e relatos de Estoque (**$r = 0,83$**).
