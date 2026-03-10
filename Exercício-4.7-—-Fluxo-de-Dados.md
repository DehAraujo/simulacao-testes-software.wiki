# Exercício 7 – Fluxo de Dados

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
## 1. Definições e Usos de Variáveis

| Variável      | Definição (atribuição)          | Uso (leitura)          |
|---------------|--------------------------------|-----------------------|
| `preco`       | Parâmetro da função            | Linha 2, 4, 5         |
| `cliente_vip` | Parâmetro da função            | Linha 3                |
| `total`       | Linha 2, Linha 5, Linha 7     | Linha 6, Linha 7, Linha 8 |
| `desconto`    | Linha 4                        | Linha 5               |

## 2. Pares Def-Uso (DU-Pairs)

| Variável       | Definição                | Uso            |
|----------------|--------------------------|----------------|
| `preco`        | Parâmetro da função      | Linha 2, 4, 5  |
| `cliente_vip`  | Parâmetro da função      | Linha 3        |
| `total`        | Linha 2, 5, 7            | Linha 6, 7, 8  |
| `desconto`     | Linha 4 (se `cliente_vip`) | Linha 5        |

## 3. Casos de Teste para All-Defs e All-Uses

| Caso                           | Entrada                                      | Resultado Esperado |
|--------------------------------|----------------------------------------------|--------------------|
| Cliente VIP, preço alto        | `desconto(preco=100, cliente_vip=True)`     | `80.0`             |
| Cliente VIP, preço baixo       | `desconto(preco=40, cliente_vip=True)`      | `50`               |
| Cliente não VIP, preço baixo   | `desconto(preco=40, cliente_vip=False)`     | `50`               |
| Cliente não VIP, preço alto    | `desconto(preco=100, cliente_vip=False)`    | `100`              |


## 4. Par def-uso não coberto pela cobertura de ramos (C1)

| Variável      | Linha de Definição | Linha de Uso | Condição para o Uso          | Coberto pela Cobertura de Ramos? | Observação                                                         |
|---------------|------------------|-------------|----------------------------|---------------------------------|-------------------------------------------------------------------|
| desconto      | 4                | 5           | cliente_vip == True        | Não                             | Quando cliente_vip é False, o bloco não é executado; cobertura de ramos não garante cobertura do par def-uso. |
| cliente_vip   | 3                | 4           | Sempre (linha 4 avalia a variável) | Sim                             | Teste de ramos garante True e False para cliente_vip.             |

O par def-uso da variável desconto (definida na linha 4 e usada na linha 5) ocorre somente quando cliente_vip é True.
Quando cliente_vip é False, esse bloco não é executado, portanto a definição e uso de desconto não ocorre.
Embora a cobertura de ramos teste a condição cliente_vip como True e False, não garante que o par def-uso da variável desconto seja sempre coberto.
Logo, existe pelo menos um par def-uso que não é coberto apenas pela cobertura de ramos.