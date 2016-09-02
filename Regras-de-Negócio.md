##Documento de Visão
##Versão <1.0>

###Histórico de Versões 
| Data  | Versão | Descrição                       | Responsável    |
|-------|--------|---------------------------------|----------------|
| 19/08| 1.0    | Concepção do documento          | Rudmar |
| 21/08| 1.0    | Definição das regras            | Rudmar |

## 1. Introdução

Este documento visa descrever todas as regras de negócio da clínica veterinária VidaVet.

### 1.1 Finalidade

Este documento define toda e qualquer regra que deve ser verdadeira para que o sistema atenda as necessidades dos usuários seguindo as normas processo que deve ser otimizado.

## 2. Regras de negócio

Administrador/Proprietário

| Regra de negócio | Definição                                                                                                                                                                                |
|------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| RN 1             | O único usuário capaz de cadastrar um funcionário deve ser o proprietário.                                                                                                                |
| RN 2             | O único usuário capaz de alterar os preços de serviços e produtos deve ser o proprietário.                                                                                                |
| RN 3             | O único usuário capaz de adicionar serviços e produtos deve ser o proprietário |
| RN 4             | O login do administrador deve ser dado através de uma senha contendo pelo menos 6 dígitos |
| RN 5             | O controle dos dias disponíveis na agenda para atendimento cabe ao proprietário |

Funcionário

| Regra de negócio | Definição                                                                                                                                                                                |
|------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| RN 6             | O login do funcionário deve ser feito através de senha contendo pelo menos 6 dígitos |
| RN 7             | O funcionário deve ser capaz de atribuir serviços e produtos a uma consulta |
| RN 8             | O funcionário deve ser capaz de gerar relatórios de produtos e serviços realizados em uma consulta |
| RN 9             | O funcionário deve ser capaz de cadastrar clientes ao sistema seguindo os parametros de Cadastro de clientes |
| RN 10            | O funcionário deve ser capaz de cadastrar animais ao sistema seguindo os parametros de Cadastro de animais|
| RN 11            | O funcionário deve ser capaz de agendar uma consulta |

Cliente

| Regra de negócio | Definição                                                                                                                                                                                |
|------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| RN 12             | O cliente pode verificar disponibilidades na agenda via web|
| RN 13             | O cliente pode agendar uma consulta em um horário disponível via web |

Cadastro de cliente

| Campo | Obrigatoriedade | Formato |
|-------|--------|---------------------------------|
| Nome | Sim    | Texto |
| CPF | Sim | Números com validação dos dígitos (000.000.000-00) |
| E-mail | Não | aaaaaaaaaaa@bbbbb.com.br |

Cadastro de animais

| Campo | Obrigatoriedade | Formato |
|-------|--------|---------------------------------|
| Nome | Sim    | Texto |
| Nome do dono | Sim | Texto |
| Raça | Sim    | Texto |

