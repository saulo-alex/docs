# Dicas de Bash

1. Strings no formato `""` e `''` não interpretam caracteres de controle por si só, o comando que as usa que o faz. Para que sejam interpretados
   use o formato ANSI com aspas simples: `$''`.
   ```sh
   text1="Bash é feio\n"
   text2=$'Bash é feio\n'
   echo $text1 # Bash é feio\n
   echo $text2 # Bash é feio <seguido de quebra de linha>
   ```

2. Expansões acontecem não na sua declaração (seja atribuindo em variável ou não) mas quando essas de fato são usadas (por algum comando, por exemplo) e na seguinte ordem:
   - de chaves `echo {1..10}`
   - de til    `echo ~saulo`
   - de parâmetros `echo "${var/foo/bar}"` ou `echo $1`
   - de aritmética `echo $((2 + 3))`
   - de comandos   `echo "PID do bash: $(pidof bash)"`
   - de quebra de palavras (**apenas no resultado** das expansões anteriores)
   - de globbing   `echo *.c`
   - de remoção de aspas (para que aspas servem? delimitar strings ou **controlar expansões**; depois disso são descartadas)

3. O `$IFS` é utilizado no momento da quebra de palavras para separar tokens e distinguir comandos de argumentos. O padrão é `$' \n\t'`.
   ```sh
   IFS=.
   cmd=echo.saulo.alex
   # após a expansão de parâmetro o bash quebra palavras por $IFS e executa a variável como comando!
   # note que a quebra só ocorre aqui com a expansão!
   $cmd  # o bash expande o parâmetro (echo.saulo.alex) e depois quebra (echo saulo alex)
   ```

4. Na remoção de aspas não são apenas elas que são removidas mas os escapes mesmo quando nenhuma aspa é usada:
   ```sh
   name=saulo\ alex
   echo $name # após expandir o bash tira as aspas (que não tem aqui) mas tira o escape do espaço(que serviu para evitar que o shell interpretasse como dois tokens independentes na quebra de palavras: saulo um comando e alex o seu argumento)
   ```

5. Além dos 9 parâmetros posicionais acessados via `$n`, a partir de 1, pode-se ter mais via `${nn}`. A segunda forma também pode acessar parâmetros de 1 a 9.

6. Todo processo no Linux tem pelo menos três descritores de arquivos atrelados: 0 (`stdin` ou `/proc/self/fd/0` - mapeado normalmente para o teclado), 1 (`stdout` ou `/proc/self/fd/1` - mapeado normalmente para o monitor) e 2 (`stderr` ou `/proc/self/fd/2` - mapeado normalmente para o monitor). Os arquivos `/dev/std{in,out,err}` são virtuais e mapeiam para os já citados de cada processo.
   - Um descritor precisa estar associado a um arquivo que foi aberto.
   - Um arquivo pode ser aberto em três modos distintos:
     - somente leitura (`<`)
     - somente escrita com trucamento (`>`) ou somente escrita com anexação no final (`>>`)
     - leitura e escrita (`<>`)
   - O descritor pode estar implícito: em saída seria 0 e em entrada seria o 1
   - Em qualquer descritor a seta indica o tráfego dos dados: `>` significa saída e `<` significa entrada.
   - É possível abrir e fechar arquivos diretamente via Bash com o comando `exec`:
     - Abrir:
       ```sh
       # read
       exec 3< input.txt
       # write
       exec 4> output.txt
       # write
       exec 5> error.txt
       # write com append
       exec 6>> output-continously.txt
       # read+write sem append
       exec 7<> in-out.txt
       ```
     - Duplicar:
       ```sh
       # o descritor que será a cópia precisa ser válido (algum arquivo foi aberto) e ter modos compatívels (leitura-leitura,escrita-escrita)
       # duplica o descritor 2 (stderr) em 5
       exec 5>&2
       # duplica o descritor 1 (stdout) em 6
       exec 6>&1
       # duplica o descritor 0 (stdin) em 7
       exec 7>&0
       ```
     - Fechar:
       ```sh
       exec 5<&-
       # forma alternativa
       exec 5>&-
       ```
   - Algumas redireções úteis:
     - `2>&1` saída de erro vai para saída padrão
     - `&>` o mesmo mas exclusivo do Bash
     - `n>&m` duplica o descritor de `n` em `m`.
