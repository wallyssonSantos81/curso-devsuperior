# Curso DevSuperior

Repositório de estudos do curso da DevSuperior, do Prof. Nelio Alves, com exercícios de Java e Spring Boot. O foco principal é o desafio de componentes e injeção de dependência do Spring.

## Conteúdo

- `src/main/java/com/devesuperior/desafio_componente_injecao_dependencia/` — desafio de componentes e injeção de dependência: controller de pedidos (`OrderController`), modelo `Order` e serviços `OrderService` e `ShippingService`
- `src/main/java/com/devesuperior/aula/` — exercício de aula com a entidade `Employee`
- `src/main/java/com/devsuperior/aula/services/` — serviços de salário, imposto e previdência (`SalaryService`, `TaxService`, `PensionService`) usados nos exercícios
- `aula/` — projeto Spring Boot inicial da aula, com sua própria estrutura Maven (`pom.xml`, `mvnw` e `src/`)
- `pom.xml` — configuração Maven do projeto principal

> Observação: o `pom.xml` da raiz ainda contém marcadores de conflito de merge (`<<<<<<< HEAD` / `>>>>>>>`) de um merge não resolvido, então o projeto principal não compila até esse conflito ser resolvido manualmente.

## Tecnologias utilizadas

- Java 17
- Spring Boot 3.3.5 (Spring Web)
- Maven (com Maven Wrapper)

## Como executar

O projeto da pasta `aula/` pode ser executado com Java 17:

```bash
git clone https://github.com/wallyssonSantos81/curso-devsuperior
cd curso-devsuperior/aula
./mvnw spring-boot:run
```

Para o projeto principal da raiz, antes é preciso resolver o conflito de merge no `pom.xml` mencionado acima.

## Autor

Wallisson Santos
