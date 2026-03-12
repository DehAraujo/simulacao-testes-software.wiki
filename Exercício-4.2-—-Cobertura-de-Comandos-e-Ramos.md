## Exercício 2 – Cobertura de Comandos e Ramos

### Código

```python
def classificar(x):
    if x > 100:
        return "Alto"
    if x > 50:
        return "Medio"
    return "Baixo"
```
## 1. Grafo de Fluxo de Controle (GFC)

<img width="371" height="641" alt="image" src="https://github.com/user-attachments/assets/1ba51d4c-1ad1-46f8-9c67-bb471a71dc98" />

## 2. Complexidade Ciclomática

V(G) = número de decisões + 1

Decisões no código:

1. x > 100

2. x > 50

Portanto:

V(G) = 2 + 1
V(G) = 3

Logo, existem 3 caminhos independentes.

## 3. Caminhos Independentes

I, 2, 3, 4, 5, F<br>
I, 2, 3, 4, 6, F<br>
I, 2, 4, 6, F <br>

## 4. Cobertura de Comandos (C0)

Cobertura de comandos exige executar **todas as instruções do programa pelo menos uma vez**.

## Conjunto mínimo de testes

| Caso | Entrada | Saída Esperada |
|------|--------|---------------|
| CT1  | 120    | Alto          |
| CT2  | 70     | Medio         |
| CT3  | 20     | Baixo         |

**Total necessário:** 3 casos de teste.

**Motivo:**  
Cada caso executa um dos retornos possíveis da função:

- **CT1:** executa `return "Alto"`  
- **CT2:** executa `return "Medio"`  
- **CT3:** executa `return "Baixo"`  

Assim, **todas as instruções do código são executadas pelo menos uma vez**, garantindo **Cobertura de Comandos (C0)**.

## 5. Cobertura de Ramos (C1)

Cobertura de ramos exige executar **todos os resultados possíveis das decisões** (verdadeiro e falso).

### Decisões do programa

**Decisão 1:** `x > 100`
- Verdadeiro
- Falso

**Decisão 2:** `x > 50`
- Verdadeiro
- Falso

### Cobertura de Ramos com 3 Testes

| Caso | Entrada | x > 100 | x > 50 | Saída |
|------|--------|---------|--------|-------|
| CT1  | 120    | V       | —      | Alto  |
| CT2  | 70     | F       | V      | Medio |
| CT3  | 20     | F       | F      | Baixo |

Com esses testes cobrimos todos os ramos das decisões:

- `x > 100` **verdadeiro**
- `x > 100` **falso**
- `x > 50` **verdadeiro**
- `x > 50` **falso**

- **CT1:** cobre `x > 100` **verdadeiro**  
- **CT2:** cobre `x > 100` **falso** e `x > 50` **verdadeiro**  
- **CT3:** cobre `x > 50` **falso**

✔ Assim, **todos os ramos das decisões são executados**, garantindo **Cobertura de Ramos (C1)**.