##Contrato de Operações
##Versão <1.0>

###Histórico de Versões 
| Data  | Versão | Descrição                       | Responsável    |
|-------|--------|---------------------------------|----------------|
| 30/08 | 1.0    | Concepção do documento          | Gustavo Moreira |
| 13/09 | 1.1    | Maior detalhamento dos contratos de operação           | Gustavo Moreira |

###CO01

**Nome da operação:** CadastrarAnimal()

Referência cruzada: Cadastrar Cliente

Pré-condições:
* O proprietário estar devidamente logado como administrador do sistema.
* Um cliente deverá ter sido cadastrado, para ser atribuído um animal para o mesmo.

Pós-condições:
* Foi criada uma instância _a_ de animal.
* _a_ foi associada com o cliente corrente.
* os atributos de _a_ foram iniciados.
* A instância do animal é salva.


###CO02

**Nome da operação:** RealizarExame()

Referência cruzada: Realizar Consulta

Pré-condições:
* O funcionário estar devidamente logado no sistema.
* O animal que necessitar de exames, através da consulta.

Pós-condições:
* Foi criada uma instância _e_ de exames.
* _e_ foi associada com o Animal corrente. 
* Os atributos de _e_ foram iniciados
* A instância do exame é salva.
