# Sistemas em Java

**Três sistemas pequenos que fiz para praticar orientação a objetos.** Cada um tem regras próprias, trata os erros com exceções e mostra no terminal o que acontece em cada situação.

| Sistema | O que faz | Regras |
|---|---|---|
| [Biblioteca](biblioteca) | Empréstimo e devolução de livros | Até 3 livros para alunos e 5 para professores |
| [Academia](academia) | Matrícula em aulas de musculação e cardio | Até 10 alunos por aula, sem matrícula repetida |
| [Streaming](streaming) | Exibição de filmes e séries | Até 2 exibições ao mesmo tempo por pessoa |

## O que dá para ver no código

- **Herança e classes abstratas:** `Aluno` e `Professor` são tipos de `Usuario`, e cada um define o próprio limite de empréstimos
- **Interface:** na academia, toda aula sabe se descrever por meio de `Descritivel`
- **Exceções próprias:** cada regra quebrada tem a sua, todas ligadas a uma exceção principal do sistema
- **Diagrama de classes** na página de cada sistema

## Rodar no seu computador

Precisa do **Java 25**. Entre na pasta de um sistema e rode o arquivo principal:

```bash
cd biblioteca
java src/main/java/ads/poo/Main.java
```

Na `academia` e no `streaming`, o arquivo principal é o `App.java`.

## Sobre o projeto

Feito por **Thaíssa Cintra** na disciplina de Programação Orientada a Objetos do curso de Análise e Desenvolvimento de Sistemas do IFSC, em 2026.

## Licença

[MIT](LICENSE).
