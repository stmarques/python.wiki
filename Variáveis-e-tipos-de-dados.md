## O que são variáveis

Variáveis são espaços na memória para a realização de operações. 

Cada variável possui um endereço de memória, o nome atribuído a ela trata-se apenas de uma referência para o desenvolvedor. 

Ao estudar uma nova linguagem de programação, consulte sempre a documentação para verificar quais são os tipos de variáveis disponíveis.

### Comando para atribuição de variáveis

Para atribuir uma variável em Python, basta utilizar o sinal de igual, conforme os exemplos a seguir.

**Considerações:**

* As atribuições ocorrem da esquerda para direita;
* Ao declarar uma variável é preciso sempre atribuir um valor;
* Os nomes das variáveis devem começar com uma letra ou um underline, enquanto o restante podem ser letras, números ou underlines;
* Também é possível atribuir um valor único a várias de uma variável (veja o exemplo 3);

**Exemplo 1**

``variavel  =  "Olá, mundo!"``

``print (variavel)`` 

Saída:

`Olá, mundo!`

**Exemplo 2**

`nome = input ("Digite seu nome: ")`

`ano_nascimento = input ("Digite seu ano de nascimento: ")`

`ano_atual = input ("Digite o ano atual: ")`

`idade = int(ano_atual) - int(ano_nascimento)`

`print("Você tem", idade,"anos de idade.")`

**Exemplo 3**

`a = b = c = 1`

`print(a, b, c)`

Saída: 

`1 1 1`

## Tipos de dados

Ao atribuir uma variável, atribuímos um **valor** que será manipulado pelo programa. Os valores em Python são chamados de **objetos**. Os objetos são classificados em **classes** ou **tipos de dados**.  

Ao aprender uma linguagem é muito importante consultar a documentação para verificar quais são os tipos de variáveis disponíveis. 

**Tipos Básicos:**

• **int**: números inteiros = 1, 20, 1000

• **float:** números reais (ponto flutuante) = 7.5, 2.07, 50.29

• **complex:** número complexo = 4j, 5+2j, 15j

• **bool:** valores lógicos = true, false, 1, 0

• **string:** texto = "Bom dia", "x", "12", "f5"

**Obs.:** as _strings_ sempre aparecem envolvidas por aspas. 

### Função para identificação de variáveis

Por ser uma linguagem de tipagem dinâmica, o Python atribui automaticamente o tipo de cada dado declarado.
Portanto, utilize-se a função [_type_](https://docs.python.org/pt-br/3/library/functions.html#type) para retornar o tipo do dado. 

**Exemplo 1:**

**str (string): texto**

``valorString = "nome"``

``print(("valorString é uma variável do tipo {}".format(type(valorString))))``

**int: números inteiros**

``valorInt = 1``

``print(("valorInt é uma variável do tipo {}".format(type(valorInt))))``

**float: números reais (ponto flutuante)**

``valorFloat = 1.576``

``print(("valorFloat é uma variável do tipo {}".format(type(valorFloat))))``

**bool: valores booleanos true ou false (tipos lógicos)**

``valorBool = True``

``print(("valorBool é uma variável do tipo {}".format(type(valorBool))))``

Ver mais:

**complex: número complexo**

**valorComplex = 5gh**

**print(("valorComplex é uma variável do tipo {}".format(type(valorComplex))))**

**Exemplo 2:**

`ano = 1989`

`nome = "Luke Skywalker"`

`saldo = 50.30`

`print(("O tipo da variável ano é {}".format (type(ano))))`

`print(("O tipo da variável nome é {}".format (type(nome))))`

`print(("O tipo da variável saldo é {}".format (type(saldo))))`

## Referências: 

https://panda.ime.usp.br/pensepy/static/pensepy/02-Conceitos/conceitos.html

https://mange.ifrn.edu.br/python/aprenda-com-py3/capitulo_03.html

https://tdn.engpro.totvs.com.br/pages/viewpage.action?pageId=24347135

https://www.alura.com.br/artigos/o-que-sao-as-tipagens-estatica-e-dinamica-em-programacao?gclid=Cj0KCQjwvLOTBhCJARIsACVldV3hkCHZ1xtyC_1z0e6WtsK4REW8ACTODEn5vk6gKUQGfMGjZPW7r6kaAlIgEALw_wcB