```mermaid
classDiagram
    direction TB
    
    class App {
        
    }
    
    class Academia {
        - alunos: ArrayList~Aluno~
        - matriculas: ArrayList~Matricula~ 
        - aulas: ArrayList~Aula~
        + realizarMatricula(Aluno al, Aula a) void
        + cancelarMatricula(Aluno al, Aula a) void
        + listarMatriculas() void
        
    }
    
    class Matricula {
        - alunos: Aluno
        - aulas: Aula
        - data: LocalDate
    }
    
    class Aluno {
        - nome: String
        - cpf: String
    }
    
    class Aula {
        <<abstract>>
        # nome: String
        # duracaoEmMinutos: int
    }
    
    class Musculacao {
        - grupoMuscular: String
    }
    
    class Cardio {
        - intensidade: Intensidade
    }
    
    class Descritivel {
        <<interface>>
        + getDescricao() String
    }
    
    class Intensidade {
        <<enumeration>>
        LEVE
        MODERADA
        INTENSA
    }
    
    class AcademiaException {
        <<exception>>
    }
    
    class JaEstaMatriculadoException {
        <<exception>>
    }
    
    class LimiteAtingidoException {
        <<exception>>
    }
    
    App <.. Academia
    Academia <.. "throws" AcademiaException
    Academia o-- Aula
    Academia o-- Aluno
    Academia *-- Matricula
    Aula <|-- Musculacao
    Aula <|-- Cardio
    Cardio <.. Intensidade
    Cardio ..|> Descritivel
    Musculacao ..|> Descritivel
    AcademiaException <|-- JaEstaMatriculadoException
    AcademiaException <|-- LimiteAtingidoException
```