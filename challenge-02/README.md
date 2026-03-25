# Desafio da semana #2

Nesse exercício, você está livre para escolher os nomes para suas variáveis e funções! :smile:

```js
// Crie uma função que receba dois argumentos e retorne a soma dos mesmos.
 function soma(x,y){
| var x = 4;
| var y = 6;
| return x + y;
| }
soma() 

// Declare uma variável que receba a invocação da função criada acima, passando dois números quaisquer por argumento, e somando `5` ao resultado retornado da função.
 if (calc === 5 || calc ===10){
| calc = soma() + 5;
| }

// Qual o valor atualizado dessa variável?
15

// Declare uma nova variável, sem valor.
var teste;

/*
Crie uma função que adicione um valor à variável criada acima, e retorne a string:
    O valor da variável agora é VALOR.
Onde VALOR é o novo valor da variável.
*/
> function valor(teste){
| teste = 55;
| return 'O valor da variável agora é ' + teste;
| }

// Invoque a função criada acima.
valor()

// Qual o retorno da função? (Use comentários de bloco).
/* 'O valor da variável agora é 55'*/

/*
Crie uma função com as seguintes características:
1. A função deve receber 3 argumentos;
2. Se qualquer um dos três argumentos não estiverem preenchidos, a função deve retornar a string:
    Preencha todos os valores corretamente!
3. O retorno da função deve ser a multiplicação dos 3 argumentos, somando `2` ao resultado da multiplicação.
*/
 function argumentos(a, b, c){
| if(a === null || a === undefined || a === '' ||
|    b === null || b === undefined || b === '' ||
|    c === null || c === undefined || c === ''){
| return 'Preencha todos os valores corretamente!'
| }
| else{
| return a * b * c + 2;
| }
| }

// Invoque a função criada acima, passando só dois números como argumento.
 function argumentos(a, b, c){
| var a = 1;
| var b = 2;
| if(a === null || a === undefined || a === '' ||
|    b === null || b === undefined || b === '' ||
|    c === null || c === undefined || c === ''){
| return 'Preencha todos os valores corretamente!'
| }
| else{
| return a * b * c + 2;
| }
| }

// Qual o resultado da invocação acima? (Use comentários para mostrar o valor retornado).

'Preencha todos os valores corretamente!'

// Agora invoque novamente a função criada acima, mas passando todos os três argumentos necessários.
 function argumentos(a, b, c){
| var a = 1;
| var b = 2;
| var c = 5;
| if(a === null || a === undefined || a === '' ||
|    b === null || b === undefined || b === '' ||
|    c === null || c === undefined || c === ''){
| return 'Preencha todos os valores corretamente!'
| }
| else{
| return a * b * c + 2;
| }
| }

// Qual o resultado da invocação acima? (Use comentários para mostrar o valor retornado).
12

/*
Crie uma função com as seguintes características:
1. A função deve receber 3 argumentos.
2. Se somente um argumento for passado, retorne o valor do argumento.
3. Se dois argumentos forem passados, retorne a soma dos dois argumentos.
4. Se todos os argumentos forem passados, retorne a soma do primeiro com o segundo, e o resultado, dividido pelo terceiro.
5. Se nenhum argumento for passado, retorne o valor booleano `false`.
6. E ainda, se nenhuma das condições acima forem atendidas, retorne `null`.
*/
> function argumento(x,y,l){
 if( x !== undefined && y === undefined && l === undefined){
 return x;
 }
  else if( x === undefined && y !== undefined && l === undefined){
  return y;
 }
  else if( x === undefined && y === undefined && l !== undefined){
  return l;
 }
  else if( x !== undefined && y !== undefined && l === undefined){
  return x + y;
  }
  else if( x !== undefined && y === undefined && l !== undefined){
  return x + l;
  }
  else if( x === undefined && y !== undefined && l !== undefined){
  return y + l;
  }
  else if( x !== undefined && y !== undefined && l !== undefined){
  return (x + y) / l;
  }
  else if( x === undefined && y === undefined && l === undefined){
  return false;
  }
  else{
 return null
 }
 }

// Invoque a função acima utilizando todas as possibilidades (com nenhum argumento, com um, com dois e com três.) Coloque um comentário de linha ao lado da função com o resultado de cada invocação.
function argumento(x,y,l){
| if( x !== undefined && y === undefined && l === undefined){
| return x;
| }
|  else if( x === undefined && y !== undefined && l === undefined){
|  return y;
| }
|  else if( x === undefined && y === undefined && l !== undefined){
|  return l;
| }
|  else if( x !== undefined && y !== undefined && l === undefined){
|  return x + y;
|  }
|  else if( x !== undefined && y === undefined && l !== undefined){
|  return x + l;
|  }
|  else if( x === undefined && y !== undefined && l !== undefined){
|  return y + l;
|  }
|  else if( x !== undefined && y !== undefined && l !== undefined){
|  return (x + y) / l;
|  }
|  else if( x === undefined && y === undefined && l === undefined){
|  return false;
|  }
|  else{
| return null
| }
| }
argumento() // false

function argumento(x,y,l){
| var x = 10;
| if( x !== undefined && y === undefined && l === undefined){
| return x;
| }
|  else if( x === undefined && y !== undefined && l === undefined){
|  return y;
| }
|  else if( x === undefined && y === undefined && l !== undefined){
|  return l;
| }
|  else if( x !== undefined && y !== undefined && l === undefined){
|  return x + y;
|  }
|  else if( x !== undefined && y === undefined && l !== undefined){
|  return x + l;
|  }
|  else if( x === undefined && y !== undefined && l !== undefined){
|  return y + l;
|  }
|  else if( x !== undefined && y !== undefined && l !== undefined){
|  return (x + y) / l;
|  }
|  else if( x === undefined && y === undefined && l === undefined){
|  return false;
|  }
|  else{
| return null
| }
| }
argumento() // 10;

function argumento(x,y,l){
| var x = 10;
| var y = 20;
| if( x !== undefined && y === undefined && l === undefined){
| return x;
| }
|  else if( x === undefined && y !== undefined && l === undefined){
|  return y;
| }
|  else if( x === undefined && y === undefined && l !== undefined){
|  return l;
| }
|  else if( x !== undefined && y !== undefined && l === undefined){
|  return x + y;
|  }
|  else if( x !== undefined && y === undefined && l !== undefined){
|  return x + l;
|  }
|  else if( x === undefined && y !== undefined && l !== undefined){
|  return y + l;
|  }
|  else if( x !== undefined && y !== undefined && l !== undefined){
|  return (x + y) / l;
|  }
|  else if( x === undefined && y === undefined && l === undefined){
|  return false;
|  }
|  else{
| return null
| }
| }
argumento() // 30

function argumento(x,y,l){
| var x = 10;
| var y = 20;
| var l = 5;
| if( x !== undefined && y === undefined && l === undefined){
| return x;
| }
|  else if( x === undefined && y !== undefined && l === undefined){
|  return y;
| }
|  else if( x === undefined && y === undefined && l !== undefined){
|  return l;
| }
|  else if( x !== undefined && y !== undefined && l === undefined){
|  return x + y;
|  }
|  else if( x !== undefined && y === undefined && l !== undefined){
|  return x + l;
|  }
|  else if( x === undefined && y !== undefined && l !== undefined){
|  return y + l;
|  }
|  else if( x !== undefined && y !== undefined && l !== undefined){
|  return (x + y) / l;
|  }
|  else if( x === undefined && y === undefined && l === undefined){
|  return false;
|  }
|  else{
| return null
| }
| }
argumento() // 6
```
