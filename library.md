A Library vai ser nossa API com o objetivo de fazer a gestão de uma biblioteca, iremos usar os conceitos de TDD, BDD e Rest para criação dessa API. 
Iremos utilizar o modelo de arquitetura MVC, que significa modelo, visualização e controle. Seguindo esse modelo de arquitetura conseguimos separar nosso projeto por responsabilidades sendo eles: 


***Modelo:***

Sua responsabilidade é gerenciar e controlar a forma como os dados se comportam por meio das funções, lógica e regras de negócios estabelecidas. 

***Visualização:***

Essa camada é responsável por apresentar as informações de forma visual ao usuário. Em seu desenvolvimento devem ser aplicados apenas recursos ligados a aparência como mensagens, botões ou telas. 

***Controle:***

A camada de controle é responsável por intermediar as requisições enviadas pela Visualização com as respostas fornecidas pelo Modelo, processando os dados que o usuário informou e repassando para outras camadas. 


### Controller
Começaremos com a classe controller responsável por criar os livros na nossa API, como estamos implementando o método TDD o primeiro passo será criar os testes de criar de um livro: 

```
package com.spring.libaryapi.BookControllerTeste;


import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.context.junit.jupiter.SpringExtension;
import org.springframework.test.web.servlet.MockMvc;

@ExtendWith(SpringExtension.class)
@ActiveProfiles("test")
@WebMvcTest
@AutoConfigureMockMvc
public class BookControllerTeste {

    @Autowired
    MockMvc mvc;

    @Test
    @DisplayName("Deve Criar um livro com sucesso.")
    public void createBookTeste() {

    }

    @Test
    @DisplayName("Deve lançar um erro de validação quando não houver dados suficiente para criação do livro.")
    public void createInvalidBookTeste() {

    }
}

```
Nesse caso iremos iniciar com dois testes básicos para a criação dos books, que são o teste de criação realizada com sucesso e criação invalida. Iremos usar a anotação @DisplayName para detalhar o teste.

Deve Criar um livro com sucesso
Esse é o nosso primeiro caso de teste, onde vamos testar o cadastro de um livro efetuado com sucesso. Antes de começar precisar imaginar que para o processo de cadastro seja realizado com sucesso não precisaremos fazer configurações com o nosso banco de dados ainda. 
Mais pra frente da implementação iremos realizar testes de integração onde precisaremos utilizar o banco mas para essa etapa não precisaremos. Para simular o nosso banco iremos utilizar a ferramenta Mockito. 
Precisaremos de uma classe BookDTO para representar o nosso objeto que será gravado via json, esse objeto representa nossa entidade Book. Logo após iremos criar nossa service que vai ser responsável por salvar a nossa entidade Book. 
Na nossa Classe Controller iremos criar nosso método create que será responsável por salvar um nosso objeto Book e converte-lo em um objeto BookDTO. 


```
package com.spring.libaryapi.Resource;


import com.spring.libaryapi.Dto.BookDTO;
import com.spring.libaryapi.ModelEntity.Book;
import com.spring.libaryapi.Service.BookService;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/books")
public class BookController {

    private BookService service;

    public BookController(BookService service) {
        this.service = service;
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public BookDTO create(@RequestBody BookDTO dto) {
        Book entity =
                Book.builder()
                        .author(dto.getAuthor())
                        .title(dto.getTitle())
                        .isbn(dto.getIsbn())
                        .build();
      entity = service.save(entity);

        return BookDTO.builder()
                .id(entity.getId())
                .author(entity.getAuthor())
                .title(entity.getTitle())
                .isbn(entity.getIsbn())
                .build();
    }
}
```

Com esse método criado podemos agora analisar o nosso método de teste e tentar entender ele. 

```
 @Test
    @DisplayName("Deve Criar um livro com sucesso.")
    public void createBookTeste() throws Exception {

        BookDTO dto = BookDTO.builder().author("Arthur").title("As aventuras do rei Thiago").isbn("001").build();
        Book savedBook = Book.builder().id(10L).author("Arthur").title("As aventuras do rei Thiago").isbn("001").build();

        BDDMockito.given(service.save(Mockito.any(Book.class))).willReturn(savedBook);
        String json = new ObjectMapper().writeValueAsString(dto);

        MockHttpServletRequestBuilder request = MockMvcRequestBuilders
                .post(BOOK_API)
                .contentType(MediaType.APPLICATION_JSON)
                .accept(MediaType.APPLICATION_JSON)
                .content(json);

        mvc
                .perform(request)
                .andExpect(status().isCreated())
                .andExpect(jsonPath("id").isNotEmpty())
                .andExpect(jsonPath("title").value(dto.getTitle()))
                .andExpect(jsonPath("author").value(dto.getAuthor()))
                .andExpect(jsonPath("isbn").value(dto.getIsbn()));
    }
```

Duas coisas importantes precisam ser explicadas nesse código, podemos imaginar que estamos fazendo uma request via POSTMAN a variável dto na linha 5 representa esse json que colocamos no body. 
A classe savedBook representa a Entidade Book sendo salva no nosso banco, podemos observar que estamos salvando o id diferente do da variável dto. 
Com essas duas partes explicados podemos verificar que o método mvc está fazendo todas as verificações do retorno do json. Uma verificação importante nesse caso é a verificação do status HTTP e o Id vazio. 

E por ultimo e não menos importante as verificações e validações do json, nesse caso estamos aguardando um status HTTP 201, não queremos o ID vazio e estamos comparando os atributos do json com a nossa variável SavedBook que representa um cadastro no nosso banco. 

### ***ModelMapper***
Facilita o mapeamento de objetos, com isso automatizando como um modelo de objeto é mapeado para outro para usar essa ferramenta para reescrever uma parte da classe BookController. 
Primeiramente precisaremos importar essa ferramenta no nosso projeto via pom.xml.

```
<dependency>
  <groupId>org.modelmapper</groupId>
  <artifactId>modelmapper</artifactId>
  <version>3.0.0</version>
</dependency>
```

Agora podemos utilizar essa ferramenta na classe BookController 

```
package com.spring.libaryapi.Resource;


import com.spring.libaryapi.Dto.BookDTO;
import com.spring.libaryapi.ModelEntity.Book;
import com.spring.libaryapi.Service.BookService;
import org.modelmapper.ModelMapper;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/books")
public class BookController {

    private BookService service;

    private ModelMapper modelMapper;

    public BookController(BookService service, ModelMapper mapper) {
        this.service = service;
        this.modelMapper = mapper;
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public BookDTO create(@RequestBody BookDTO dto) {
        Book entity = modelMapper.map(dto, Book.class);
        entity = service.save(entity);
        return modelMapper.map(entity, BookDTO.class);
    }
}
```
Utilizamos o  ModelMapper para mapear implicitamente o dto e instância para um novo Book.class.
Podemos analisar que no return estamos fazendo ao contrario, estamos mapeando o entity e instanciando um novo BookDTO.class. Com isso deixamos o nosso código mais legível.

### ***Testes de Integração***
Tem como o objetivo garantir que duas ou mais unidades da aplicação funcionem em conjunto. Nessa etapa iremos realizar o primeiro teste de integração na nossa API iremos testar duas funcionalidades, retornar TRUE quando existir um um livro na nossa base com o ISBN informado e retornar FALSE quando não existir um livro na nossa base com o ISBN informado. 
Não podemos esquecer de mapear a nossa entidade Book para a JPA conseguir mapeá-la e salva-la no banco, sem isso os nossos testes não irão passar. Para ilustrar melhor vou deixa o trecho a entidade Book. 

```
package com.spring.libaryapi.ModelEntity;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
@Entity
public class Book {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String title;
    private String author;
    private String isbn;


}
```

Depois de mapear a nossa entidade podemos realizar finalizar a logica dos nossos testes e executa-los. Podemos verificar quais são as três etapas dos testes, sendo elas cenário, execução e verificação.

```
package com.spring.libaryapi.BookServiceTest;

import com.spring.libaryapi.Exception.BusinessException;
import com.spring.libaryapi.ModelEntity.Book;
import com.spring.libaryapi.ModelRepository.BookRepository;
import com.spring.libaryapi.Service.BookService;
import com.spring.libaryapi.Service.impl.BookServiceImpl;
import org.assertj.core.api.Assertions;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.Mockito;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.context.junit.jupiter.SpringExtension;

@ExtendWith(SpringExtension.class)
@ActiveProfiles("test")
public class BookServiceTest {

    BookService service;

    @MockBean
    BookRepository repository;

    @BeforeEach
    public void setUp() {
        this.service = new BookServiceImpl(repository);
    }

    private Book createValidBook() {
        return Book.builder().isbn("12").author("Pablo").title("As Aventuras de Pablo").build();
    }

    @Test
    @DisplayName("Deve salvar um livro")
    public void saveBookTest() {
        // Cenario
        Book book = createValidBook();
        Mockito.when(repository.existsByIsbn(Mockito.anyString())).thenReturn(false);
        Mockito.when(repository.save(book)).thenReturn(Book.builder()
                .id(1l)
                .isbn("12")
                .author("Pablo")
                .title("As avesturas de Pablo").build());

        //execução
        Book savedBook = service.save(book);

        //Verificação
        Assertions.assertThat(savedBook.getId()).isNotNull();
        Assertions.assertThat(savedBook.getIsbn()).isEqualTo("12");
        Assertions.assertThat(savedBook.getAuthor()).isEqualTo("Pablo");
        Assertions.assertThat(savedBook.getTitle()).isEqualTo("As avesturas de Pablo");

    }

    @Test
    @DisplayName("Deve lançar erro de negocio ao tentar salvar um livro com isbn duplicado")
    public void shouldNotSaveABookWithDuplicateISBN() {
        //Cenario
        Book book = createValidBook();
        Mockito.when(repository.existsByIsbn(Mockito.anyString())).thenReturn(true);

        //Execução
      Throwable exception =  Assertions.catchThrowable(() -> service.save(book));

      //Verificação
     Assertions.assertThat(exception)
             .isInstanceOf(BusinessException.class)
             .hasMessage("ISBN já cadastrado.");

     Mockito.verify(repository, Mockito.never()).save(book);
    }

}

```
