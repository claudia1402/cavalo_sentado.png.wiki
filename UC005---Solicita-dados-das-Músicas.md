By: Ryan Marco Andrade dos Santos
***

### **Caso de Uso Solicita dados das Músicas - Visão do Gerente**

| Identificador | UC005 |
| --- | --- |
| Nome | Solicita Dados das Músicas |
| Atores | Principal: Gerente |
| Sumário | Disponibiliza uma série de dados acerca de cada música presente no catálogo |
| Complexidade | Média |
| Regras de Negócio | RN6, RN7 |
| Pré-condições | Dados dos últimos 7 dias disponíveis |
| Pós-condições | Um arquivo contendo os dados é exportado e enviado ao e-mail do Gerente |
| Pontos de inclusão | Não há |
| Pontos de extensão | 1 - Calcula Estatística |

***
### **Fluxo Principal**

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Acessa a página reservada aos dados | 2. Exibe uma tabela interativa com os dados principais |
| 3. Solicita exportação dos dados | 4. Apresenta as opções disponíveis de exportação |
|  | 5. Exige validação da senha do Gerente |
| 6. Informa a senha | 7. Verifica autenticação
|  | 8. Gera o arquivo desejado com os dados que estão sendo apresentados na tela |
|  | 9. Envia o arquivo gerado para o e-mail cadastrado do Gerente |

***
### **Fluxos Alternativos**

Fluxo Alternativo 1 - Passo 2 - Os dados de músicas novas ainda não foram calculados
>| Ações do Ator | Ações do Sistema |
>| --- | --- |
>|  | 2. Sistema informa que há pouca integridade nos dados |
>|  | 3. São apresentados os dados da semana anterior |
>|  | 4. Retorna no Passo 3 |

Fluxo Alternativo 2 - Passo 3 - Deseja-se um determinado estudo estatístico
>| Ações do Ator | Ações do Sistema |
>| --- | --- |
>| 3. Seleciona no topo da tela um determinado estudo gerado pelos dados | 4. Apresenta os dados requeridos |
>|  | 5. Retorna ao passo 3 |

Fluxo Alternativo 3 - Passo 3 - Deseja-se ordenar determinada variável
>| Ações do Ator | Ações do Sistema |
>| --- | --- |
>| 3. Seleciona a coluna a ser ordenada | 4. Ordena a coluna escolhida de acordo com o dado do maior para o menor ou vice-versa (ou pela ordem alfabética caso não seja numérico)|
>|  | 5. Retorna ao passo 3 |

Fluxo Alternativo 4 - Passo 7 - Senha recusada
>| Ações do Ator | Ações do Sistema |
>| --- | --- |
>|  | 8. Afirma que a senha está incorreta |
>|  | 9. Retorna ao passo 7 |

Fluxo Alternativo 5 - Passo 7 - Senha recusada mais de 3 vezes
>| Ações do Ator | Ações do Sistema |
>| --- | --- |
>|  | 8. Afirma que a senha foi inserida incorretamente |
>|  | 9. Bloqueia o acesso aos dados por 1 dia |