# Análise de Fluxo de Controle e Casos de Teste

## Código analisado

```python
def analisar(numeros):
    total = 0
    for n in numeros:
        if n > 0 and n % 2 == 0:
            total += n
        elif n < 0:
            total -= 1
        else:
            continue
    if total > 10:
        return "Acima"
    return "Abaixo"

```
## 2. Complexidade Ciclomática V(G)

**Número de decisões:**

- `for`
- `if n > 0`
- `n % 2 == 0`
- `elif n < 0`
- `if total > 10`

**Total de decisões = 5**

**Fórmula:**

\[
V(G) = total de decisões + 1
\]

**Resultado:**

\[
V(G) = 5 + 1 = 6
\]

## 3. Caminhos Independentes

**Conjunto possível de 6 caminhos independentes:**

1. Lista vazia → não entra no `for` → `total ≤ 10`
2. `n > 0` e par → soma → `total ≤ 10`
3. `n > 0` e par → soma → `total > 10`
4. `n < 0` → `total -= 1`
5. `n > 0` e ímpar → `continue`
6. Múltiplas iterações com diferentes condições

# Tabela de Casos de Teste

| Caso | Entrada        | Execução / Observações                       | Saída Esperada |
|------|----------------|---------------------------------------------|----------------|
| 1    | `[]`           | Lista vazia → não entra no `for`, total = 0 | "Abaixo"       |
| 2    | `[4]`          | `n > 0` e par → soma → total = 4           | "Abaixo"       |
| 3    | `[6,6]`        | `n > 0` e par → soma → total = 12          | "Acima"        |
| 4    | `[-3]`         | `n < 0` → total -= 1 → total = -1          | "Abaixo"       |
| 5    | `[5]`          | `n > 0` e ímpar → `continue`, total = 0    | "Abaixo"       |
| 6    | `[2, -1, 5, 8]`| Múltiplas iterações: +2, -1, continue, +8 → total = 9 | "Abaixo" |