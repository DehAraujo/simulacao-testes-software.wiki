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
<img width="694" height="561" alt="image" src="https://github.com/user-attachments/assets/c396e87c-7e41-4897-b96f-ff926ba36b5e" />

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

## Tabela de Casos de Teste

| Caso | Entrada        | Execução / Observações                       | Saída Esperada |
|------|----------------|---------------------------------------------|----------------|
| 1    | `[]`           | Lista vazia → não entra no `for`, total = 0 | "Abaixo"       |
| 2    | `[4]`          | `n > 0` e par → soma → total = 4           | "Abaixo"       |
| 3    | `[6,6]`        | `n > 0` e par → soma → total = 12          | "Acima"        |
| 4    | `[-3]`         | `n < 0` → total -= 1 → total = -1          | "Abaixo"       |
| 5    | `[5]`          | `n > 0` e ímpar → `continue`, total = 0    | "Abaixo"       |
| 6    | `[2, -1, 5, 8]`| Múltiplas iterações: +2, -1, continue, +8 → total = 9 | "Abaixo" |

## 5. Cobertura de Comandos (C0)

**Comandos a serem executados pelo menos uma vez:**

| Comando          | Casos de Teste que Cobrem |
|------------------|---------------------------|
| `total += n`     | `[6,6]`                  |
| `total -= 1`     | `[-1]`                   |
| `continue`       | `[5]`                     |
| `return "Acima"` | `[6,6]`                  |
| `return "Abaixo"`| `[6,6]`, `[-1]`, `[5]`  |

## Cobertura de Ramos (C1)

Cada decisão precisa ocorrer como **True** e **False**.

| Condição     | True      | False     |
|--------------|-----------|-----------|
| `n > 0`      | `[2]`     | `[-1]`    |
| `n % 2 == 0` | `[2]`     | `[3]`     |
| `n < 0`      | `[-1]`    | `[5]`     |
| `total > 10` | `[6,6]`   | `[2]`     |

## Cobertura de Condição (CC)

Para a expressão: `n > 0 and n % 2 == 0`

| n > 0 | n % 2 == 0 | Exemplo |
|-------|------------|---------|
| True  | True       | 4       |
| True  | False      | 5       |
| False | True       | -2      |
| False | False      | -3      |

## 6. Pares Def-Uso (Fluxo de Dados) de `total`

**Definições de `total`:**

- `total = 0`
- `total += n`
- `total -= 1`

**Uso de `total`:**

- Condição `total > 10`

**Tabela de Pares Def-Uso:**

| Definição     | Uso           |
|---------------|---------------|
| `total = 0`   | `total > 10`  |
| `total += n`  | `total > 10`  |
| `total -= 1`  | `total > 10`  |

import pytest
from src.teste_completo import analisar

# Teste completo cobrindo casos importantes
@pytest.mark.parametrize("numero, resultado_esperado", [
    ([], "Abaixo"),                  # Caso 1: lista vazia, 0 iterações
    ([4], "Abaixo"),                 # Caso 2: positivo par, total=4 < 10
    ([6, 6], "Acima"),               # Caso 3: positivo par, total=12 > 10
    ([-3], "Abaixo"),                # Caso 4: negativo, total -= 1
    ([5], "Abaixo"),                 # Caso 5: positivo ímpar, continue
    ([2, -1, 5, 8], "Abaixo"),       # Caso 6: várias iterações, total=9 < 10
])
def test_completo_analisar(numero, resultado_esperado):
    assert analisar(numero) == resultado_esperado