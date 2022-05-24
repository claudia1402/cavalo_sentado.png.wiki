Nome: João Pimenta
***

### **Casos de Controle de Fatura - Visão do Gerente**

| Identificador | UC006 |
| --- | --- |
| Nome | Controle de Fatura |
| Atores| Gerente |
| Sumário | Permitir que o gerente consulte informações a respeito da compra de consumíveis e de reservas pagas ou canceladas, no intervalo de tempo desejado. |
| Complexidade | Baixa |
| Regras de negócio | RN2, RN3, RN5 |
| Pré-condições | Deve haver compras de consumíveis disponibilizados pelo Karaokê ou pagamento das reservas feitas (podendo ser cancelada também).|
| Pós-condições | Informações de fatura são exibidas para o gerente. |
| Pontos de inclusão | Não há |
| Pontos de exclusão | Não há |

***

**Fluxo Principal**

| Ações do ator | Ações do sistema |
| --- | --- |
| 1. Gerente solicita acesso ao Controle de Fatura | 2. Sistema disponibiliza a seleção de datas para apresentar as faturas correspondentes. |
| 3. Gerente solicita o intervalo de datas desejado. | 4. Sistema disponibiliza as faturas de acordo com as datas escolhidas.|
***
**Fluxo alternativo**

- Fluxo Alternativo - Passo 2 - Não houve compra de consumíveis ou agendamentos pagos no período selecionado.

>| Ações do ator | Ações do sistema |
>| --- | --- |
>| 1. Gerente solicita acesso ao Controle de Fatura | 2. Sistema disponibiliza a seleção de datas para apresentar as faturas correspondentes. |
>| 3. Gerente solicita o intervalo de datas desejado. | 4. Sistema disponibiliza uma tela com a informação "Não houve faturas neste período." |