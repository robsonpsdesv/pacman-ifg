# Atividade: DFS, BFS e UCS no Project 1 do CS188 (Berkeley)

## Objetivo

Esta atividade tem como foco a implementação e validação de três algoritmos clássicos de busca no **Project 1** da disciplina **CS188 (Berkeley)**:

- **Q1:** `depthFirstSearch` (DFS)
- **Q2:** `breadthFirstSearch` (BFS)
- **Q3:** `uniformCostSearch` (UCS)

O trabalho deve ser realizado com base no projeto oficial do Berkeley, utilizando a estrutura já fornecida no pacote `search.zip`.

---

## Página oficial do projeto

Acesse a página oficial do **Project 1**:

**CS188 Project 1 – Search**  
https://inst.eecs.berkeley.edu/~cs188/fa25/projects/proj1/#introduction

---

## Passos iniciais

1. Abra a página oficial do projeto.
2. Baixe o arquivo `search.zip`.
3. Extraia os arquivos em uma pasta local.
4. Observe que os arquivos principais a serem editados são:
   - `search.py`
   - `searchAgents.py`
5. O projeto exige o uso das estruturas de dados fornecidas em `util.py`:
   - `Stack`
   - `Queue`
   - `PriorityQueue`

Essas estruturas devem ser utilizadas para garantir compatibilidade com o **autograder** do Berkeley.

---

## Ordem sugerida de execução

1. Testar o ambiente com `tinyMazeSearch`
2. Implementar Q1 `depthFirstSearch`: Implemente o algoritmo de busca em profundidade (DFS).
3. Implementar Q2 `breadthFirstSearch`: Implemente o algoritmo de busca em largura (BFS).
4. Implementar Q3 `uniformCostSearch`: Implemente o algoritmo de busca de custo uniforme (UCS).
5. Validar cada etapa com o `autograder`

---

## Teste inicial do ambiente

Antes de começar as implementações, execute o comando abaixo para verificar se o projeto está funcionando corretamente:

```bash
python pacman.py -l tinyMaze -p SearchAgent -a fn=tinyMazeSearch
```

## Comandos principais

### Testes iniciais com DFS
```bash
python pacman.py -l tinyMaze -p SearchAgent
python pacman.py -l mediumMaze -p SearchAgent
python autograder.py -q q1
```

### Testes com BFS
```bash
python pacman.py -l mediumMaze -p SearchAgent -a fn=bfs
python autograder.py -q q2
```

### Testes com UCS
```bash
python pacman.py -l mediumMaze -p SearchAgent -a fn=ucs
python autograder.py -q q3
```

## Resumo conceitual dos algoritmos
### DFS — Depth-First Search
- Usa pilha (LIFO)
- Expande primeiro o nó mais profundo
- Pode encontrar uma solução rapidamente em alguns casos, mas não garante a solução de menor custo
### BFS — Breadth-First Search
- Usa fila (FIFO)
- Expande primeiro o nó mais raso
- É ótimo somente quando todos os custos das ações são iguais a 1
### UCS — Uniform Cost Search
- Usa fila de prioridade
- xpande primeiro o nó com menor custo acumulado
- É ótimo quando os custos são positivos