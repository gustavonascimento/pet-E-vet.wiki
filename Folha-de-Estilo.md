##Folha de estilo
##Versão <1.1>

###Histórico de Versões 

| Data  | Versão | Descrição                       | Responsável    |
|-------|--------|---------------------------------|----------------|
| 10/08 | 1.0    | Concepção do documento | Gustavo Moreira |
| 11/08 | 1.1    | Desenvolvimento  dos tópicos  e finalização  | Gustavo Moreira |
| 13/09 | 1.2    | Referências adicionadas  | Gustavo Moreira |

## 1. Introdução

O objetivo desta folha de estilo é padronizar todo e qualquer código do projeto, tanto código, quanto comentários.

## 2. Idioma

O idioma utilizado no código e nos commits deve ser o inglês.	

## 3. Arquivos

* O nome do arquivo deve ser escrito em inglês, sendo simples e significativo. Por exemplo: O nome do arquivo, deverá ser o nome da classe.
* A classes de testes deverão ser nomeadas com “Test”, antes do nome da classe que está sendo testada.
*A ordem das declarações deve ser: 
1. Pacote
2. Importações
3. Classe
4. Métodos

## 4. Comentários

* Os comentários devem ser descritos acima da expressão a que ele se refere. 
* Os comentários devem estar alinhados com a expressão a que ele se refere.
* Todos os comentários devem começar com a letra maiúscula e com um espaço após as barras duplas “//”.
* Comentários de apenas uma linha devem começar com duas barras “//”.
* Os comentários em bloco deverão começar com “/*” e ser finalizados com “*/”, e cada linha dentro do bloco deve conter  um “*”.

## 5. Classes
Os nomes das classes devem começar com letra maiúscula, caso uma classe contenha mais de uma palavra, a palavra seguinte, também deve iniciar com letra maiúscula. 

## 6. Variáveis

* As variáveis devem ser declaradas na seguinte ordem:
1. Públicas
2. Protegidas
3. Privadas

* As variáveis devem ser declaradas o mais tarde possível, apenas quando forem utilizadas. Exemplo: for(int i = 0; i < 10; i++).
* Deve ser evitado a conversão do tipo da variável.
* As variáveis devem ser escritas em minúsculo.
* Constantes deverão ser declaradas com letras maiúsculas e separadas por “_” no caso de palavras compostas.

## 8. Métodos

* Os nomes dos métodos devem ser significativos. Além de começarem com letra minúscula, porém no caso de nomes compostos, o nome seguinte deverá começar com a letra maiúscula. Exemplo: calculateAcount
* Não deve haver espaço entre o começo dos parênteses, para os parâmetros, e o final do nome do método.
* A estrutura do método deve estar entre chaves “{ …. }” e a chave que abre o método deve ser inserida na mesma linha da declaração do método, com um espaço depois do parênteses os quais fecham os parâmetros. Exemplo:
		public calculateAcount(int a, int b) {
		…….
		…….
		}
* Quando um método possuir mais de um parâmetro, eles deverão ser separados por uma vírgula seguida por um espaço. Exemplo: (int a, int b).

## 9. Estruturas condicionais (if/else e switch/case)

* Não deve haver espaço entre os parênteses dentro das estrutuas if/else.
* Sempre que utilizado a condicional if, um else deve ser utilizado, mesmo se não executar nenhuma função. Exemplo:
		esle {
			// Nothing to do
		}
* Todo case do switch, deve finalizar com um break.
* A final da condicional switch, deverá existir o default.

## 10. Estruturas de repetição (for, while e do/while)

* Não deve haver espaço entre as operações e os parênteses.
* Deverá haver espaço entre números e operados. Exemplo : for(int i = 0; i < 10; i++).
* O while, seguido da operação do, deverá ser escrito na mesma linha da última chave.
* Exemplos:
for(int i = 0; i < 10; i++) {
		………
		}
while(int i < banks.length) {
			……
			}
do {
			……
} while (int i < banks.length);

## 11. Tratamento de exceções (try/catch)

* Deve haver um espaço entre os parênteses e a operação try.
* O catch deverá ser iniciado na mesma linha em que as chaves do try serão finalizadas, com um espaço após a chave.
* Exemplo:
	try {
	……
	} catch (IOException e) {
	……
	} 

## 12. Arrays e Vetores

* Os colchetes deverão estar no final da declaração.
* Exemplo:
	private listOfBanks northBanks[ ];

## 13. Identação do código

* O template original do eclipse deve ser usado para a identação do tab.
* Deve ser usado um espaço após vírgulas, ponto e vírgula e chaves.
* Não deve existir espaço entre parênteses.
* A declaração das variáveis deverá ser separada por uma linha em branco do restante do código.
* Antes de comentários deve haver uma linha em branco.
* As chaves abertas e fechadas deverão estar identadas na mesma posição da declaração do método ou operação.Exemplo:
		public registerBank() {
		………
		}

## 14. Referências
https://docs.oracle.com/javase/7/docs/api/javax/swing/text/html/StyleSheet.html