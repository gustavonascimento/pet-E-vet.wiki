##Especificação de Casos de Uso
##Versão <1.2>

###Histórico de Versões 
| Data  | Versão | Descrição                       | Responsável    |
|-------|--------|---------------------------------|----------------|
| 15/08 | 1.0    | Concepção do documento          | Rafael Rabetti |
| 16/08 | 1.1    | Desenvolvimento  dos tópicos    | Gustavo Moreira, Rafael Rabetti, Rudmar |
| 17/08 | 1.2    | Finalização do documento        | Rafael Rabetti |

##CASO DE USO UC01 - MANTER CLIENTE


	###Descrição: 
O sistema permitirá o cadastro, alteração e busca de clientes.

	###Ator principal: 
Administrador.

	###Pré-condições: 
Para realizar esse caso de uso, é necessário que o administrador esteja devidamente identificado.

	###Fluxo principal:
1- O administrador seleciona a opção Manter Cliente.
2- O sistema exibe a tela de Manter Cliente.
3- O administrador seleciona a opção desejada.**(FA01)(FA02)(FA03)**
4- É apresentado ao usuário a opção de manter um animal.**(Inclui UC03 - Manter Animal)**
5- O caso de uso é finalizado.

	###Fluxos Alternativos:
        ###FA01 - Cadastrar Cliente:
1- No passo 3 do fluxo principal, o administrador seleciona a opção Cadastrar Cliente.
2- É apresentado ao administrador o formulário de preenchimento para cadastro de clientes. **(RN01)**
3- O administrador preenche os campos.
4- O administrador confirma a inclusão.
5- O sistema valida os campos. **(FE01)**
6- O sistema salva as informações.

	###FA02 - Alterar Cliente:
1- No passo 3 do fluxo principal, o administrador seleciona a opção Alterar Cliente.
2- O sistema realiza o fluxo **(FA03)**
3- É apresentado ao administrador o formulário de preenchimento para alteração de clientes. **(RN01)**
4- O administrador preenche os campos.
5- O administrador confirma a alteração.
6- O sistema valida os campos. **(FE01)**
7- O sistema salva as informações.

	###FA03 - Buscar Cliente:
1- No passo 3 do fluxo principal, o administrador seleciona a opção Buscar Cliente.
2- É apresentado ao administrador o formulário de preenchimento para busca de clientes. **(RN01)**
3- O administrador preenche um ou mais campos a sua escolha.
4- O administrador seleciona a opção Buscar.
5- O sistema valida os campos. **(FE01)**
6- O sistema exibe o resultado da busca.

	###Fluxos de exceção:
	###FE01 - Validação de preenchimento:
Quando alguma informação recolhida é inválida, apresenta-se uma mensagem informando a ocorrência e reiniciando, assim, o caso de uso.

	###Regras de negócio:
	###RN01: Preenchimento de formulário e validação dos clientes:
A tabela a seguir apresenta os campos e suas respectivas validações.
