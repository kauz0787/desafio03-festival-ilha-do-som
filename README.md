# Desafio 03: O Mistério do Festival Ilha do Som

Projeto de análise de dados e automação desenvolvido para investigar a causa raiz do prejuízo inesperado (~25%) na operação de bares e praça de alimentação do **Festival Ilha do Som** (dias 14 e 15/11/2026, em São Luís), cruzando os registros de vendas da produtora com os relatos do público coletados no site do evento.

---

## 1. Squad

| Integrante | Trilha | Papel / Entregas |
|---|---|---|
| **Kauã Cantanhêde Oliveira** | Ciência de Dados | Revisão e correção da limpeza de dados, análise completa em Python/Sheets, mapas de calor, bônus e documentação |
| **Lucas Reis Viana** | Ciência de Dados | Montagem da planilha do squad, limpeza, cruzamento de dados e suporte na análise |
| **Lucas Matos** | Ciência de Dados | Análise exploratória, validação dos números de conferência e revisão das recomendações |
| **Miriam Layse Maciel Jorge** | Ciência de Dados | Análise dos dados, validação dos resultados e revisão da entrega final |
| **Erick Marcos Pinheiro Lima** | Automação e IA | Coleta automática dos relatos via Make + IA e envio do e-mail final para o Diretor do Festival |
| **Italo dos Anjos dos Santos** | Automação e IA | Estruturação e validação da trilha de automação e integração com a planilha do squad |

---

## 2. Ferramenta usada

**Python** (`pandas`, `numpy`, `matplotlib`, `seaborn` e `scipy` em [`analise/analise.ipynb`](analise/analise.ipynb)) com integração completa à **Planilha do Squad no Google Sheets** ([`analise/planilha_squad.xlsx`](analise/planilha_squad.xlsx)) para o disparo automático do e-mail pela trilha de Automação.

---

## 3. Link da planilha do squad

- **Planilha do Squad (Google Sheets):** <https://docs.google.com/spreadsheets/d/1vbcDkcDcCU8q2UtW7f3H1R4vWGAeFlvqXc2UgV5THI0/edit?usp=sharing>
- **Permissão configurada:** `Qualquer pessoa com o link: Leitor`
- **Cópia completa em Excel no repositório:** [`analise/planilha_squad.xlsx`](analise/planilha_squad.xlsx) *(já com as correções em `Relatos`, `Vendas`, fórmulas de variação e mapas de calor em `Cruzamento` e o contrato de saída preenchido em `Resumo`).*

---

## 4. Como fizemos

1. **Tratamento das vendas (`Vendas`):**
   - Remoção das 6 linhas duplicadas da base original da produtora (`134` → `128` linhas).
   - Padronização dos 4 setores oficiais (`Bar Principal` → `Bar Palco Principal`; `Praca de Alimentacao` → `Praça de Alimentação`; `bar central` → `Bar Central`), das 4 faixas horárias (`16:00-18:00`, `18:00-20:00`, `20:00-22:00`, `22:00-00:00` → `16h - 18h`, `18h - 20h`, `20h - 22h`, `22h - 00h`) e da coluna `estoque_zerado` (`NÃO`/`SIM` → `Não`/`Sim`).
   - Conversão de `valor_vendido` (texto `"R$ ..."`) para valor numérico (`valor_numero`), totalizando **R$ 225.993,47** e **339 transações recusadas** (100% aderente aos números de conferência).
2. **Preparação dos relatos (`Relatos`):**
   - Padronização de `id_relato` (`001` a `049`) e `data_hora` (`dd/mm/aaaa às hh:mm`), extração da `hora` e classificação nas 4 faixas horárias (`16h - 18h`, `18h - 20h`, `20h - 22h`, `22h - 00h`).
   - Separação dos **39 relatos de problema** (`Fila`, `Estoque` e `Pagamento`) nos 4 pontos de venda a partir dos **49 relatos totais**.
3. **Cruzamento das bases e variação das vendas (`Cruzamento`):**
   - Consolidação de `valor_vendido`, `transacoes_recusadas`, `relatos_problema`, `relatos_estoque` e `media_estrelas` por `(setor, faixa_horaria)` (16 linhas, somando os dois dias do festival; `Bar Central, 16h - 18h` = **R$ 5.665,44**).
   - Cálculo da receita da faixa anterior (`venda_faixa_anterior`) e da variação percentual (`variacao`) em cada setor.
4. **Mapas de calor e ponto crítico:**
   - Geração dos mapas de calor bidimensionais (setor × faixa horária) para vendas e relatos de problema, identificando o ponto crítico onde a queda de vendas coincide com o maior volume de reclamações.
5. **Análises bônus:**
   - Mapa de calor da média de estrelas, verificação de concentração de relatos por autor (`49` autores únicos em `49` relatos), gráfico de evolução das vendas por horário e análise de correlação de Pearson.

---

## 5. Mapas de Calor

### Mapa de calor de vendas
![Mapa de vendas](imagens/mapa_vendas.png)

### Mapa de calor de relatos de problema
![Mapa de relatos](imagens/mapa_relatos.png)

### Gráficos Bônus

<details>
<summary>Ver análises bônus (média de estrelas, evolução da noite, autores e correlação)</summary>

- **Bônus 1 — Média de estrelas por setor e faixa horária:**
  ![Média de estrelas](imagens/bonus_media_estrelas.png)
- **Bônus 2 — Concentração por autor:** todos os **49 relatos** pertencem a **49 autores distintos** (máximo de 1 relato por autor), descartando viés de concentração em poucos reclamantes.
- **Bônus 3 — Gráfico da noite (vendas por faixa horária):**
  ![Vendas por horário](imagens/bonus_vendas_por_horario.png)
- **Bônus 4 — Correlação entre reclamações, transações recusadas e variação de vendas:**
  ![Correlação](imagens/bonus_correlacao.png)
  - `transacoes_recusadas` × `relatos_problema`: **r = 0,743** (`p = 0,0010`) — forte correlação positiva estatisticamente significativa.
  - `relatos_problema` × `variacao_pct`: **r = -0,355** (`p = 0,2576`) — tendência negativa alinhada à perda de receita nos picos de reclamação.

</details>

---

## 6. Respostas às 3 perguntas

1. **Em qual horário e setor houve mais reclamação?**
   - **Praça de Alimentação, entre 20h e 22h**, com **10 relatos de problema** (maior concentração pontual de todo o festival — 25,6% de todos os 39 relatos de problema).
   - Olhando por faixa horária agregada, **`20h - 22h`** concentrou **22 dos 39 relatos** (56,4%). No acumulado do festival por setor, o **Bar Central** somou **12 relatos** e a **Praça de Alimentação** somou **11 relatos**.

2. **Qual foi o principal motivo das reclamações em cada local?**
   - **Bar Central (12 relatos):** **Fila** (5 relatos — 41,7%; seguido por Estoque com 4 e Pagamento com 3).
   - **Praça de Alimentação (11 relatos):** **Estoque** (5 relatos — 45,5%; seguido por Fila com 3 e Pagamento com 3).
   - **Bar Palco Principal (9 relatos):** **Pagamento** (4 relatos — 44,4%; seguido por Fila com 3 e Estoque com 2).
   - **Bar Lagoa (7 relatos):** empate entre **Fila** (3 relatos — 42,9%) e **Pagamento** (3 relatos — 42,9%; Estoque teve 1).

3. **Onde e quando as reclamações coincidem com a queda nas vendas (ponto crítico — o que mais fez o festival perder dinheiro)?**
   - **Praça de Alimentação, entre 20h e 22h**: mesmo sendo o horário nobre do festival (quando os três bares ainda cresciam entre +66,8% e +91,8%), a Praça de Alimentação sofreu uma queda de **-18,5%** nas vendas em relação à faixa anterior (caindo de **R$ 33.803,26** em `18h - 20h` para **R$ 27.538,66** em `20h - 22h`, perda direta de **R$ 6.264,60**).
   - Essa queda coincide exatamente com o pico absoluto de **10 relatos de problema** (principal motivo: **Estoque**, com 4 relatos de ruptura de pratos e barracas fechando, somados a 3 relatos de Fila, 3 de Pagamento e **58 transações recusadas** — maior volume de recusas do evento — além de `estoque_zerado = Sim` em todos os intervalos a partir das 20h).

---

## 7. Resumo (Contrato de Saída — Aba `Resumo`)

| ponto_critico | principal_motivo | qtd_relatos_ponto_critico | variacao_vendas | recomendacoes |
|---|---|---:|---|---|
| Praça de Alimentação, 20h - 22h | Estoque | 10 | -18,5% | 1) Reforçar estoque e reposição às 19h30 na Praça de Alimentação... <br> 2) Redundância de conexão e maquininhas/terminais cashless reserva... <br> 3) Ampliar caixas no Bar Central (2 → 4+) a partir das 18h e separar filas... |

---

## 8. As 3 recomendações para a diretoria

1. **Reforçar o estoque e criar reposição programada às 19h30 na Praça de Alimentação** (com alerta de estoque mínimo para itens de maior giro como arroz de cuxá, camarão e caranguejo), evitando a ruptura que derrubou as vendas em **-18,5%** entre 20h e 22h.
2. **Garantir redundância de conexão (link dedicado + 4G/5G) e maquininhas/terminais cashless reserva nos horários de pico (20h-22h)**, reduzindo as transações recusadas na Praça de Alimentação (**58**), Bar Palco Principal (**51**) e Bar Central (**37**).
3. **Ampliar os caixas abertos de 2 para 4+ a partir das 18h no Bar Central e separar filas de compra e retirada nos bares e na Praça de Alimentação**, evitando desistências no início dos shows principais.
