# Diagrama de Caso de Uso
![image](https://user-images.githubusercontent.com/82891214/169664462-dd2cbe1b-d987-4a78-bf85-740545782ca9.png)

# Dicionário de Dados
## Funcionário
| Dado| Tipo | Descrição |
| --- | --- | --- |
| Id | Int | Código de funcionário para identificação |
| Nome | Varchar | Nome completo do atendente |
| Cargo | Varchar | Função (Cozinheiro, Garçom) |
***
## Gerente
| Dado| Tipo | Descrição |
| --- | --- | --- |
| Id | Int | Código de funcionário para identificação |
| Nome | Varchar | Nome completo do atendente |
***
## Cliente
| Dado| Tipo | Descrição |
| --- | --- | --- |
| RG | Int | Código para identificação do cliente |
| Nome | Varchar | Nome completo do cliente |
| Data_Nascimento| Date | Data de nascimento do cliente |
***
## Músicas
| Dado | Tipo | Descrição |
| --- | --- | --- |
| Id_música | Int | Mesmo código de música das Configurações de Listagem de Músicas |
| Gênero | Varchar | Gênero a qual a música pertence |
| Nome_Artista | Varcha | Nome do Artista |
| Quant_tocada | Int | Quantidade de vezes que a música foi tocada |
| Frequência | float | Frequência que tal música é escolhida naquela semana em relação às outras |
***
## Configurações de alimentação
| Dado| Tipo | Descrição |
| --- | --- | --- |
| Id_sala | Varchar | Número da sala |
| Pedido | Int | Código do pedido |
| Valor| Float | Preço do produto |
***
## Configurações de reserva
| Dado| Tipo | Descrição |
| --- | --- | --- |
|Id_sala | Int | Número da sala |
|Id_solicitador |Int |Código para identificação do solicitador|
|Nome_solicitador |Varchar | Nome completo do solicitador|
|Data_reserva |Date | Data de agendamento da reserva|
|horario_reserva| Time |Horário de agendamento da reserva|
***
## Configurações de listagem de músicas
| Dado| Tipo | Descrição |
| --- | --- | --- |
| Id_música | Int | Código de identificação das Músicas |
| Nome_música | Varchar | Nome da música |
| Nome_Artista | Varcha | Nome do Artista |
***



