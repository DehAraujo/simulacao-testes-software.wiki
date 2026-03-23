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
## Grafo de fluxode controle.

<img width="597" height="531" alt="image" src="https://github.com/user-attachments/assets/b5aec1ae-3b3c-4d54-bbb5-fd30210da9b0" />Complexidade 


## Complexidade ciclomática

Número de decisões = 3
V(G) = decisões + 1
V(G) = 4

## Caminhos independentes

I, 2, 3, 5, F<br>
I, 2, 3, 6, F<br>
I, 2, 7, 8, F<br>
I, 2, 7, 10, F<br>

1. n > 0 e n % 2 == 0  
2. n > 0 e n % 2 ≠ 0  
3. n < 0  
4. n = 0  

### Casos de Teste

| Caso | Entrada | Saída Esperada |
|-----|--------|---------------|
| CT1 | 4 | Par positivo |
| CT2 | 3 | Impar positivo |
| CT3 | -2 | Negativo |
| CT4 | 0 | Zero |
