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

5. Métodos são por padrão não-virtuais em classes e estruturas.

6. Se um método é `virtual` então ele pode ser sobrescrito em subclasses. Uma vez sendo virtual sempre será, em qualquer nível da hierarquia a menos que use em algum ponto `final`, para não permitir mais sobrescrita dali em diante.

7. O modificador `const` em métodos (ou mesmo funções) é sempre usado tanto na declaração como na definição!

8. O modificador `noexcept` também segue o mesmo!

9. Formato básico de qualquer declaração de função ou método:

    `<[virtual|static]> <tipo_retorno> <nome>([argumentos]) <[const]> <[override|final]>;`

10. Quando não explicitado, a herança é por padrão pública `struct` e privada em `class`.

11. Há quatro tipos de poliformismo suportados no C++:

    - Dinâmico (ou de subtipagem em tempo de execução): baseado em funções virtuais e vtables (ou tabelas virtuais) que permitem realizar o *binding* em tempo de execução.

    - Estático (ou paramétrico): baseado em templates e ocorre em tempo de compilação.

    - Sobrecarga (ou de ad-hoc): baseado na definição de múltiplas funções de mesmo nome porém assinaturas diferentes (tipos ou número de parâmetros); é feito o *binding* em tempo de compilação. 

    - Coerção: baseado na coerção implícita ou implicitamente entre dois tipos de dados.

12. Há também um outro tipo de polimorfismo que é estático porém de subtipagem, ou seja de subtipagem em tempo de compilação: o chamado CRTP (*Curiously Recurring Template Pattern*):

    Nele, sem o uso de vtable e funções virtuais, o compilador sabe qual método chamar dentre o da classe base e os das classes filhas.

    ```c++
    template <typename T>
    struct Sensor {
        void read() {
            static_cast<T*>(this)->specific_read();
        }
    };

    struct TemperatureSensor : Sensor<TemperatureSensor> {
        void specific_read() {
            std::cout << "Reading 87.9꠶F"
        }
    };

    struct PressureSensor : Sensor<PressureSensor> {
        void specific_read() {
            std::cout << "Reading 1.2KPa"
        }
    };

    // ...

    template <typename T>
    void process(Sensor<T>& s) {
        s.read(); // Qual função irá chamar, depende do tipo usado em tempo de compilação
    }

    // ...

    void main() {
        TemperatureSensor ts;
        PressureSensor ps;
        process(ts); // sem virtual, override e vtable chamará o da subclasse (ou seja não há overhead de binding em runtime)
        process(ps); // idem
    }
    ```
