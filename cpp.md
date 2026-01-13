# Notas de C++

1. Quando nenhum construtor é definido o compilador gera um automaticamente que não leva argumentos e nem inicializa nada!

    - Se ao menos um construtor foi definido, nenhum construtor automático é gerado pelo compilador.

    - Caso ainda sim queira, use `=default` na declaração de um construtor sem argumentos que o compilador irá gerá-lo.

2. *`C++11`*: C++ não inicializa campos automaticamente por conta do princípio que *Você não paga pelo que você não usa!*, porém é possível defini-los manualmente:

    ```cpp
    struct S {
        int id = 0; // valor default a ser usado em qualquer construtor; poderia ser id{} que sempre executa zero-inicialization
        long time = 3600 * 15; // idem
        // ....
        S() = default;
    };
    ```

3. *`C++11`*: Usos do **inicializador universal** `{}`:

    ```cpp
    int x{}; // executa sempre o zero-inicialization
    double y{} // idem
    std::vector<int> numbers{1,2,3,4}; // inicializador de listas
    // struct Point2D { int x; int y; };
    Point2D p0{10, 20}; // inicializador de agregados (ex.: estruturas); usa a ordem na qual foi declarado!
    Point2D p1{10}; // idem; garante que para valores não fornecidos executa-se o zero-inicialization; y = 0
    // C++20 permite inicializar por nomes e não por posição
    Point2D p2{.y = 30}; // mesmo estilo do C; campos não fornecidos executa-se zero-inicializatio; x = 0
    int z{10.5}; // não compila; previne conversões estreitas implícitas (que perdem dados)
    Point2D makePoint() {
        return {10, 30}; // compilador sabe que é um Point2D
    }
    ```

4. Regra para evitar ambiguidades com `{}` e `()`:

    Use `{}` para dados (o que o objeto contém) e `()` para instruções (como o objeto deve ser construído)

    - Lembre-se que `{}` embora seja recomendado ele tem exceções (10% dos caso), por exemplo: `std::vector<int> n{10, 3}` pode significar um vetor de 10 posições com apenas valores 3 ou um vector inicializado com 10 e 3 em ordem; no caso significa o segundo, ele sempre prioriza o inicializador de listas!
