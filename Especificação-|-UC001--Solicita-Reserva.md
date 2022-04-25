Claudia Fiorentino Andrade
***
### **Casos de Solicita Reserva - Visão do Cliente**

| Identificador | UC001 |
| --- | --- |
| Nome | Solicita Reserva |
| Atores | Cliente (principal) |
| Sumário | Permitir o cliente solicitar o agendamento de uma reserva no estabelecimento do karaokê |
| Complexidade | alta |
| Regras de negócio | RN1,RN2,RN3 |
| Pré-condições | Formulário de agendamento da reserva exibido |
| Pós-condições | Informações de agendamento da reserva são armazenadas; Estado de confirmação de reserva registrada. |
| Pontos de inclusão | Um ponto (verifica disponibilidade) |
| Pontos de exclusão | Não há |

***
### **Fluxo Principal**

| Ações do ator | Ações do sistema |
| --- | --- |
| 1. Cliente acessa a área de agendamento de reserva | 2. Sistema disponibiliza formulário para agendamento  |
| 3. Cliente preenche formulário data, hora e sala da reserva, e o submete | 4. Sistema valida e armazena os dados <br/> 5. Sistema atualiza situação do cliente para “aguardando confirmação” <br/> 6. Sistema notifica gerente do agendamento <br/> 6. Sistema apresenta confirmação do envio do formulário <br/> Sistema atualiza situação do cliente para “aguardando confirmação |


***
### **Fluxo alternativo**

Fluxo Alternativo - Passo 4 - Dados inválidos ou não informados

> | Ações do ator | Ações do sistema |
> | --- | --- |
> |  | 4.  Sistema informa que existem campos do formulário inconsistentes e os marca vermelho <br/> 5. Sistema continua no passo 3 |

Fluxo Alternativo - Passo 4 - Falha ao concluir solicitação de reserva

> | Ações do ator | Ações do sistema |
> | --- | --- |
> |  | 4.  Sistema informa houve um erro ao concluir requerimento da reserva <br/> 5. Sistema continua no passo 3 |