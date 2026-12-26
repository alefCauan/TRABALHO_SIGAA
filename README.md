# Sistema Acadêmico de Cursos e Disciplinas

Sistema acadêmico em C para gerenciar cursos, disciplinas e alunos de uma universidade, feito para a disciplina de Estruturas de Dados II.

O mesmo sistema foi implementado duas vezes, para comparar as estruturas:
- `binary_tree/`: com árvores binárias de busca
- `avl_tree/`: com árvores AVL (cursos, disciplinas e matrículas; as notas continuam em árvore binária)

A pasta `timers/` mede o tempo de busca de notas em cada versão.

## Estruturas de Dados Utilizadas
- **Lista de Alunos**:       ordenada alfabeticamente por nome
- **Árvore de Cursos**:      ordenada por código do curso
- **Árvore de Disciplinas**: ordenada por código da disciplina
- **Árvore de Notas**:       ordenada por código da disciplina
- **Árvore de Matrícula**:   ordenada por código da disciplina

## Funcionalidades Principais
- Cadastro de Alunos, Cursos e Disciplinas
- Gerenciamento de Matrículas e Notas
- Consultas sobre cursos, disciplinas e alunos
- Operações de inserção, remoção e consulta em diferentes estruturas

## Requisitos Específicos
- Código do Curso já cadastrado antes de cadastrar Aluno
- Período da Disciplina válida (entre 1 e quantidade máxima de períodos do curso)
- Carga Horária múltiplo de 15 (30 a 90 horas). O menu oferece 30, 60 ou 90
- Notas somente para disciplinas na árvore de Matrícula
- Remoção da disciplina da árvore de Matrícula ao cadastrar nota

## Como Executar
Requer GCC 11 ou mais novo e bash. Cada script compila e executa:

```bash
./binary_tree/build.sh   # versão com árvore binária
./avl_tree/build.sh      # versão com AVL

./timers/binary.sh       # tempos da versão binária
./timers/avl.sh          # tempos da versão AVL
```

## Autores
Alef Cauan e Gabriel Alves

## Licença
[MIT](LICENSE)
