# Diário Cultural

Aplicação desktop desenvolvida em **Java** com **JavaFX**, cujo objetivo é permitir o gerenciamento de um catálogo pessoal de mídias culturais, incluindo livros, filmes e séries.

O projeto foi desenvolvido como parte da disciplina **PBL MI – Programação (EXA863)**, da Universidade Estadual de Feira de Santana (UEFS).

# Funcionalidades

A aplicação oferece ferramentas para organizar e consultar diferentes tipos de mídias.

### Cadastro de mídias
- **Livros:** cadastro de título, ano de publicação, categoria, autor, editora, ISBN, avaliação e resenha.
- **Filmes:** cadastro de título, ano de lançamento, categoria, direção, roteiro, duração, elenco, avaliação e resenha.
- **Séries:** cadastro de título, ano de lançamento, categoria, elenco, plataforma de exibição e temporadas, com informações individuais sobre cada temporada.

### Busca
Permite localizar mídias utilizando diferentes critérios:
- Título;
- Ano de lançamento;
- Categoria;
- Elenco;
- Diretor de filmes;
- Autor de livros;
- ISBN de livros.

### Listagem
- Visualização dos itens cadastrados em cada catálogo;
- Ordenação por avaliação, em ordem crescente ou decrescente.

### Filtragem
Permite filtrar livros, filmes e séries por:
- Ano de lançamento;
- Categoria.

### Persistência de dados
Os dados cadastrados são armazenados em arquivos por meio da **serialização de objetos Java**. Dessa forma, os catálogos podem ser recuperados quando a aplicação é iniciada novamente.

---

## Organização do projeto

O código foi organizado em pacotes, separando as responsabilidades da aplicação.

```text
src/
└── main/
    ├── java/
    │   ├── com/pbl3/pbl/
    │   │   ├── Controller/
    │   │   │   ├── Buscar/
    │   │   │   ├── Carregar/
    │   │   │   ├── Criar/
    │   │   │   ├── Filtrar/
    │   │   │   └── Salvar/
    │   │   │
    │   │   ├── Model/
    │   │   │   ├── Entidades/
    │   │   │   └── Repositorios/
    │   │   │
    │   │   ├── Testes/
    │   │   │   ├── Integracao/
    │   │   │   ├── TestesDeSerializacao/
    │   │   │   └── Unidades/
    │   │   │
    │   │   ├── TelaMenu.java
    │   │   ├── TelaCriacao.java
    │   │   ├── TelaBuscar.java
    │   │   ├── TelaListar.java
    │   │   ├── TelaFiltrar.java
    │   │   └── Validador.java
    │   │
    │   └── module-info.java
    │
    └── resources/
        └── com/pbl3/pbl/
            └── estilo0.css
```

### Model

Contém as entidades que representam os elementos do sistema, como `Livro`, `Filme`, `Serie`, `Temporada` e `Categoria`.

Também contém os repositórios responsáveis pelo armazenamento e gerenciamento dos catálogos de cada tipo de mídia.

### Controller

Reúne as operações responsáveis pela manipulação dos dados:

- **Buscar:** implementa os mecanismos de pesquisa;
- **Carregar:** recupera os dados armazenados;
- **Criar:** concentra as operações de criação de mídias;
- **Filtrar:** disponibiliza os critérios de filtragem;
- **Salvar:** realiza a persistência dos catálogos.

### Interface gráfica

As classes `TelaMenu`, `TelaCriacao`, `TelaBuscar`, `TelaListar` e `TelaFiltrar` implementam as interfaces utilizadas pelo usuário por meio do JavaFX.

### Testes

O projeto possui testes organizados em três grupos:

- **Unidades:** verificam funcionalidades específicas, como criação de objetos e gerenciamento de categorias;
- **Integração:** verificam o funcionamento conjunto dos componentes, incluindo buscas e catálogos;
- **Serialização:** verifica os mecanismos de armazenamento e recuperação dos dados.

---

## Tecnologias utilizadas

- **Java 23:** linguagem de programação utilizada no desenvolvimento;
- **JavaFX 17:** construção das interfaces gráficas;
- **Maven:** gerenciamento de dependências e construção do projeto;
- **JUnit 5:** testes automatizados;
- **Java Object Serialization:** persistência dos dados;
- **CSS:** estilização da interface gráfica.

---

## Testes

Os testes estão localizados no pacote:

```text
com.pbl3.pbl.Testes
```

A estrutura contempla testes unitários, de integração e de serialização.

Para executar os testes utilizando Maven:

```bash
./mvnw test
```

---

## Objetivo acadêmico

O desenvolvimento do Diário Cultural teve como objetivo aplicar conceitos fundamentais de programação orientada a objetos e desenvolvimento de software, incluindo:

- Modelagem de classes e objetos;
- Encapsulamento e herança;
- Organização em pacotes e separação de responsabilidades;
- Utilização de interfaces e estruturas genéricas;
- Manipulação de coleções;
- Desenvolvimento de interfaces gráficas;
- Persistência de dados por serialização;
- Testes unitários e de integração.

---

**Disciplina:** PBL MI – Programação (EXA863)  
**Instituição:** Universidade Estadual de Feira de Santana (UEFS)
