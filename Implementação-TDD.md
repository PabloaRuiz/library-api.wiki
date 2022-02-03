### ***Implementação TDD***
Para finalizar vou deixar um exemplo de uma implementação de TDD utilizando algumas funções do JUnit 5 a biblioteca Assertions.

```
package com.teste;

import org.assertj.core.api.Assertions;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

@DisplayName("Metodos da classe Calculadora")
public class CalculadoraTeste {

    Calculadora calculadora;

    @BeforeEach
    public void setUp() {
        calculadora = new Calculadora();
    }


  @Test
  @DisplayName("calcular dois Numeros")
    public void Teste1() {
        int resultado = calculadora.calcular(10,2);

        Assertions.assertThat(resultado).isEqualTo(12);
    }

    @Test
    @DisplayName("Subtrair dois numeros")
    public void Teste3() {

        int resultado = calculadora.subtrair(10,2);

        Assertions.assertThat(resultado).isEqualTo(8);
    }

    @Test
    @DisplayName("multiplicar dois numeros")
    public void Teste4() {

        int resultado = calculadora.multiplicacao(10,2);

        Assertions.assertThat(resultado).isEqualTo(20);
    }

    @Test
    @DisplayName("Dividir dois numeros")
    public void Teste5() {

        int resultado = calculadora.divisao2(10,2);

        Assertions.assertThat(resultado).isEqualTo(5);

    }

    @Test
    @DisplayName("Lançar uma exceção ao calcular dois numeros negativos")
    public void Teste2() {

        int a = -10, b = 8;

        org.junit.jupiter.api.Assertions.assertThrows(RuntimeException.class, () -> calculadora.calcular(a,b));
    }

    @Test
    @DisplayName("Lançar uma exceção ao dividir dois numeros iguais ou menores que zero")
    public void Teste6() {

        int a = -10, b = 8;

        org.junit.jupiter.api.Assertions.assertThrows(RuntimeException.class, () -> calculadora.divisao2(a,b));

    }
}

```

Após implementação dos testes a classe Calculadora ficou dessa forma, seguindo o fluxo do TDD. 
```
package com.teste;

public class Calculadora {

    public int calcular(int a, int b) {
        if (a < 0 || b < 0) {
            throw new RuntimeException("Não é permitido somar numeros negativos.");
        } else {
            return a + b;
        }
    }

    public int subtrair(int a, int b) {
        return a - b;
    }

    public int multiplicacao(int a, int b) {
        return a * b;
    }

    public int divisao2(int a, int b) {
        if (a <= 0 || b <= 0) {
            throw new RuntimeException("Não é permitido dividir numeros iguais ou menores que 0.");
        } else {
            return a / b;
        }
    }
}
```
