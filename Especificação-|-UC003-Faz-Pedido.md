Especificação de Faz Pedido

Nome: Joyce Cui - TIA: 42017157
***

### **Casos de Faz Pedido - Visão do Cliente**

| Identificador | UC003 |
| --- | --- |
| Nome | Faz Pedido |
| Atores| Principal: Cliente <br> Secundário: Atendente|
| Sumário | Permite que o cliente solicite comida ou bebidas do estabelecimento |
| Complexidade | Baixa |
| Regras de negócio | RN1, RN5 |
| Pré-condições | Acesso ao Cardápio  |
| Pós-condições | Confirmação de Preparo |
| Pontos de inclusão | Não há |
| Pontos de exclusão | Não há |

***
### **Fluxo Principal**

| Ações do ator | Ações do sistema |
| --- | --- |
| 1. Acessa cardápio | 2. Exibe o cardápio |
| 3. Solicita pedidos | 4. Adiciona pedido no carrinho <br> 5. Exibe o pedido solicitado 
| 6. Confirma a solicitação | 7. Enviar pedido para Atendente <br> 8. Informa cliente a confirmação de preparo |

***
### **Fluxo alternativo**

Fluxo Alternativo - Passo 2 - Falha de exibição do cardápio

 | Ações do ator | Ações do sistema |
 | --- | --- |
 |  | 2. Cardápio em manutenção |

Fluxo Alternativo - Passo 4 - Falha na inserção do pedido

| Ações do ator | Ações do sistema |
| --- | --- |
|  | 3. Sistema informa que o pedido está adicionado <br> 4. Alterar quantidade do pedido <br> 5. Sistema continua no passo 5|

Fluxo Alternativo - Passo 5 - Falha na exibição do pedido

| Ações do ator | Ações do sistema |
| --- | --- |
|  | 6. Sistema informa que não há nada adicionado <br> 7. Sistema continua no passo 3|

Fluxo Alternativo - Passo 6 - Cancelamento do pedido

| Ações do ator | Ações do sistema |
| --- | --- |
| 7. Cliente solicita cancelamento do pedido | 8. Notifica o Atendente|

Fluxo Alternativo - Passo 7 - Falha no envio do pedido para Atendente

| Ações do ator | Ações do sistema |
| --- | --- |
|  | 8. Sistema informa falha de envio do pedido <br> 9. Sistema continua no passo 6|