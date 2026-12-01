# Programação Orientada a Testes | Test-Driven Development (TDD)

## Linguagens

  - C++
  - Java
  - Python

## Objetivos

O objetivo é que os alunos aprendam não apenas a programar, mas também a escrever testes antes da implementação, verificar resultados e refatorar o código com segurança.

## Softwares que recomendo instalar

| Software                           | Finalidade                                                 |
| ---------------------------------- | ---------------------------------------------------------- |
| **Git**                            | Versionamento do código e histórico das alterações.        |
| **GitHub Desktop** (opcional)      | Facilitar o aprendizado de Git para iniciantes.            |
| **Visual Studio Code**             | Editor e ambiente integrado de desenvolvimento.            |
| **Extensões de testes do VS Code** | Executar, visualizar e depurar testes dentro do editor.    |
| **GitHub**                         | Hospedagem dos projetos e compartilhamento dos exercícios. |

O Git é particularmente importante porque permite trabalhar com ciclos de desenvolvimento, comparar versões e recuperar implementações anteriores.

## Frameworks de testes por linguagem

Esta é a parte mais importante da preparação - um framework de testes para cada linguagem.

### Python

- pytest: framework de testes
- pytest-cov: análise de cobertura de código
- unittest: alternativa nativa do Python, sem instalação adicional

Instalação:

```
pip install pytest pytest-cov
```

O VS Code permite descobrir, executar e depurar testes com pytest e unittest


### Java

- JUnit 5: framework de testes unitários.
- Maven: gerenciamento de dependências e execução dos testes.
- Gradle: alternativa ao Maven.

Trabalhar com JUnit 5 e Maven inicialmente.

O JUnit é integrado ao VS Code por meio da extensão Test Runner for Java.

### C++

- GoogleTest: framework de testes unitários
- CMake: sistema de configuração e compilação
- CTest: execução e gerenciamento dos testes


## Extensões que instalaria no Visual Studio Code


| Extensão                | Finalidade                              |
| ----------------------- | --------------------------------------- |
| Python                  | Suporte à linguagem Python              |
| Python Debugger         | Depuração Python                        |
| Test Explorer UI        | Interface para visualizar testes        |
| Extension Pack for Java | Ambiente Java                           |
| Test Runner for Java    | Execução dos testes JUnit               |
| C/C++                   | Suporte C++                             |
| CMake Tools             | Integração com CMake                    |
| C++ TestMate            | Integração de testes C++ com GoogleTest |
| GitLens                 | Visualização do histórico do código     |

VS Code oferece um painel chamado **Testing**, que centraliza a descoberta, execução e depuração dos testes


## Ferramentas adicionais

Estas não precisam ser instaladas obrigatoriamente no primeiro momento, mas agregam bastante valor didático.

| Ferramenta        | Aplicação pedagógica                                                 |
| ----------------- | -------------------------------------------------------------------- |
| SonarQube for IDE | Identificação de problemas e análise estática do código              |
| GitHub Actions    | Execução automática dos testes quando o aluno envia código ao GitHub |
| JaCoCo            | Cobertura de testes em Java                                          |
| Coverage.py       | Cobertura de testes em Python                                        |
| gcov / lcov       | Cobertura de testes em C++                                           |


Fazer um *commit* no Git e, automaticamente, executar todos os testes por meio do GitHub Actions - integração contínua (CI).


### USO DE VENV OU DOCKER


## **Ciclo TDD**

**1. RED**

Escrever um teste que falha

**2. GREEN**

Implementar o mínimo para passar

**3. REFACTOR**

Melhorar o código sem quebrar os testes

Repetir o ciclo para cada comportamento novo

Por exemplo, IMPLEMENTAR uma função de cálculo de média.

1. Escrever um teste que verifica se a média de 7 e 9 é 8.
2. Executar o teste e observar que ele falha.
3. Implementar a função.
4. Executar novamente e verificar que passou.
5. Criar testes para valores negativos, listas vazias e outras situações.
6. Refatorar a implementação.

Permite trabalhar também com casos de teste, valores-limite, entradas inválidas e tratamento de exceções.

### Um caminho de evolução


| Etapa | Conteúdo                                        |
| ----- | ----------------------------------------------- |
| 1     | Testes unitários com pytest, JUnit e GoogleTest |
| 2     | Ciclo RED, GREEN e REFACTOR                     |
| 3     | Casos de teste e valores-limite                 |
| 4     | Cobertura de testes                             |
| 5     | Git e integração contínua                       |
| 6     | Refatoração e qualidade de software             |

