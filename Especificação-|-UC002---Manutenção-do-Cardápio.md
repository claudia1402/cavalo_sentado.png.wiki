Nome: João Victor Ferreira Pimenta - TIA: 42005876
| Identificador | UC002 |
| --- | --- |
| Nome | Manutenção Cardápio |
| Atores | Gerente |
| Sumário | Permite que o gerente realize a alterações no cardápio. |
| Complexidade | Baixa |
| Regras de negócio | - |
| Pré-condições | Ter os planos de mudanças do cardápio |
| Pós-condições | Mudança efetiva do cardápio |
| Pontos de inclusão | Não há |
| Pontos de exclusão | Não há |

**Fluxo Principal**

| Ações do ator | Ações do sistema |
| --- | --- |
| 1. Acessa a área de manutenção do cardápio | 2. Disponibiliza as modificações que podem ser feitas |
| 3. Termina as modificações que deseja | 4. Confirma e atualiza o cardápio |

**Fluxo alternativo**

- Fluxo Alternativo - Passo 4- falha no acesso de armazenamento das alterações

| Ações do ator | Ações do sistema |
| --- | --- |
| 1. Acessa a área de manutenção do cardápio | 2. Disponibiliza as modificações que podem ser feitas |
| 3. Termina as modificações que deseja | 4. Não confirma as mudanças no cardápio devido falha ao acesso de armazenamento |
| 5. Realiza novamente as modificações desejadas | 6. Confirma e atualiza o cardápio |