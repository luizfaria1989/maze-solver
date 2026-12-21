# Maze Solver: grafos com BFS e DFS

Resolução de labirintos modelados como grafos, com **BFS** e **DFS**, 11 geradores de labirinto e visualização animada em SFML.

![C++17](https://img.shields.io/badge/C%2B%2B17-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white)
![SFML (opcional)](https://img.shields.io/badge/SFML_%28opcional%29-8CC445?style=for-the-badge&logo=sfml&logoColor=white)
[![Apresentação](https://img.shields.io/badge/Apresenta%C3%A7%C3%A3o-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=B_wanvvpzsQ)

## Destaques

- **Estruturas de dados feitas do zero:** vetor dinâmico, fila e pilha próprios, sem os contêineres da biblioteca padrão.
- **11 geradores de labirinto**, como Recursive Backtracker, Prim, Kruskal, Wilson e Eller, para comparar BFS e DFS em grafos de formatos diferentes.
- **Visualização animada em SFML** da busca, passo a passo.
- **Além do pedido:** componentes conectados e grafo reverso.

## Sobre

Este projeto implementa grafos aplicados à resolução de labirintos,
demonstrando na prática dois algoritmos clássicos de busca: BFS (Busca
em Largura) e DFS (Busca em Profundidade).

Cada célula caminhável do labirinto é mapeada para um nó do grafo, e
cada passagem entre células vizinhas vira uma aresta. Resolver o
labirinto é, portanto, o mesmo problema que encontrar um caminho entre
dois nós em um grafo.

O projeto implementa do zero todas as estruturas de dados utilizadas
(VetorDinamico, Fila e Pilha), sem depender da biblioteca padrão do
C++. Também implementa Componentes Conectados e Grafo Reverso como
extensões do trabalho.

São gerados 11 tipos diferentes de labirinto (Recursive Backtracker,
Prim, Kruskal, Divisão Recursiva, Árvore Binária, Sidewinder, Hunt and
Kill, Wilson, Eller, Braided e Salas), permitindo comparar o
comportamento dos algoritmos em diferentes estruturas de grafo.

## Screenshots

### Estrutura do Projeto
![Estrutura do Projeto](screenshots/2_estruturaProjeto.png)

### Grafo — Lista de Adjacência
![Grafo](screenshots/3_listaDeAdjacenciasCodigo.png)

### BFS — Busca em Largura
![BFS](screenshots/BFS_h.png)

### DFS — Busca em Profundidade
![DFS](screenshots/DFS_h.png)

### Componentes Conectados
![Componentes Conectados](screenshots/ComponentesConectados.png)

### Grafo Reverso
![Grafo Reverso](screenshots/grafoReverso.png)

### Resultado no Terminal
![Terminal](screenshots/terminal.png)

## Instalação

Linguagem: **C++ 17**  
Build system: **CMake 3.16+**

### Pré-requisitos

- CMake 3.16 ou superior
- Compilador C++ com suporte a C++17 (AppleClang, GCC ou Clang)

### Passos

**1. Clone o repositório:**
```bash
git clone https://github.com/luizfaria1989/maze-solver.git
cd maze-solver
```

**2. Crie a pasta de build e compile (sem visualização gráfica):**
```bash
mkdir build
cd build
cmake .. -DWITH_SFML=OFF -DCMAKE_CXX_COMPILER=/usr/bin/clang++
cmake --build .
```

**3. Execute o programa:**
```bash
./MazeSolver
```

**4. Opcional — compile com visualização gráfica animada (requer download da SFML):**
```bash
mkdir build
cd build
cmake .. -DWITH_SFML=ON -DCMAKE_CXX_COMPILER=/usr/bin/clang++ -DCMAKE_C_COMPILER=/usr/bin/clang
cmake --build .
./MazeSolver
```

**Controles da animação:**
- `← →` — troca o tipo de labirinto
- `1` / `2` — BFS / DFS
- `R` — reinicia a animação
- `+` / `-` — aumenta / diminui a velocidade
- `ESC` — sair

## Uso

Ao executar o programa, ele automaticamente:

1. Gera 11 tipos de labirinto com seed fixa (2025)
2. Resolve cada um com BFS e DFS
3. Exibe tabela comparativa com número de passos de cada algoritmo
4. Demonstra Componentes Conectados e Grafo Reverso no primeiro labirinto

## Estrutura do Projeto

```
src/
├── main.cpp
├── include/
│   ├── Algoritmos/
│   │   ├── AlgoritmoDeBusca.h
│   │   ├── BFS.h
│   │   ├── DFS.h
│   │   ├── ComponentesConectados.h
│   │   └── GrafoReverso.h
│   ├── EstruturasDeDados/
│   │   ├── VetorDinamico.h
│   │   ├── Fila.h
│   │   └── Pilha.h
│   ├── Grafo/
│   │   └── Grafo.h
│   ├── Labirinto/
│   │   ├── Labirinto.h
│   │   └── MazeGenerator.h
│   └── Utils/
│       └── Timer.h
└── Visualization/
    └── MazeRenderer.cpp
```

## Contexto acadêmico

Trabalho em dupla da disciplina **Estruturas de Dados e Algoritmos 2** (FCTE/UnB, 2026.1), no conteúdo de **Grafos**. O desenvolvimento aconteceu no repositório [`eda2-2026/G5_Grafos_EDA2-2026.1`](https://github.com/eda2-2026/G5_Grafos_EDA2-2026.1), da organização da disciplina; este repositório é um fork dele.

**Autores**: Luiz Guilherme Morais da Costa Faria e Henrique F G Passos<br>
**Apresentação em vídeo**: [https://www.youtube.com/watch?v=B_wanvvpzsQ](https://www.youtube.com/watch?v=B_wanvvpzsQ)
