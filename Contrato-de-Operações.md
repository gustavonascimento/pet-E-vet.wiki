##Contrato de Operações
##Versão <1.0>

###Histórico de Versões 
| Data  | Versão | Descrição                       | Responsável    |
|-------|--------|---------------------------------|----------------|
| 30/08 | 1.0    | Concepção do documento          | Gustavo Moreira |

###CO01

**Nome da operação:** Cadastrar Animal

Referência cruzada: Cadastrar Cliente

Pré-condições:
* O proprietário estar devidamente logado como administrador do sistema.
* Um cliente deverá ter sido cadastrado, para ser atribuído um animal para o mesmo.

Pós-condições:
* Uma instância do animal é criada, com os atributos especificados pela sua regra de negócio.
* A instância do animal é salva.


###CO02

**Nome da operação:** Realizar Exame

Referência cruzada: Realizar Consulta

Pré-condições:
* O funcionário estar devidamente logado no sistema.
* O animal que necessitar de exames, através da consulta.

Pós-condições:
* Foi criada uma instância _e_ de exames.
* _e_ foi associada com o Animal corrente. 
* Os atributos de _e_ foram iniciados
* A instância do exame é salva.
