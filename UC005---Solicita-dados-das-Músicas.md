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
| Pós-condições | As informações são apresentadas como uma tabela |
| Pontos de inclusão | Não há |
| Pontos de extensão | 1 - Calcula Estatística |

***
### **Fluxo Principal**

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Acessa a página reservada aos dados | 2. Exibe uma tabela interativa com os dados principais e opções de estudos específicos |
| 3. Navega pela tabela |  |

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

Fluxo Alternativo 3 - Passo 3 - Deseja-se exportar os dados para um determinado tipo de arquivo
>| Ações do Autor | Ações do Sistema |
>| --- | --- |
>| 3. Solicita exportação dos dados | 4. Apresenta as opções disponíveis de exportação |
>| 4. Seleciona a opção desejada |  |
>| 5. Digita o nome do arquivo | 6. Gera o arquivo desejado com os dados que estão sendo apresentados na tela |
>|  | 7. Envia o arquivo gerado para o e-mail cadastrado do Gerente |
