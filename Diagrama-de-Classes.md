# Diagrama de Classes de Domínio
| Nome | TIA |
| --- | --- |
| Claudia Fiorentino Andrade | 42005302 |
| João Victor Ferreira Pimenta | 42005876 |
| Joyce Cui | 42017157 |
| Ryan Marco Andrade dos Santos | 42080223 |

![image](https://user-images.githubusercontent.com/74517849/169722771-26813fde-24b8-4dde-8a97-07e443b5dfcc.png)
# Dicionário

## Classe Pessoa
Classe abstrata que detém os atributos base das classes filhas Cliente, Atendente e Gerente
| Atributos | Descrição |
| --- | --- |
| nome | Nome do indivíduo |
| cpf | CPF do indivíduo |

## Classe Cliente
Classe que herda atributos da classe Pessoa.

## Classe Atendente
Herda atributos de Pessoa e é responsável por atender o Cliente.

## Classe Gerente
Herda atributos de Pessoa e é responsável por administrar Reserva.

## Classe Pedido
Classe referente aos pedidos que um Cliente pode fazer e só existe caso haja Alimentos constituindo-a. Ela informa em qual sala aquele Pedido foi efetuado e o valor total do mesmo; além de ter acesso ao Nome do Cliente e seu CPF.
| Atributos | Descrição |
| --- | --- |
| Nº da Sala | Em qual Sala o Pedido será entregue |
| Total | Valor total do pedido |

## Classe Alimento
Classe contida em Pedido que descreve do que será constituído o Pedido. Nela há informações de qual produto foi requisitado e também sua quantidade em estoque.
| Atributos | Descrição |
| --- | --- |
| Nome | Nome do alimento que será apresentado no cardápio |
| Estoque | Quantidade de determinado alimento em estoque |

## Classe ItemPedido
Classe associativa da relação entre Pedido e Alimento que descreve as especificações para cada item solicitado.
| Atributos | Descrição |
| --- | --- |
| Quantidade| Indica número de itens pedidos |
| Preço | Quanto determinado alimento custa |

## Classe Música
Classe solicitada por Cliente que descreve as músicas disponíveis para escolha no Cavalokê
| Atributos | Descrição |
| --- | --- |
| Código | Identificador da música |
| Nome da música | Título que será apresentado no Catálogo de Músicas|
| Duração | O tempo que será apresentado no Catálogo de Músicas |
| Artista | O nome do artista que estará amostra no Catálogo de Músicas|
| Gênero | De qual estilo musical a música pertence; servirá para filtragem de música pelo gênero |

## Classe Reserva
Classe feita pelo Cliente que representa o agendamento de alguma Sala. Esta classe não pode existir sem a presença de uma Sala definida a ela.
| Atributos | Descrição |
| --- | --- |
| Dia | Dita o dia de ocupação da Sala |
| Horário | Dita o horário de ocupação da Sala |

## Classe Sala
É contida na Reserva e pode possuir várias delas.
| Atributos | Descrição |
| --- | --- |
| Nº da sala | Identificador de cada sala |
| Limite de pessoas | Quantidade máxima de Clientes na mesma sala |

