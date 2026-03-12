# Tabela – Resultado da Análise de Mutação

| Função | Mutante | Alteração | Testes executados | Testes que falharam | Status |
|------|------|-----------|------------------|-------------------|--------|
| classificar | M1 | < → > | 15 | 14 | morto |
| classificar | M2 | > → >= | 15 | 15 | morto |
| fatorial | M3 | < → <= | 16 | 1 | morto |
| fatorial | M4 | *= → += | 16 | 9 | morto |
| maior | M5 | > → < | 24 | 19 | morto |
| maior | M6 | > → >= | 24 | 0 | vivo |
| media | M7 | < → <= | 15 | 1 | morto |
| media | M8 | + → - | 15 | 9 | morto |
| primo | M9 | <= → >= | 30 | 11 | morto |
| primo | M10 | += → *= | 30 | 18 | morto |


## Mutation Score

Mutantes mortos: **9**  
Mutantes vivos: **1**  
Mutantes equivalentes: **0**  
Total de mutantes: **10**

### Fórmula

$$
Mutation\ Score = \frac{Mutantes\ mortos}{Mutantes\ totais - Mutantes\ equivalentes} * 100
$$

### Cálculo

$$
Mutation\ Score = \frac{9}{10 - 0}
$$

$$
Mutation\ Score = \frac{9}{10} = 0.9 = 90\%
$$

**Resultado:** A suíte de testes matou **9 dos 10 mutantes**, com **0 mutantes equivalentes**, resultando em um **Mutation Score de 90%**.
---
## Mutation Score

$$
Mutation\ Score = \frac{Mutantes\ mortos}{Mutantes\ totais}
$$

$$
Mutation\ Score = \frac{9}{10} = 0.9 = 90\%
$$

**Resultado:** A suíte de testes matou **9 dos 10 mutantes**, resultando em um **Mutation Score de 90%**.
<img width="657" height="146" alt="image" src="https://github.com/user-attachments/assets/496883c5-4ec9-4f8b-9f9d-965e0c23b424" />

## Resultado do Mutmut

| Função | Mutantes | Mortos | Sobreviventes | Timeout |
|------|------|------|------|------|
| classificador_de_numeros | 10 | 10 | 0 | 0 |
| fatorial | 17 | 12 | 5 | 0 |
| maior | 1 | 0 | 1 | 0 |
| media | 16 | 8 | 8 | 0 |
| primo | 27 | 21 | 5 | 1 |

Mutation Score = 51 / 71 = **71.8%**

<img width="1060" height="372" alt="image" src="https://github.com/user-attachments/assets/4ed8ec24-ec4f-4e8a-869e-9a4f47540c52" />
---

<img width="616" height="559" alt="image" src="https://github.com/user-attachments/assets/b34a77af-7059-4cb7-8679-8ec504d0afc1" />

--- 

# Comparação – Função Original vs Mutantes 

## Comparação – Função Classificador

| Entrada | Esperado | Original | Mutante 1 `< → >`| Mutante 2 `> → >=` |
|--------|----------|----------|-----------|-----------|
| -5 | negativo | negativo ✔ | zero ❌ | positivo ❌ |
| -8 | negativo | negativo ✔ | zero ❌ | positivo ❌ |
| -12 | negativo | negativo ✔ | zero ❌ | positivo ❌ |
| -100 | negativo | negativo ✔ | zero ❌ | positivo ❌ |
| -0.9 | negativo | negativo ✔ | zero ❌ | positivo ❌ |
| -0.1 | negativo | negativo ✔ | zero ❌ | positivo ❌ |
| -10000 | negativo | negativo ✔ | zero ❌ | positivo ❌ |
| 0 | zero | zero ✔ | zero ✔ | positivo ❌ |
| 0.0001 | positivo | positivo ✔ | negativo ❌ | negativo ❌ |
| 0.01 | positivo | positivo ✔ | negativo ❌ | negativo ❌ |
| 0.5 | positivo | positivo ✔ | negativo ❌ | negativo ❌ |
| 1 | positivo | positivo ✔ | negativo ❌ | negativo ❌ |
| 10000 | positivo | positivo ✔ | negativo ❌ | negativo ❌ |
| 500 | positivo | positivo ✔ | negativo ❌ | negativo ❌ |
| 600 | positivo | positivo ✔ | negativo ❌ | negativo ❌ |

---

## Comparação – Função Fatorial

| Entrada | Esperado | Original | Mutante 1 `< → <=` | Mutante 2 `*=  → +=` |
|--------|----------|----------|----------------|---------------|
| 0 | 1 | 1 ✔ | erro ❌ | 1 ✔ |
| 1 | 1 | 1 ✔ | 1 ✔ | 1 ✔ |
| 2 | 2 | 2 ✔ | 2 ✔ | 1 ❌ |
| 3 | 6 | 6 ✔ | 6 ✔ | 1 ❌ |
| 4 | 24 | 24 ✔ | 24 ✔ | 1 ❌ |
| 5 | 120 | 120 ✔ | 120 ✔ | 1 ❌ |
| 6 | 720 | 720 ✔ | 720 ✔ | 1 ❌ |
| 7 | 5040 | 5040 ✔ | 5040 ✔ | 1 ❌ |
| 8 | 40320 | 40320 ✔ | 40320 ✔ | 1 ❌ |
| 9 | 362880 | 362880 ✔ | 362880 ✔ | 1 ❌ |
| 10 | 3628800 | 3628800 ✔ | 3628800 ✔ | 1 ❌ |
| -1 | erro | erro ✔ | erro ✔ | erro ✔ |
| -4 | erro | erro ✔ | erro ✔ | erro ✔ |
| -5 | erro | erro ✔ | erro ✔ | erro ✔ |
| -7 | erro | erro ✔ | erro ✔ | erro ✔ |
| -10 | erro | erro ✔ | erro ✔ | erro ✔ |

---

## Comparação – Função Maior

| Entrada (a,b) | Esperado | Original | Mutante 1 `> → <` | Mutante 2 `> → >=` |
|---------------|----------|----------|-----------|-----------|
| (2,5) | 5 | 5 ✔ | 2 ❌ | 5 ✔ |
| (1,0) | 1 | 1 ✔ | 0 ❌ | 1 ✔ |
| (6,9) | 9 | 9 ✔ | 6 ❌ | 9 ✔ |
| (7,3) | 7 | 7 ✔ | 3 ❌ | 7 ✔ |
| (0,2) | 2 | 2 ✔ | 0 ❌ | 2 ✔ |
| (10,3) | 10 | 10 ✔ | 3 ❌ | 10 ✔ |
| (12,15) | 15 | 15 ✔ | 12 ❌ | 15 ✔ |
| (20,11) | 20 | 20 ✔ | 11 ❌ | 20 ✔ |
| (30,40) | 40 | 40 ✔ | 30 ❌ | 40 ✔ |
| (-2,-5) | -2 | -2 ✔ | -5 ❌ | -2 ✔ |
| (-15,-10) | -10 | -10 ✔ | -15 ❌ | -10 ✔ |
| (-20,-30) | -20 | -20 ✔ | -30 ❌ | -20 ✔ |
| (-50,-25) | -25 | -25 ✔ | -50 ❌ | -25 ✔ |
| (-3,5) | 5 | 5 ✔ | -3 ❌ | 5 ✔ |
| (-2,5) | 5 | 5 ✔ | -2 ❌ | 5 ✔ |
| (-1,3) | 3 | 3 ✔ | -1 ❌ | 3 ✔ |
| (-6,9) | 9 | 9 ✔ | -6 ❌ | 9 ✔ |
| (-10,2) | 2 | 2 ✔ | -10 ❌ | 2 ✔ |
| (4,-8) | 4 | 4 ✔ | -8 ❌ | 4 ✔ |
| (7,7) | 7 | 7 ✔ | 7 ✔ | 7 ✔ |
| (5,5) | 5 | 5 ✔ | 5 ✔ | 5 ✔ |
| (0,0) | 0 | 0 ✔ | 0 ✔ | 0 ✔ |
| (-5,-5) | -5 | -5 ✔ | -5 ✔ | -5 ✔ |
| (-10,-10) | -10 | -10 ✔ | -10 ✔ | -10 ✔ |

---

# Comparação – Função Média

| Entrada | Esperado | Original | Mutante 1 (`<=`) | Mutante 2 (`-`) |
|--------|---------|---------|------------------|----------------|
| [2,2] | 2 | 2 ✔ | 2 ✔ | -2 ❌ |
| [4,6] | 5 | 5 ✔ | 5 ✔ | -5 ❌ |
| [10,20] | 15 | 15 ✔ | 15 ✔ | -15 ❌ |
| [5,7,9] | 7 | 7 ✔ | 7 ✔ | -7 ❌ |
| [0,0] | 0 | 0 ✔ | erro ❌ | 0 ✔ |
| [1,1,2] | 1.33 | 1.33 ✔ | 1.33 ✔ | -1.33 ❌ |
| [5,5,5] | 5 | 5 ✔ | 5 ✔ | -5 ❌ |
| [100,300] | 200 | 200 ✔ | 200 ✔ | -200 ❌ |
| [4,6,8] | 6 | 6 ✔ | 6 ✔ | -6 ❌ |
| [10,18] | 14 | 14 ✔ | 14 ✔ | -14 ❌ |
| [] | erro | erro ✔ | erro ✔ | erro ✔ |
| [-1,5] | erro | erro ✔ | erro ✔ | erro ✔ |
| [-2,3] | erro | erro ✔ | erro ✔ | erro ✔ |
| [-5,10] | erro | erro ✔ | erro ✔ | erro ✔ |
| [-7,7] | erro | erro ✔ | erro ✔ | erro ✔ |

---

# Comparação – Função Primo

| Entrada | Esperado | Original | Mutante 1 (`>=`) | Mutante 2 (`*=1`) |
|--------|---------|---------|------------------|------------------|
| 2 | True | True ✔ | False ❌ | erro ❌ |
| 3 | True | True ✔ | False ❌ | erro ❌ |
| 5 | True | True ✔ | False ❌ | erro ❌ |
| 7 | True | True ✔ | False ❌ | erro ❌ |
| 11 | True | True ✔ | False ❌ | erro ❌ |
| 13 | True | True ✔ | False ❌ | erro ❌ |
| 17 | True | True ✔ | False ❌ | erro ❌ |
| 19 | True | True ✔ | False ❌ | erro ❌ |
| 23 | True | True ✔ | False ❌ | erro ❌ |
| 29 | True | True ✔ | False ❌ | erro ❌ |
| 0 | False | False ✔ | False ❌ | False ✔ |
| 1 | False | False ✔ | False ✔ | False ✔ |
| 4 | False | False ✔ | False ✔ | erro ❌ |
| 6 | False | False ✔ | False ✔ | erro ❌ |
| 8 | False | False ✔ | False ✔ | erro ❌ |
| 9 | False | False ✔ | False ✔ | erro ❌ |
| 10 | False | False ✔ | False ✔ | erro ❌ |
| 12 | False | False ✔ | False ✔ | erro ❌ |
| 14 | False | False ✔ | False ✔ | erro ❌ |
| 15 | False | False ✔ | False ✔ | erro ❌ |
| -1 | erro | erro ✔ | erro ✔ | erro ✔ |
| -2 | erro | erro ✔ | erro ✔ | erro ✔ |
| -3 | erro | erro ✔ | erro ✔ | erro ✔ |
| -4 | erro | erro ✔ | erro ✔ | erro ✔ |
| -5 | erro | erro ✔ | erro ✔ | erro ✔ |
| -7 | erro | erro ✔ | erro ✔ | erro ✔ |
| -15 | erro | erro ✔ | erro ✔ | erro ✔ |
| -25 | erro | erro ✔ | erro ✔ | erro ✔ |
| -100 | erro | erro ✔ | erro ✔ | erro ✔ |
| -120 | erro | erro ✔ | erro ✔ | erro ✔ |

---




