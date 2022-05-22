# Diagrama de Classes de Domínio
![image](https://user-images.githubusercontent.com/82891214/169717955-282b4b83-4590-49e6-920d-0409f332e756.png)
# Dicionário

## Classe Pessoa
Classe abstrata que detém os atributos base das classes filhas Cliente, Atendente e Gerente
| Atributos | Descrição |
| --- | --- |
| nome | Nome do indivíduo |
| cpf | CPF do indivíduo |

## Classe Cliente
Classe que herda atributos da classe Pessoa.
| Métodos | Descrição |
| --- | --- |
| pagamento(valor, total) | Realiza o pagamento do valor total de uma determinada forma, seja cartão de crédito, débito, dinheiro ou PIX|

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
Classe associativa da relação entre Pedido e Alimento que descreve as especificações para cada Alimento distinto pedido.
| Atributos | Descrição |
| --- | --- |
| Quantidade| Indica número de itens pedidos |
| Preço | Quanto determinado alimento custa |

| Métodos | Descrição |
| --- | --- |
| calcula_total(quantidade,preço) | Calcula o preço total de um conjunto de Alimentos semelhantes  |

## Classe Música
Classe solicitada por Cliente que descreve as músicas disponíveis para escolha no Cavalokê
| Atributos | Descrição |
| --- | --- |
| Código | Identificador da música |
| Nome da música | Título que será apresentado no Catálogo de Músicas|
| Duração | O tempo que será apresentado no Catálogo de Músicas |
| Artista | O nome do artista que estará amostra no Catálogo de Músicas|
| Gênero | De qual estilo musical a música pertence; servirá para filtragem de música pelo gênero |

## Classe Atendente
Herda atributos de Pessoa e é responsável por atender o Cliente.

## Classe Gerente
Herda atributos de Pessoa e é responsável por administrar Reserva. Possui métodos de acesso à Reserva e pode alterá-la.
| Métodos | Descrição |
| --- | --- |
| cancela_reserva() | Método público que permite o Gerente excluir um objeto de Reserva |
| remarca_reserva() | Método público que permite o Gerente alterar o dia e o horário de uma determinada Reserva |

## Classe Reserva
Classe feita pelo Cliente que representa o agendamento de alguma Sala. Esta classe não pode existir sem a presença de uma Sala definida a ela.
| Atributos | Descrição |
| --- | --- |
| Dia | Dita o dia de ocupação da Sala |
| Horário | Dita o horário de ocupação da Sala |

| Métodos | Descrição |
| --- | --- |
| altera_dia() | Método que permite acesso e modificação do atributo Dia |
| altera_horário() | Método que permite acesso e modificação do atributo Horário |

## Classe Sala
É contida na Reserva e pode possuir várias delas.
| Atributos | Descrição |
| --- | --- |
| Nº da sala | Identificador de cada sala |
| Limite de pessoas | Quantidade máxima de Clientes na mesma sala |

