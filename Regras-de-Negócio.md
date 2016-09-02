##Documento de Visão
##Versão <1.0>

###Histórico de Versões 
| Data  | Versão | Descrição                       | Responsável    |
|-------|--------|---------------------------------|----------------|
| 19/08| 1.0    | Concepção do documento          | Rudmar |

## 1. Introdução

Este documento visa descrever todas as regras de negócio da clínica veterinária VidaVet.

### 1.1 Finalidade

Este documento define toda e qualquer regra que deve ser verdadeira para que o sistema atenda as necessidades dos usuários.

## 2. Regras de negócio

| Regra de negócio | Definição                                                                                                                                                                                |
|------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| RN 1             | A única pessoa capaz de cadastrar um funcionário deve ser o proprietário.                                                                                                                |
| RN 2             | A única pessoa capaz de alterar os preços de serviços e produtos deve ser o proprietário.                                                                                                |
| RN 3             | O relatório gerado contendo quanto foi cobrado por cada serviço e por cada produto utilizado de maneira detalhada em uma consulta para que possa ser disponibilizado para que o cliente. |
| RN 4             | Caso um funcionário já tenha uma consulta marcada em determinado horário, o sistema não pode permitir o agendamento de outra consulta para esse mesmo funcionário                        |
| RN 5             | Um animal não pode ser criado sem que pertença a um dono.                                                                                                                                |
| RN 6             | A agenda mostrada pelo sistema deve ser clara quanto aos horários já ocupados com consultas e horários livres.                                                                           |
| RN 7             | O histórico de um animal deve ser mostrado de maneira detalhada, especificando os serviços prestados, produtos e data da consulta.                                                       | 