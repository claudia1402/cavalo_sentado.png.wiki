Nome: Joyce Cui
***

### **Casos de Faz Pedido - Visão do Cliente**

| Identificador | UC003 |
| --- | --- |
| Nome | Faz Pedido |
| Atores| Principal: Cliente <br> Secundário: Atendente|
| Sumário | Permite que o cliente solicite comidas ou bebidas do estabelecimento |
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
| 1. Acessa cardápio | 2. Exibe o cardápio de alimentação |
| 3. Solicita itens do cardápio | 4. Adiciona itens no carrinho <br> 5. Exibe os itens solicitados
| 6. Confirma a solicitação | 7. Enviar pedido para Atendente <br> 8. Informa cliente a confirmação de preparo |

***
### **Fluxo alternativo**

Fluxo Alternativo - Passo 2 - Falha de exibição do cardápio

> | Ações do ator | Ações do sistema |
> | --- | --- |
> |  | 2. Cardápio em manutenção |

Fluxo Alternativo - Passo 4 - Inserção de itens

> | Ações do ator | Ações do sistema |
> | --- | --- |
> | 3. Alterar quantidade de itens do pedido | 4. Sistema continua no passo 5|

Fluxo Alternativo - Passo 5 - Falha na exibição do pedido

> | Ações do ator | Ações do sistema |
> | --- | --- |
> |  | 5. Sistema informa que não há nada adicionado <br> 6. Sistema continua no passo 3|

Fluxo Alternativo - Passo 6 - Cancelamento do pedido

> | Ações do ator | Ações do sistema |
> | --- | --- |
> | 7. Cliente solicita cancelamento do pedido | 8. Notifica o Atendente|

Fluxo Alternativo - Passo 7 - Falha no envio do pedido para Atendente

> | Ações do ator | Ações do sistema |
> | --- | --- |
> |  | 9. Sistema informa falha de envio do pedido <br> 10. Sistema continua no passo 6|