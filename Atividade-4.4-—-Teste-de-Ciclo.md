# Exercício 4 – Teste de Ciclo
## Código
```


python
def somar_ate(n):
    soma = 0
    for i in range(n):
        soma += i
    return soma
```

## 1. Grafo de Fluxo de Controle (GFC)


<img width="383" height="526" alt="image" src="https://github.com/user-attachments/assets/a38210c9-7640-47e0-b543-e258b2a8cc0a" />

## 2. Complexidade Ciclomática

| Item | Valor |
|-----|------|
| Número de decisões | 1 |
| Fórmula | V(G) = decisões + 1 |
| Cálculo | V(G) = 1 + 1 |
| Resultado | **V(G) = 2** |

---

## 3. Caminhos Independentes

| Caminho | Descrição |
|--------|-----------|
| Caminho 1 | Início → soma = 0 → condição falsa → return soma |
| Caminho 2 | Início → soma = 0 → condição verdadeira → soma += i → volta para condição → eventualmente falso → return soma |

---

## 4. Casos de Teste do Laço

| Caso | n | Tipo de Teste | Execuções do Laço | Saída Esperada |
|-----|---|---------------|------------------|---------------|
| CT1 | 0 | Laço ignorado | 0 | 0 |
| CT2 | 1 | Laço executado uma vez | 1 | 0 |
| CT3 | 5 | Laço executado várias vezes | 5 | 10 |

---

## 5. Cálculo das Saídas Esperadas

| Caso | Execução | Resultado |
|-----|----------|-----------|
| CT1 | `range(0)` → nenhuma iteração | soma = 0 |
| CT2 | `i = 0 → soma = 0 + 0` | soma = 0 |
| CT3 | `0 + 1 + 2 + 3 + 4` | soma = 10 |

---

## 6. Resumo do Teste de Laço

| Tipo de Teste | Objetivo |
|---------------|----------|
| 0 iterações | verificar se o laço pode ser ignorado |
| 1 iteração | verificar execução mínima |
| várias iterações | verificar funcionamento normal do laço |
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
| Caminho 1  | Laços ignorados                    | 1 → 2 → 5              |
| Caminho 2  | Apenas laço interno executa        | 1 → 2 → 3 → 2 → 5      |
| Caminho 3  | Ambos os laços executam            | 1 → 2 → 3 → 4 → 3 → 2 → 5 |

## 4. Cenários de Teste e Execução do print

| Cenário | m | n | Descrição                                 | Execuções de print |
|---------|---|---|-------------------------------------------|--------------------|
| 1       | 0 | 0 | Ambos os laços são ignorados              | 0                  |
| 2       | 3 | 0 | Apenas laço j é ignorado                   | 0                  |
| 3       | 1 | 5 | Um laço executa uma vez, outro várias vezes | 5                  |
| 4       | 5 | 1 | Um laço executa uma vez, outro várias vezes | 5                  |
| 5       | 3 | 3 | Ambos os laços executam várias vezes       | 9                  |