By: Ryan Marco Andrade dos Santos

| Identificador | UC004 |
| --- | --- |
| Nome | Atualiza Playlist |
| Atores | Principal: Cliente |
| Sumário | Permite o Cliente selecionar, adicionar e remover músicas da lista de reprodução, as quais serão tocadas pela Máquina. |
| Complexidade | Média |
| Regras de negócio | RN1, RN4 |
| Pré-condições | Acesso ao catálogo de músicas. |
| Pós-condições | Lista de reprodução atualizada com a Máquina tocando as músicas em ordem. |
| Pontos de inclusão | Não há |
| Pontos de exclusão | Não há |

***
## Fluxo Principal

| Ações dos atores | Ações do sistema |
| --- | --- |
| 1. Solicita Catálogo de Músicas. | 2. Mostra a lista de músicas disponíveis, com nome, artista e duração. |
| 3. Solicita adição de uma música para a lista de reprodução | 4. Cria a playlist e incluindo a(s) música(s) selecionada(s) |
|  | 5. O software mostra e indica a música que está tocando e a lista de reprodução |

***
## Fluxos alternativos

Alterar uma lista de reprodução - Passo 5

> | Ações do ator | Ações do sistema |
> | --- | --- |
> | 1. Solicita a lista de reprodução | 2. Apresenta todas as músicas a serem reproduzidas na ordem |
> | 3. Permuta as músicas ou remove da lista | 4. Pergunta se o usuário tem certeza das alterações |
> | 5. Valida a permuta ou remoção | 6. Realiza a modificação necessária |
> |  | 7. Retorna ao Passo 5 |

Não há músicas a serem tocadas - Passo 5

> | Ações do ator | Ações do sistema |
> | --- | --- |
> |  | 5. O sistema informa que não há músicas a serem reproduzidas |
> |  | 6. retorna ao Passo 2 |

Busca por gênero musical - Passo 2

> |Ações do ator| Ações do sistema|
> | --- | --- |
> | 2. Seleciona a caixa de filtragem | 3. Apresenta todos os gêneros disponíveis |
> | 4. Seleciona o gênero desejado | 4. Mostra a lista de músicas disponíveis na ordem, filtradas por determinado gênero musical |
> |  | 5. retorna ao passo 2 |