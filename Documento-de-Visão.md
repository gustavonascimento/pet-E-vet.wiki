##Documento de Visão
##Versão <1.1>

###Histórico de Versões 
| Data  | Versão | Descrição                       | Responsável    |
|-------|--------|---------------------------------|----------------|
| 15/08 | 1.0    | Concepção do documento          | Gustavo Moreira |
| 16/08 | 1.1    | Desenvolvimento  dos tópicos    | Gustavo Moreira, Rafael Rabetti |

###Sumário

[1. Introdução](#1-introdução)

[2. Posicionamento](#2-posicionamento)

>[2.1 Descrição do Problema](#21-descrição-do-problema)

>[2.2 Sentença de Posição do Produto](#22-sentença-de-posição-do-produto)

[3. Descrições dos Envolvidos e dos Usuários](#3-descrições-dos-envolvidos-e-dos-usuários)

>[3.1 Resumo dos Envolvidos](#31-resumo-dos-envolvidos)

>[3.2 Resumo dos Usuários](#32-resumo-dos-usuários)

>[3.3 Ambiente do Usuário](#33-ambiente-do-usuário)

>[3.4 Principais Necessidades dos Usuários ou dos Envolvidos](#34-principais-necessidades-dos-usuários-ou-dos-envolvidos)

>[3.5 Características](#35-características)

>[3.6 Alternativas e Concorrência](#36-alternativas-e-concorrência)

>>[3.6.1 Excel](#361-excel)

>>[3.6.2 VetWork](#362-vetwork)

[4 Visão Geral do Produto](#4-visão-geral-do-produto)

>[4.1 Perspectiva do Produto](#41-perspectiva-do-produto)

>[4.2 Suposições e Dependências](#42-suposições-e-dependências)

[5 Recursos do Produto](#5-recursos-do-produto)




##1. Introdução

Esse documento tem por objetivo apresentar os problemas, necessidades, características, requisitos funcionais, os usuários envolvidos e o ambiente no contexto de um sistema de gerência de uma clínica veterinária. Apresenta uma visão geral dos requisitos acordados com os _stakeholders_.

##2. Posicionamento

###2.1 Descrição do Problema

| ID                    | PB 1                                                                             |
|-----------------------|----------------------------------------------------------------------------------|
| O problema de         | Ineficiência no controle de agenda                                               |
| Afeta                 | Proprietário, funcionários e clientes                                            |
| Cujo impacto é        | Possível choque de horários e cancelamentos inesperados de serviços.             |
| Uma boa solução seria | Um sistema para gestão de agenda, que controle os horários de todos os afetados. |

| ID                    | PB 2                                                                                              |
|-----------------------|---------------------------------------------------------------------------------------------------|
| O problema de         | Ineficiência no controle de clientes e animais.                                                   |
| Afeta                 | Proprietário, funcionários e clientes.                                                            |
| Cujo impacto é        | Possível furto de animais e dificuldade na identificação dos clientes e seus respectivos animais. |
| Uma boa solução seria | Automatizar a identificação de clientes e animais.                                                |

| ID                    | PB 3                                                                                             |
|-----------------------|--------------------------------------------------------------------------------------------------|
| O problema de         | Falta de transparência na apresentação dos preços de serviços e produtos, além do valor cobrado. |
| Afeta                 | Proprietário, funcionários e clientes.                                                           |
| Cujo impacto é        | Má visibilidade do que e quanto está sendo cobrado por produtos, serviços e taxas.               |
| Uma boa solução seria | Melhorar visibilidade do preço de cada produto e serviço.                                        |

###2.2 Sentença de Posição do Produto

| Para                | Proprietários da VidaVet                                                                                                                                                     |
|---------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Que                 | Necessita de um melhor gerenciamento da sua agenda, clientes, animais e funcionários                                                                                         |
| O (nome do produto) | Pet e-Vet                                                                                                                                                                    |
| Que                 | Auxilia no cadastro e controle de clientes e animais. Além de promover um controle de caixa e gerenciamento da agenda tanto dos funcionários, quanto das consultas marcadas. |
| Ao contrário de     | Um software de planilha (como o MS Excel)                                                                                                                                    |
| Nosso produto       | Irá facilitar a gerência de uma clínica veterinária, promovendo o reconhecimento, cobrança e administração dos horários dos envolvidos junto a clínica                       |

##3. Descrições dos Envolvidos e dos Usuários

Nesta seção do documento, pretende-se apresentar os envolvidos e os usuários que farão a interação com a solução aqui descrita. Além disso, haverá uma apresentação geral sobre os papéis de cada envolvido, bem como uma descrição do mesmo.

Dessa forma, pretende-se estabelecer de forma clara quem é o beneficiado da aplicação, além de todos os envolvidos que não serão usuários diretos do sistema, mas que serão afetados pelo mesmo.

###3.1 Resumo dos Envolvidos

| Nome                        | Descrição                                                                    | Responsabilidades                                                                                                                                       |
|-----------------------------|------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| Equipe de Desenvolvimento   | Estudantes da Universidade de Brasília, da disciplina de Desenho de Software | Desenvolver o processo e aplicá-lo com o cliente VidaVet                                                                                                |
| Lucas Raya e Laura Caglioni | Proprietários da VidaVet                                                     | Auxiliar e validar a equipe de desenvolvimento na tarefa de desenvolver o software em todas as suas fases, e ao final de seu desenvolvimento, testá-lo. |
| Clientes                    | Clientes da VidaVet                                                          | .........                                                                                                                                               |
| Milene Serrano              | Orientadora do projeto                                                       | Monitorar e avaliar tanto o processo, quanto o produto                                                                                                  |

###3.2 Resumo dos Usuários

| Nome                     | Descrição                           | Responsabilidades                                                                                                                                                                                                   |
|--------------------------|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Proprietários da VidaVet | Usuários responsáveis pelo produto. | No sistema, os proprietários serão os administradores, podendo assim cadastrar clientes, animais e funcionários. Marcar consultas, atribuir consultas a funcionários e cadastrar os preços de serviços ou produtos. |

###3.3 Ambiente do Usuário

O software será implementado via web, sendo portanto possível a utilização pelos navegadores mais difundidos do mercado, entre eles:
* Google Chrome
* Internet Explorer 9 ou superior
* Microsoft Edge
* Mozilla Firefox
* Safari

###3.4 Principais Necessidades dos Usuários ou dos Envolvidos

| ID   | Necessidade                                                          | Prioridade | Preocupações                                                                                    | Solução Atual     | Soluções Propostas                                                                                                                   |
|------|----------------------------------------------------------------------|------------|-------------------------------------------------------------------------------------------------|-------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| NE01 | Controlar o horário das consultas e funcionários. disponíveis (PB01) | Alta       | Perda de confiabilidade na consultas marcadas                                                   | Agenda manuscrita | Um sistema capaz de marcar consultas e verificar quais funcionários estão disponíveis para realizá-las                               |
| NE02 | Controlar perfis de clientes e de seus respectivos animais. (PB02)   | Alta       | Falta de controle de clientes, resultando em uma gestão não eficiente de clientes e pagamentos. | Agenda manuscrita | Um sistema capaz de cadastrar clientes e animais, vincular o animal ao seu cliente e identificar os débitos dos clientes.            |
| NE03 | Controlar o custo dos,produtos e serviços oferecidos. (PB03)         | Alta       | A cobrança indevida de um produto ou serviço.                                                   | Agenda Manuscrita | Um sistema capaz de atribuir um preço aos produtos ou serviços oferecidos, além de vincular a cobrança à seu cliente correspondente. |

###3.5 Características

| ID   | Características                                                                            |
|------|--------------------------------------------------------------------------------------------|
| CA01 | O sistema será capaz de agendar consultas em um calendário. (NE01)                         |
| CA02 | O sistema será capaz de atribuir um funcionário para determinada consulta agendada. (NE01) |
| CA03 | O sistema será capaz de cadastrar clientes e seus respectivos animais. (NE02)              |
| CA04 | O sistema será capaz de identificar os débitos de cada cliente. (NE02)                     |
| CA05 | O sistema terá uma tabela de preços atribuídos a cada produto e serviço oferecido. (NE03)  |
| CA06 | O sistema será capaz de atribuir uma cobrança pelo serviço prestado à um cliente. (NE03)   |

###3.6 Alternativas e Concorrência

####3.6.1 Excel
Um software que permite a visualização e organização de dados, contendo ainda várias funções para serem utilizadas em cálculos, como por exemplo no cálculo do fluxo de caixa.

####3.6.2 VetWork
Software para gestão de clínicas veterinárias desenvolvida pela Totvs, porém essa solução consiste em uma solução paga.

##4. Visão Geral do Produto

###4.1 Perspectiva do Produto
O sistema deverá auxiliar na gestão e no controle de uma clínica veterinária que reportou problemas na agendamento de consultas, controle de donos e animais. Além de facilitar a visualização dos valores cobrados por serviços prestados e produtos vendidos.

A interface do sistema deve ser intuitiva e ergonômica para que qualquer um que possa ter contato com o sistema, seja dono ou funcionário consiga tenha acesso as funcionalidades de maneira simples, sempre aliado a segurança, o sistema deve também mitigar o acesso de pessoas mal-intencionadas possam prejudicar funcionários, donos ou outros usuários cadastrados.

###4.2 Suposições e Dependências

Por se tratar de um sistema web, algumas dependências devem ser atingidas para que o mesmo funcione corretamente:
* Dispositivo eletrônico com software de browser;
* Disponibilidade de servidores;
* Acesso à internet.

##5 Recursos do Produto

O software Pet e-Vet consta com as seguintes funcionalidades:
1. 	Gerenciamento de clientes: Esta funcionalidade permite a concepção e uma eventual edição dos clientes da clínica veterinária, para assim os animais podem ser atribuídos aos seus clientes.
2. 	Gerenciamento de animais: Esta funcionalidade visa a concepção e manutenção dos animais, permitindo que eles possam dispor de consultas, vacinas e produtos específicos.
3. 	Agendamento de horário: O sistema possui uma funcionalidade para atribuir consultas a horários livres da agenda de seus funcionários.
4. 	Gerenciamento de produtos e serviços: Esta funcionalidade permite a concepção e manutenção dos preços e descrições dos produtos e serviços oferecidos pela VidaVet.

