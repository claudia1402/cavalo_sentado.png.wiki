By: Ryan Marco Andrade dos Santos
***

### **Caso de Uso Solicita dados das Músicas - Visão do Gerente**

| Identificador | UC005 |
| --- | --- |
| Nome | Estatísticas de Música |
| Atores | Principal: Gerente |
| Sumário | Disponibiliza uma série de dados acerca de cada música presente no catálogo |
| Complexidade | Média |
| Regras de Negócio | RN6, RN7 |
| Pré-condições | Dados dos últimos 7 dias disponíveis |
| Pós-condições | Os dados são apresentadas ao Gerente com sugestões dos temas mais escolhidos, menos escolhidos, música mais escutada e possíveis tendências para as próximas semanas |
| Pontos de inclusão | Não há |
| Pontos de exclusão | Não há |

***
### **Fluxo Principal**

| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Acessa a página reservada aos dados | 2. Exibe uma tabela interativa com os dados principais |
| 3. Seleciona a estatística desejada | 4. Apresenta os dados requisitados |
| 5. Solicita exportação dos dados para um determinado tipo de arquivo | 6. Gera o arquivo desejado com os dados que estão sendo apresentados na tela |
|  | 7. Envia o arquivo gerado para o e-mail do Gerente |

***
### **Fluxos Alternativos**

Fluxo Alternativo - Passo 2 - Os dados ainda não foram calculados
>| Ações do Ator | Ações do Sistema |
>| --- | --- |
>|  | 2. Sistema informa que há pouca integridade nos dados |
>|  | 3. São apresentados os dados brutos sem a opção de exportação |