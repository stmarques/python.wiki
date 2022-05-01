## O que são variáveis

Variáveis são espaços na memória para a realização de operações. 

Exemplo: ``soma = valor1 + valor2``

Cada variável possui um endereço de memória, o nome atribuído a ela trata-se apenas de uma referência para o desenvolvedor. 

Ao estudar uma nova linguagem de programação, consulte sempre a documentação para verificar quais são os tipos de variáveis disponíveis.

## Atribuir variáveis

``variavel  =  "Olá, mundo!"``

``print (variavel)`` 

## Tipos de variáveis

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

## Exemplo 1:

`ano = 1989`

`nome = "Luke Skywalker"`

`saldo = 50.30`

`print(("O tipo da variável ano é {}".format (type(ano))))`

`print(("O tipo da variável nome é {}".format (type(nome))))`

`print(("O tipo da variável saldo é {}".format (type(saldo))))`

## Exemplo 2:

`nome = input ("Digite seu nome: ")`

`ano_nascimento = input ("Digite seu ano de nascimento: ")`

`ano_atual = input ("Digite o ano atual: ")`

`idade = int(ano_atual) - int(ano_nascimento)`

`print("Você tem", idade,"anos de idade.")`


