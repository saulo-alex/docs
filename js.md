1. funções e propriedades no browser pertencem ao objeto `window` ou `globalThis`, para deletar basta fazer `delete window<.prop>` ou quando falha manualmente `window<.prop> = undefined`.

2. variáveis em funções são sempre locais mesmo sem `let` ou `const`.

3. arrow functions não possuem `this` dinâmico (que vincula com seu objeto); é constante e igual a `window`; `Function.prototype.call()` não funciona nesse caso.

4. destruturação de objetos não funcionam se não usar em conjunto com algum declarador mesmo que seja `var`!
   - os nomes "arrancados" devem bater senão falha
   - quando usado spread `...` o nome pode ser diferente e fica com o resto
   - chave precisa bater com o nome da variável sendo atribuída 
 
5. as funções-chave de `Function.prototype`:
   - `apply(this, argsArr)` para passar múltiplos argumentos via array `argsArr`
   - `call(this, arg1<, ...>)` histórico; para passar múltiplos argumentos posicionamente `args1`, `args2` etc
   - `bind(this, arg1<, ...>)` cria uma nova função vinculados com um novo `this` e potencialmente argumentos! 
   
6. apesar de haver `class` o JS ainda é baseado em prototypes por debaixo dos panos!

7. um Map se parece com um Object {} porém Map permite qualquer tipo ser chave e as chaves são ordenadas; além disso tem tamanho direto `map.size` e funciona transparentemente com `for..of`! é de fato uma estrutura hashmap como as que qualquer outra linguagem tem.

8. um Set é também um conjunto sendo assim key->key e não pode ter duplicatas!

9. objetos (object, array, function, date, regexp, map, set etc) são passados sempre por referência e primitivos (string, number, bigint, boolean, undefined, null, symbol) por valor1. funções e propriedades no browser pertencem ao objeto `window` ou `globalThis`, para deletar basta fazer `delete window<.prop>` ou quando falha manualmente `window<.prop> = undefined`.

2. variáveis em funções são sempre locais mesmo sem `let` ou `const`.

3. arrow functions não possuem `this` dinâmico (que vincula com seu objeto); é constante e igual a `window`; `Function.prototype.call()` não funciona nesse caso.

4. destruturação de objetos ou arrays não funcionam sem um declarador mesmo que seja `var`!
   - os nomes "arrancados" devem bater senão falha
   - quando usado spread `...` o nome pode ser diferente e fica com o resto
   - nome (objeto) é equivalente a índice (array)
 
5. as funções-chave de `Function.prototype`:
   - `apply(this, argsArr)` para passar múltiplos argumentos via array `argsArr`
   - `call(this, arg1<, ...>)` histórico; para passar múltiplos argumentos posicionamente `args1`, `args2` etc
   - `bind(this, arg1<, ...>)` cria uma nova função vinculados com um novo `this` e potencialmente argumentos! 
   
6. apesar de haver `class` o JS ainda é baseado em prototypes por debaixo dos panos!

7. um Map se parece com um Object {} porém Map permite qualquer tipo ser chave e as chaves são ordenadas; além disso tem tamanho direto `map.size` e funciona transparentemente com `for..of`! é de fato uma estrutura hashmap como as que qualquer outra linguagem tem.

8. um Set é também um conjunto sendo assim key->key e não pode ter duplicatas!

9. objetos (object, array, function, date, regexp, map, set etc) são passados sempre por referência e primitivos (string, number, bigint, boolean, undefined, null, symbol) por valor