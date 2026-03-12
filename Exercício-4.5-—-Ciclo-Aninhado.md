# Exercício 4.5 – Teste de Ciclo Aninhado

## 1. Código
```python
def percorrer_matriz(m, n):
    for i in range(m):
        for j in range(n):
            print(f"Posicao ({i}, {j})")

```
## 1. Grafo de Fluxo de Controle (GFC)

<img width="436" height="466" alt="image" src="https://github.com/user-attachments/assets/5bb65c06-ca13-4807-b2a5-eb45dcf8f051" />


## 2. Complexidade Ciclomática (V(G))

Fórmula:

\[
V(G) = E - N + 2P
\]

| Elemento                    | Valor | Descrição                                    |
|----------------------------|-------|----------------------------------------------|
| N (número de nós)           | 5     | Quantidade de nós no grafo                    |
| E (número de arestas)       | 6     | Número de arestas: (1→2, 2→3, 3→4, 4→3, 3→2, 2→5) |
| P (componentes conectados)  | 1     | Número de componentes conectados (grafo único) |

Cálculo:

\[
V(G) = 6 - 5 + 2 \times 1 = 3
\]

Portanto, a complexidade ciclomática é **3**.

## 3. Caminhos Independentes

| Caminho    | Descrição                            | Fluxo de Nós           |
|------------|------------------------------------|------------------------|
| Caminho 1  | Laços ignorados                    | I → 2 → 5 → F            |
| Caminho 2  | Apenas laço interno executa        | I → 2 → 3 → 2 → 5 → F      |
| Caminho 3  | Ambos os laços executam            | I → 2 → 3 → 4 → 3 → 2 → 5 → F |

## 4. Cenários de Teste e Execução do print

| Cenário | m | n | Descrição                                 | Execuções de print |
|---------|---|---|-------------------------------------------|--------------------|
| 1       | 0 | 0 | Ambos os laços são ignorados              | 0                  |
| 2       | 3 | 0 | Apenas laço j é ignorado                   | 0                  |
| 3       | 1 | 5 | Um laço executa uma vez, outro várias vezes | 5                  |
| 4       | 5 | 1 | Um laço executa uma vez, outro várias vezes | 5                  |
| 5       | 3 | 3 | Ambos os laços executam várias vezes       | 9                  |