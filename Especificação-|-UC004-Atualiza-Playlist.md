Nome: Ryan Marco Andrade dos Santos - TIA: 42080223

| Identificador | UC004 |
| --- | --- |
| Nome | Atualiza Playlist |
| Atores | Principal: Cliente <br> Secundário: M. Karaokê |
| Sumário | Permite o Cliente selecionar, adicionar e remover músicas da lista de reprodução, as quais serão tocadas pela Máquina. |
| Complexidade | Média |
| Regras de negócio | RN1, RN4 |
| Pré-condições | Acesso ao catálogo de músicas. |
| Pós-condições | Lista de reprodução atualizada com a Máquina tocando as músicas em ordem. |
| Pontos de inclusão | Não há |
| Pontos de exclusão | Não há |

## Fluxo Principal

| Ações dos atores | Ações do sistema |
| --- | --- |
| 1. Acessa Catálogo de Músicas. | 2. Mostra a lista de músicas disponíveis, com nome, artista, álbum e duração. |
| 3. Adiciona uma música para a lista de reprodução | 4. Cria a playlist e inclui a(s) músicas selecionadas lá ao mesmo tempo que envia a informação para a Máquina de Karaokê. |
| 5. A Máquina de Karaokê reproduz a(s) música(s). |  |

## Fluxos alternativos

#### Alterar uma lista de reprodução - Passo 1

> | Ações do ator | Ações do sistema |
> | --- | --- |
> | 1. Acessa a lista de reprodução | 2. Apresenta todas as músicas a serem reproduzidas na ordem |
> | 3. Permuta as músicas ou remove da lista | 4. Atualiza a lista com sua nova organização e retorna no Passo  |

#### Não há músicas a serem tocadas - Passo 5

> | Ações do ator | Ações do sistema |
> | --- | --- |
> |  | 5. O sistema informa que não há músicas a serem reproduzidas |
> |  | 6. retorna ao Passo 2. |