# Streaming

Filmes e séries com até 2 exibições ao mesmo tempo por pessoa.

Para rodar, dentro desta pasta:

```bash
java src/main/java/ads/poo/App.java
```

## Diagrama de classes

```mermaid
classDiagram
    direction TB

    class App {
        
    }
    
    class Streaming {
        - usuarios: ArrayList~Usuario~
        - conteudo: ArrayList~Conteudo~
        - exibicoes: ArrayList~Exibicao~
        - contarExibicoesAtivas(Usuario u) int
        - conteudoJaEstaEmExibicao(Conteudo c) boolean
        + assistirConteudo(Usuario u, Conteudo c) void
        + finalizarConteudo(Usuario u, Conteudo c) void
        + listarExibicoes() void
    }
    
    class Conteudo {
        <<abstract>>
        # titulo: String
        # duracao: int
        + getTitulo() String
        + getDuracao() int*
    }
    
    class Filme {
        - diretor: String
        + getDuracao() int
    }
    
    class Serie {
        - numeroEpisodios: int
        + getDuracao() int
    }
    
    class Exibicao {
        - conteudo: Conteudo
        - usuario: Usuario
        - data: LocalDate
        + getUsuario() Usuario
        + getConteudo() Conteudo
    }
    
    class Usuario {
        - nome: String
        - cpf: String
        + getNome() String
        + getCpf() String
    }
    
    class StreamingException {
        <<exception>>
    }
    
    class ConteudoEmExibicaoException {
        <<exception>>
    }
    
    class LimiteExibicoesException {
        <<exception>>
    }
    
    App <.. Streaming
    Streaming <.. "throws" StreamingException
    Streaming o-- Conteudo
    Streaming o-- Exibicao
    Streaming o-- Usuario
    Conteudo <|-- Filme
    Conteudo <|-- Serie
    StreamingException <|-- ConteudoEmExibicaoException
    StreamingException <|-- LimiteExibicoesException

```
