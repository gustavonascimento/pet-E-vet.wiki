##Documento de Visão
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
* Uma instância do animal é criada, com os atributos especificados pela sua regra de negócio. [RN]
* A instância do animal é salva.


###CO02

**Nome da operação:** Realizar Exame

Referência cruzada: Realizar Consulta

Pré-condições:
* O funcionário estar devidamente logado no sistema.
* O animal que necessitar de exames, através da consulta.

Pós-condições:
* Uma instância de exame é criada e atribuida ao seu animal, com os atributos especificados pela sua regra de negócio. 
* A instância do exame é salva.
