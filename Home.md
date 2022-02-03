### Porque Testar seu código ? ###

* Diminui ao máximo as chances de obter bugs.
* Testes de regressão.
* Desenvolvedores deixam passar os erros mais óbvios.
* Testar ensina a escrever códigos de alta qualidade.
* Refatoração de código e upgrade de dependência de forma segura. 
* Muitas empresas exigem que os desenvolvedores testem seus códigos.


### Tipos de testes

Teste Unitário : 
Teste da menor parte testável de  um programa. No teste unitário os módulos são testados separadamente. Geralmente isolamos a classe que estamos testando e simulamos o comportamento das dependências. 

Teste de integração :
É aquele que testa a integração entre duas partes do seu sistema. Testes que estão verificando se suas classes comunicam-se bem com os serviços web, escrevem arquivos texto, mandam mensagens via socket são considerados testes de integração.


# Estrutura de teste

Para criarmos um teste precisamos estruturar ele em cima de três pilares, sendo eles.  
* Cenário de teste
* Execução do teste
* Verificação do resultado do teste

Para facilitar a exemplificar dessa estrutura vou deixar um exemplo: 
```
    public void estruturaDeUmTeste() {
      // cenario
        int x = 2, y = 10;

        // execução
        int execucao = x + y ;

        // verificação
        Assert.assertEquals(12, execucao);
    }

```


## **AssertJ**

Podemos utilizar a biblioteca Assertions para aumentarmos nosso repertorio de Assert para utilizarmos nos testes. Essa biblioteca é bem útil pois as Assert que vem nativa no JUnit são bem limitadas. 
Esse é o link da biblioteca  http://joel-costigliola.github.io/assertj/index.html, depois de entrar é só ir na aba Quick Start copiar o modelo de dependecy do maven e adicionar no arquivo pom.xml do projeto. 
Vou deixar um exemplo utilizando Assert da biblioteca Assertions: 

```
    public void estruturaTesteDois() {
        int x = 2, y = 10;

        int resultado = x + y;

        Assertions.assertThat(resultado).isBetween(10, 12);
    }
   ```

### ***TDD***
Test Driven Development
É o desenvolvimento orientado por teste. Desenvolve-se o software baseado em teste que são escritos antes do código em produção.  
Para que seja possível validar todas as etapas, o TDD se divide em ciclos que seguem um padrão conhecido como: Red, Green, Refactor.

![TDD](https://walde.co/wp-content/uploads/2016/11/Screen-Shot-2016-11-08-at-10.36.43-PM.png)

**RED**
Significa escrever o teste antes da funcionalidade e executá-lo, nesse momento como funcionalidade ainda não foi implementada o teste deve quebrar, pois se não, há algo mais errado nele, essa fase também serve para verificar se não há erros na sintaxe e na semântica. 
**GREEN**
Refere-se a etapa em que a funcionalidade é adicionada para que o teste passe. Neste momento não é necessário ter a lógica definida, mas é importante atender os requerimentos do teste. Aqui podem ser deixados to-dos, dados estáticos, fixmes, ou seja, o suficiente para o teste passar.
**REFACTOR**
É onde se aplica a lógica necessária e como o teste já foi validado nos passos anteriores ele garantirá que a funcionalidade está sendo implementada corretamente. Nesse momento devem ser removidos os dados estáticos além de coisas adicionadas somente para que o teste passasse, e ser feita a implementação real até que o teste volte a passar.


## ***BDD***
Behavior Driven Development (Desenvolvimento orientado ao comportamento)
 Escreva testes que qualquer humano pode ler. BDD trás pra gente não só um estilo de escrever cenários de testes amigável, mas também a importante ideia do que deve ser feito antes de escrever o código que implementa a sua funcionalidade. 
 
 Benefícios em usar BDD 
 
- Melhor legibilidade dos testes. 
- Testes que qualquer humano consegue ler.
- Seus testes são a documentação.


![BDD](https://www.testmanagement.com/wp-content/uploads/2019/05/g-w-t-v2.png)

**GIVEN**

Dado um determinado contexto(tem-se determinada reação)

**WHEN**

Quando ocorrer algo.

**THEN**

Então se espera algo.

**Exemplo:**

(GIVEN) uma  nova promoção, (WHEN) ela for lançada oficialmente, (THEN) será enviada uma notificação a um determinado grupo.


### ***Mockito***
É uma estrutura de teste de código aberto Java lançada sob a licença MIT. Ela permite a criação de objetos duplos de teste(Mock objects) em testes unitários automatizados para fins de desenvolvimento orientado a testes (TDD).
Ele permite que os desenvolvedores verifiquem o comportamento do sistema em teste sem estabelecer expectativas de antemão.
Podemos adicionar o pacote do mockito via pom.xml, conforme exemplo. 
```
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-core</artifactId>
    <version>3.1.0</version>
    <scope>test</scope>
</dependency>

```
