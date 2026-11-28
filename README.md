<div align="center">

# ☕ Estudos de Java

**Fundamentos da linguagem Java, operadores, tipos primitivos e modelagem orientada a objetos.**

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Eclipse](https://img.shields.io/badge/Eclipse-2C2255?style=for-the-badge&logo=eclipseide&logoColor=white)

</div>

---

## 📂 Organização dos Projetos

| Pasta | Descrição | Principais Classes / Pacotes |
| :--- | :--- | :--- |
| **`exercicios/`** | Fundamentos de Java, entrada via console, conversões de tipo, wrappers e operadores. | `Fundamentos` (`PrimeiroPrograma`, `TiposPrimitivos`, `TipoString`, `Inferencia`, `Wrapper`, `Temperatura`, `Console`, `DesafioConv`) e `Fundamentos.operadores` (`Aritmeticos`, `Logicos`, `Relacionais`, `DesafioAritmeticos`, `DesafioLogicos`) |
| **`Clinica/`** | Exercício de organização em pacotes e separação de responsabilidades para um sistema de clínica. | `administracao.Agenda`, `pessoas` (`Medico`, `Pacientes`, `Funcionarios`), `Tela` (`TelaPrincipal`, `TelaDeAgendamento`) |
| **`Faculdade/`** | Modelagem de pacotes e entidades para um ambiente acadêmico. | `Administracao` (`Agenda`, `Matricula`), `Educacional` (`Disciplinas`, `Provas`), `Rh` (`Professores`, `Funcionarios`, `Aulos`) |
| **`OlaMundo/`** | Projeto inicial de introdução à estrutura modular do Java. | `module-info.java`, `snippet.Snippet` |
| **`Educacional/`** | Estrutura base de projeto Eclipse para prática de módulos educacionais. | Configuração de projeto Java |

---

## 🛠️ Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/Thiagohpl/java.git
   ```
2. Importe qualquer uma das pastas (`exercicios`, `Clinica`, `Faculdade`) no **Eclipse IDE** ou **IntelliJ IDEA** (ou compile diretamente via `javac` / `java` com JDK 17+).
