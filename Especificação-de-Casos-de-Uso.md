##Especificação de Casos de Uso
##Versão <1.2>

###Histórico de Versões 
| Data  | Versão | Descrição                       | Responsável    |
|-------|--------|---------------------------------|----------------|
| 15/08 | 1.0    | Concepção do documento          | Rafael Rabetti |
| 16/08 | 1.1    | Desenvolvimento  dos tópicos    | Gustavo Moreira, Rafael Rabetti |
| 17/08 | 1.2    | Finalização do documento        | Rafael Rabetti |

###Sumário

[1. CASO DE USO UC01 - MANTER CLIENTE](#1-caso-de-uso-uc01---manter-cliente)

[2. CASO DE USO UC02 - MANTER FUNCIONÁRIO](#2-caso-de-uso-uc02---manter-funcion%C3%81rio)

[3. CASO DE USO UC03 - MANTER ANIMAL](#3-caso-de-uso-uc03---manter-animal)

[4. CASO DE USO UC04 - VISUALIZAR CONSULTAS](#4-caso-de-uso-uc04---visualizar-consultas)

[5. CASO DE USO UC05 - MARCAR CONSULTA](#5-caso-de-uso-uc05---marcar-consulta)

[6. CASO DE USO UC06 - DESMARCAR CONSULTA](#6-caso-de-uso-uc06---desmarcar-consulta)

[7. CASO DE USO UC07 - REALIZAR CONSULTA](#7-caso-de-uso-uc07---realizar-consulta)

[8. CASO DE USO UC08 - REALIZAR EXAME](#8-caso-de-uso-uc08---realizar-exame)

[9. CASO DE USO UC09 - VISUALIZAR HISTÓRICO DE CONSULTAS](#9-caso-de-uso-uc09---visualizar-hist%C3%93rico-de-consultas)

## **1. CASO DE USO UC01 - MANTER CLIENTE**

**Descrição:**

O sistema permitirá o cadastro, alteração e busca de clientes.

**Ator principal:** 

Administrador.

**Pré-condições:**

Para realizar esse caso de uso, é necessário que o administrador esteja devidamente identificado.

**Fluxo principal:**

1. O administrador seleciona a opção Manter Cliente.
2. O sistema exibe a tela de Manter Cliente.
3. O administrador seleciona a opção desejada. **(FA01)(FA02)(FA03)**
4. É apresentado ao usuário a opção de manter um animal. **(Inclui UC03 - Manter Animal)**
5. O caso de uso é finalizado.

**Fluxos Alternativos:**
**FA01 - Cadastrar Cliente:**

1. No passo 3 do fluxo principal, o administrador seleciona a opção Cadastrar Cliente.
2. É apresentado ao administrador o formulário de preenchimento para cadastro de clientes. **(RN01)**
3. O administrador preenche os campos.
4. O administrador confirma a inclusão.
5. O sistema valida os campos. **(FE01)**
6. O sistema salva as informações.

**FA02 - Alterar Cliente:**

1. No passo 3 do fluxo principal, o administrador seleciona a opção Alterar Cliente.
2. O sistema realiza o fluxo **(FA03)**
3. É apresentado ao administrador o formulário de preenchimento para alteração de clientes. **(RN01)**
4. O administrador preenche os campos.
5. O administrador confirma a alteração.
6. O sistema valida os campos. **(FE01)**
7. O sistema salva as informações.

**FA03 - Buscar Cliente:**

1. No passo 3 do fluxo principal, o administrador seleciona a opção Buscar Cliente.
2. É apresentado ao administrador o formulário de preenchimento para busca de clientes. **(RN01)**
3. O administrador preenche um ou mais campos a sua escolha.
4. O administrador seleciona a opção Buscar.
5. O sistema valida os campos. **(FE01)**
6. O sistema exibe o resultado da busca.

**Fluxos de exceção:**

**FE01 - Validação de preenchimento:**

Quando alguma informação recolhida é inválida, apresenta-se uma mensagem informando a ocorrência e reiniciando, assim, o caso de uso.

**Regras de negócio:**

**RN01: Preenchimento de formulário e validação dos clientes:**

A tabela a seguir apresenta os campos e suas respectivas validações.

| Campo              | Formato                                                                         | Valores                   | Obrigatoriedade |
|--------------------|---------------------------------------------------------------------------------|---------------------------|-----------------|
| ID                 |                                        -                                        | Automático e não editável | Sim             |
| Nome               |                                        -                                        |             -             | Sim             |
| Telefone           |                                  (XX)XXXXX-XXXX                                 |             -             | Sim             |
| E-mail             |                                  email@tal.com                                  |             -             | Sim             |
| Data de Nascimento |                                    DD/MM/AAAA                                   |             -             | Sim             |
| CPF                |                                  XXX.XXX.XXX-XX                                 |             -             | Sim             |
| Endereço           | Tipo, Logradouro, Número e ComplementoBairro, CEP,  Cidade/Município/Localidade |             -             | Sim             |
| Animal             |                                        -                                        |             -             | Sim             |

**Pós-condições:**

Ao final do caso de uso, a lista de clientes é alterada de acordo com a ação realizada.


## **2. CASO DE USO UC02 - MANTER FUNCIONÁRIO**

**Descrição:**

O sistema permitirá o cadastro, alteração, busca e remoção de funcionários.

**Ator principal:**

Administrador.

**Pré-condições:**

Para realizar esse caso de uso, é necessário que o administrador esteja devidamente identificado.

**Fluxo principal:**

1. O ator seleciona a opção Manter Funcionário.
2. O sistema exibe a tela de Manter Funcionário.
3. O administrador seleciona a opção desejada.**(FA01)(FA02)(FA03)(FA04)**
4. O caso de uso é finalizado.

**Fluxos Alternativos:**

**FA01 - Cadastrar Funcionário:**

1. No passo 3 do fluxo principal, o administrador seleciona a opção Cadastrar Funcionário.
2. É apresentado ao administrador o formulário de preenchimento para cadastro de funcionários. **(RN01)**
3. O administrador preenche os campos.
4. O administrador confirma a inclusão.
5. O sistema valida os campos. (FE01)
6. O sistema salva as informações.

**FA02 - Alterar Funcionário:**

1. No passo 3 do fluxo principal, o administrador seleciona a opção Alterar Funcionário.
2. O sistema realiza o fluxo **(FA03)**
3. É apresentado ao administrador o formulário de preenchimento para alteração de funcionário. **(RN01)**
4. O administrador preenche os campos.
5. O administrador confima a alteração.
6. O sistema valida os campos. **(FE01)**
7. O sistema salva as informações.

**FA03 - Buscar Funcionário:**

1. No passo 3 do fluxo principal, o administrador seleciona a opção Buscar Funcionário.
2. É apresentado ao administrador o formulário de preenchimento para busca de funcionário. **(RN01)**
3. O administrador preenche um ou mais campos a sua escolha.
4. O administrador seleciona a opção Buscar.
5. O sistema valida os campos. **(FE01)**
7. O sistema exibe o resultado da busca.

**FA04 - Remover Funcionário:**

1. No passo 3 do fluxo principal, o administrador seleciona a opção Remover Funcionário.
2. O sistema realiza o fluxo **(FA03)**
3. O administrador confirma a remoção.
4. O sistema salva as informações.

**Fluxos de exceção:**

**FE01 - Validação de preenchimento:**

Quando alguma informação recolhida é inválida, apresenta-se uma mensagem informando a ocorrência e reiniciando, assim, o caso de uso.

**Regras de negócio:**

**RN02: Preenchimento de formulário e validação dos funcionários:**

A tabela a seguir apresenta os campos e suas respectivas validações.

| Campo      | Formato        | Valores                              | Obrigatoriedade |
|------------|----------------|--------------------------------------|-----------------|
| ID         |        -       |       Automático e não editável      | Sim             |
| Nome       |        -       |                   -                  | Sim             |
| Telefone   | (XX)XXXXX-XXXX |                   -                  | Sim             |
| E-mail     |  email@tal.com |                   -                  | Sim             |
| CPF        | XXX.XXX.XXX-XX |                   -                  | Sim             |
| Atribuição |        -       | Médico(a) veterinário, Secretário(a) | Sim             |

**Pós-condições:**

Ao final do caso de uso, a lista de funcionários é alterada de acordo com a ação realizada.

## **3. CASO DE USO UC03 - MANTER ANIMAL**

**Descrição:**

O sistema permitirá o cadastro e remoção de animais que são vinculados à um cliente.

**Ator principal:**

Administrador.

**Pré-condições:**

Para realizar esse caso de uso, é necessário que o administrador esteja devidamente identificado.

**Fluxo principal:**

1. O ator seleciona a opção Manter Animal.
2. O sistema exibe a tela de Manter Animal.
3. O administrador seleciona a opção desejada.**(FA01)(FA02)**
4. O caso de uso é finalizado.

**Fluxos alternativos:**

**FA01 - Cadastrar Animal**

1. No passo 3 do fluxo principal, o administrador seleciona a opção Cadastrar Animal.
2. É apresentado ao administrador o formulário de preenchimento para cadastro de animais. **(RN03)**
3. O administrador preenche os campos.
4. O administrador confirma a inclusão.
5. O sistema valida os campos. **(FE01)**
6. O sistema salva as informações.

**FA02- Remover Animal**

1. No passo 3 do fluxo principal, o administrador seleciona a opção Remover Animal.
2. É apresentado ao administrador a lista de animais vinculada ao cliente.
3. O administrador seleciona o animal a ser removido.
4. O sistema salva as informações.

**Fluxos de exceção:**

**FE01 - Validação de preenchimento:**

Quando alguma informação recolhida é inválida, apresenta-se uma mensagem informando a ocorrência e reiniciando, assim, o caso de uso.

**Regras de negócio:**

**RN03: Preenchimento de formulário e validação dos animais:**

A tabela a seguir apresenta os campos e suas respectivas validações.

| Campo | Formato | Valores                   | Obrigatoriedade |
|-------|---------|---------------------------|-----------------|
| ID    |    -    | Automático e não editável | Sim             |
| Nome  |    -    |             -             | Sim             |
| Raça  |    -    |             -             | Sim             |
| Idade |    -    |             -             | Sim             |
| Sexo  |    -    |             -             | Sim             |

**Pós-condições:**

Ao final do caso de uso, a lista de animais é alterada de acordo com a ação realizada.

## **4. CASO DE USO UC04 - VISUALIZAR CONSULTAS**

**Descrição:**

Este caso de uso permite o administrador ter uma visão geral de todas as consultas marcadas, de forma cronológica.	

**Ator principal:**

Administrador.

**Pré-condições:**

Para realizar esse caso de uso, é necessário que o administrador esteja devidamente identificado.

**Fluxo Principal:**

1. É apresentado ao administrador uma visão geral das consultas e suas respectivas características e a opção de marcar uma consulta nova. **(RN01)(PE01)**
2. O administrador seleciona a consulta a qual ele deseja visualizar com mais detalhes.
3. A consulta é apresentada com mais detalhes. **(RN02)**
4. É apresentado ao administrador a opção de marcar ou desmarcar a consulta. **(PE01)(PE02)**
5. Caso de uso é encerrado.

**Regras de Negócio:**

**RN01 - Modelo de visualização das consultas:**

As consultas são mostradas em ordem cronológica, ou seja, organizadas de acordo com a data e horário em que foram marcadas. Nessa visualização são mostrados os seguintes itens:

* Data
* Horário
* Cliente
	
**RN02 - Detalhes de uma consulta:**

Quando o administrador selecionar a consulta para visualizá-la com mais detalhes, os seguintes itens são mostrados:

* Data
* Horário
* Nome do cliente
* Telefone do cliente
* Animal

**Pontos de extensão:**

**PE01 - Marcar Consulta:**

No passo 1 do fluxo principal, pode ser estendido o caso de uso “Marcar Consulta” para permitir ao administrador marcar uma consulta e assim adiocioná-la na visualização cronológica.

**PE02 - Desmarcar Consulta:**

No passo 4 do fluxo principal, pode ser estendido o caso de uso “Desmarcar Consulta” para permitir ao administrador a remoção da mesma se o cliente desejar.

**Pós-condições:**

Não se aplicam.

## **5. CASO DE USO UC05 - MARCAR CONSULTA**

**Descrição:**

Este caso de uso descreve como o proprietário será capaz de marcar consultas para os animais.

**Ator principal:**

Administrador.

**Pré-condições:**

Para realizar esse caso de uso, é necessário que o administrador esteja devidamente identificado. Além disso, deve haver um horário livre em uma data específica na ordem cronológica apresentada pelo caso de uso Visualizar Consulta.

**Fluxo principal:**

1. O administrador seleciona a opção Marcar Consulta.
2. O administrador seleciona o cliente que deseja marcar a consulta.
3. O administrador seleciona o animal que será atendido na consulta.
4. O caso de uso é encerrado.

**Pós-condições:**

A consulta marcada entra na ordem cronológica apresentada pelo caso de uso Visualizar Consulta.

## **6. CASO DE USO UC06 - DESMARCAR CONSULTA**

**Descrição:**

Este caso de uso descreve como o proprietário será capaz de desmarcar consultas para os animais.

**Ator principal:**

Administrador.

**Pré-condições:**

Para realizar esse caso de uso, é necessário que o administrador esteja devidamente identificado. Além disso, deve haver uma consulta previamente marcada visível na ordem cronológica apresentada pelo caso de uso Visualizar Consulta.

**Fluxo Principal:**

1. O administrador seleciona a consulta a qual será desmarcada.
2. O administrador seleciona a opção Desmarcar Consulta.
3. O administrador remove a consulta.
4. O sistema salva as informações.
5. O caso de uso é encerrado.

**Pós-condições:**

A consulta desmarcada é removida da ordem cronológica apresentada pelo caso de uso Visualizar Consulta.

## **7. CASO DE USO UC07 - REALIZAR CONSULTA**

**Descrição:**

Este caso de uso descreve como o funcionário será capaz de documentar o que foi realizado na consulta de maneira específica.

**Ator principal:**

Funcionário.

**Pré-condições:**

Para realizar esse caso de uso, é necessário que o funcionário esteja devidamente identificado e uma consulta deve estar marcada na data e no horário da realização do caso de uso.

**Fluxo principal:**

1. O ator seleciona a opção para realizar consulta.
2. O ator descreve a queixa do cliente sobre o animal.
3. Havendo necessidade de exames, o animal é encaminhado.**(PE01)**
4. O ator descreve o tratamento prescrito.
5. O sistema gera um relatório com o resumo da consulta e todos os serviços prestados ao animal. **(RN01)**
6. O caso de uso é finalizado.

**Pontos de Extensão:**

**PE01 - Realizar exames**

No passo 3 do fluxo principal, pode ser estendido o caso de uso “Realizar Exame” para que o funcionário realize algum exame clínico ou aplicação de vacinas.
	
**Regras de Negócio:**

**RN01 - Relatório da consulta:**

O relatório deve conter os seguintes itens:

* Cliente
* Animal
* Queixa
* Exames
* Vacinas (se necessário)
* Tratamento prescrito

**Pós-condições:**

Não se aplicam.

## **8. CASO DE USO UC08 - REALIZAR EXAME**
	
**Descrição:**

Este caso de uso descreve como o funcionário será capaz de documentar o que foi realizado nos exames.
	
**Ator principal:**

Funcionário.

**Pré-condições:**

Para realizar esse caso de uso, é necessário que o funcionário esteja devidamente identificado.
	
**Fluxo principal:**

1. O ator seleciona a opção de realizar exames.
2. É apresentado ao ator o formulário de realização de exames.**(RN04)**
3. O ator preenche o formulário.
4. O sistema valida os campos.**(FE01)**
5. O sistema salva as informações.
6. O caso de uso é encerrado

**Regras de Negócio:**

**RN04 - Preenchimento de formulário e validação dos animais:**

A tabela a seguir apresenta os campos e suas respectivas validações.

| Campo                | Formato    | Valores                                                     | Obrigatoriedade |
|----------------------|------------|-------------------------------------------------------------|-----------------|
| Data                 | DD/MM/AAAA |                              -                              | Sim             |
| Horário              |    HH:MM   |                              -                              | Sim             |
| Exame clínico        |      -     | Temperatura, mucosa, frequência cardíaca/respiratória, etc. | Sim             |
| Exame complementar   |      -     |           Hemograma, ultrassom, bioquímicos, etc.           | Não             |
| Aplicação de vacinas |      -     |                              -                              | Não             |

**Fluxos de exceção:**

**FE01 - Validação de preenchimento:**

Quando alguma informação recolhida é inválida, apresenta-se uma mensagem informando a ocorrência e reiniciando, assim, o caso de uso.

**Pós-condições:**

É gerado um relatório da consulta.

## **9. CASO DE USO UC09 - VISUALIZAR HISTÓRICO DE CONSULTAS**

**Descrição:**
O caso de uso permite uma visão de todas as consultas passadas de um animal e de seu cliente.

**Ator principal:**

Administrador e Funcionário.

**Pré-condições:**

Para realizar esse caso de uso, é necessário que o funcionário e/ou administrador esteja devidamente identificado.

**Fluxo principal:**

1. O ator seleciona a opção Visualizar Histórico de Consultas.
2. São dadas duas opções, visualizar histórico de consultas de um cliente ou de um animal. 
3. O ator seleciona a opção desejada. **(FA01)(FA02)**
4. É apresentado o histórico de consultas.
5.Caso de uso é encerrado.

**Fluxos Alternativos:**

**FA01 - Visualizar histórico de consultas de um cliente**

1. É apresentado o formulário de preenchimento para buscar o cliente desejado. **(RN01)**
2. O ator preenche um ou mais campos a sua escolha.
3. O ator seleciona a opção Buscar.
4. O sistema valida os campos. **(FE01)**
5. O sistema exibe o resultado da busca.
6. O ator seleciona a opção Histórico relacionado ao cliente buscado.

**FA02 - Visualizar histórico de consultas de um animal**

1. É apresentado o formulário de preenchimento para buscar o animal desejado. **(RN02)**
2. O ator preenche um ou mais campos a sua escolha.
3. O ator seleciona a opção Buscar.
4. O sistema valida os campos. **(FE01)**
5. O sistema exibe o resultado da busca.
6. O ator seleciona a opção Histórico relacionado ao animal buscado.

**Regras de Negócio:**

**RN01 - Preenchimento de formulário e validação dos clientes:**

A tabela a seguir apresenta os campos e suas respectivas validações.

| Campo              | Formato                                                                         | Valores                   | Obrigatoriedade |
|--------------------|---------------------------------------------------------------------------------|---------------------------|-----------------|
| ID                 |                                        -                                        | Automático e não editável | Sim             |
| Nome               |                                        -                                        |             -             | Sim             |
| Telefone           |                                  (XX)XXXXX-XXXX                                 |             -             | Sim             |
| E-mail             |                                  email@tal.com                                  |             -             | Sim             |
| Data de Nascimento |                                    DD/MM/AAAA                                   |             -             | Sim             |
| CPF                |                                  XXX.XXX.XXX-XX                                 |             -             | Sim             |
| Endereço           | Tipo, Logradouro, Número e ComplementoBairro, CEP,  Cidade/Município/Localidade |             -             | Sim             |
| 

**RN02 -  Preenchimento de formulário e validação dos animais:**

A tabela a seguir apresenta os campos e suas respectivas validações.

| Campo | Formato | Valores                   | Obrigatoriedade |
|-------|---------|---------------------------|-----------------|
| ID    |    -    | Automático e não editável | Sim             |
| Nome  |    -    |             -             | Sim             |
| Raça  |    -    |             -             | Sim             |
| Idade |    -    |             -             | Sim             |
| Sexo  |    -    |             -             | Sim             |

**Pós-condições:**

Não se aplicam.
