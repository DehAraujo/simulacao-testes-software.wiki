# Exercício 7 — Fluxo de Dados

## Código analisado

```python
def desconto(preco, cliente_vip):
    total = preco
    if cliente_vip:
        desconto = preco * 0.2
        total = preco - desconto
    if total < 50:
        total = 50
    return total
```

---

# 1️⃣ Definições e Usos das Variáveis

| Variável | Definição | Uso |
|--------|--------|--------|
| preco | parâmetro da função | linha 2, 4, 5 |
| cliente_vip | parâmetro da função | linha 3 |
| desconto | linha 4 | linha 5 |
| total | linha 2, 5, 7 | linha 6, 8 |

---

# 2️⃣ Pares Def-Uso (DU-Pairs)

| Variável | Def | Uso | Par DU |
|--------|--------|--------|--------|
| preco | 1 | 2 | (1,2) |
| preco | 1 | 4 | (1,4) |
| preco | 1 | 5 | (1,5) |
| cliente_vip | 1 | 3 | (1,3) |
| desconto | 4 | 5 | (4,5) |
| total | 2 | 6 | (2,6) |
| total | 2 | 8 | (2,8) |
| total | 5 | 6 | (5,6) |
| total | 5 | 8 | (5,8) |
| total | 7 | 8 | (7,8) |

---

# 3️⃣ Casos de Teste — All-Defs

Cada definição deve alcançar pelo menos um uso.

| Caso | preco | cliente_vip | Caminho Exercitado | Resultado |
|------|------|-------------|-------------------|-----------|
| T1 | 100 | True | desconto aplicado | 80 |
| T2 | 40 | False | mínimo aplicado | 50 |
| T3 | 200 | False | fluxo sem desconto | 200 |

---

# 4️⃣ Casos de Teste — All-Uses

| Caso | preco | cliente_vip | Def-Uso coberto |
|------|------|-------------|----------------|
| T1 | 100 | True | (1,4), (4,5), (5,6), (5,8) |
| T2 | 40 | False | (2,6), (7,8) |
| T3 | 200 | False | (2,6), (2,8) |

---

# 5️⃣ Relação com Cobertura de Ramos (C1)

| Critério | O que garante |
|--------|--------|
| Cobertura de Ramos (C1) | Executa todos os ramos das decisões |
| Fluxo de Dados | Verifica relações entre definições e usos |

### Conclusão

A cobertura de ramos **não garante** que todos os pares **def-uso** sejam exercitados, pois ela verifica apenas se os ramos foram executados, enquanto a análise de fluxo de dados exige que cada definição alcance seus usos ao longo dos caminhos do programa.