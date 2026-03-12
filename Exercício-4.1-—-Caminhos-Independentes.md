# Exercício 4.1 — Caminhos Independentes

## Código

```python
def verificar(n):
    if n > 0:
        if n % 2 == 0:
            return "Par positivo"
        else:
            return "Impar positivo"
    elif n < 0:
        return "Negativo"
    else:
        return "Zero"

```
<img width="597" height="531" alt="image" src="https://github.com/user-attachments/assets/b5aec1ae-3b3c-4d54-bbb5-fd30210da9b0" />Complexidade 

Ciclomática

Número de decisões = 3
V(G) = decisões + 1
V(G) = 4


<img width="647" height="401" alt="image" src="https://github.com/user-attachments/assets/06c2b0ec-695f-44e5-89bc-8499a1fe7af4" />
