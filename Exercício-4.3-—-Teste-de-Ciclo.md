# Exercício 3 – Cobertura de Condição

## Código

```python
def acesso(idade, membro):
    if idade >= 18 and membro:
        return "Permitido"
    return "Negado"
```
## Grafo de Fluxo de Controle (Mermaid)
chat
<img width="431" height="286" alt="image" src="https://github.com/user-attachments/assets/3c2eaebe-af5d-4d23-a0ee-d9e053d11624" />

## 2. Complexidade Ciclomática

Número de decisões = **1**

Fórmula:

V(G) = decisões + 1

Cálculo:

V(G) = 1 + 1  
V(G) = **2**

## 3. Caminhos Independentes

1. idade >= 18 e membro = True → **Permitido**  
2. Condição falsa → **Negado**

---

## 4. Cobertura de Ramos (C1)

Cobertura de ramos exige executar:

- decisão **verdadeira**
- decisão **falsa**

| Caso | idade | membro | Saída Esperada |
|-----|------|------|----------------|
| CT1 | 20 | True | Permitido |
| CT2 | 16 | True | Negado |

**Total necessário:** 2 testes

---

## 5. Cobertura de Condição (CC)

Cada condição simples deve assumir **verdadeiro e falso**.

**Condições:**

- `idade >= 18`
- `membro`

**Combinações possíveis:**

| Caso | idade >= 18 | membro | Saída |
|-----|-------------|--------|-------|
| CT1 | V | V | Permitido |
| CT2 | V | F | Negado |
| CT3 | F | V | Negado |
| CT4 | F | F | Negado |

**Total necessário:** 4 testes

---

## 6. Comparação entre C1 e CC

| Critério | Nº de Casos de Teste |
|---------|----------------------|
| C1 (Cobertura de Ramos) | 2 |
| CC (Cobertura de Condição) | 4 |

**Diferença:**

- **C1** exige apenas que a decisão seja **verdadeira e falsa**.
- **CC** exige testar **todas as combinações das condições individuais**.

Assim, **Cobertura de Condição (CC) é mais rigorosa que Cobertura de Ramos (C1)**.

meu
<img width="382" height="513" alt="image" src="https://github.com/user-attachments/assets/9fac1a69-653b-448e-ba5a-f3af679fa296" />

## 2. Complexidade Ciclomática

Número de decisões = **1**

V(G) = decisões + 1

V(G) = 1 + 1

V(G) = **2**

---

## 3. Caminhos Independentes

1. idade >= 18 e membro = True → **Permitido**  
2. condição falsa → **Negado**

---

## 4. Cobertura de Condição (CC)

**Condições:**

- `idade >= 18`
- `membro`

**Casos de teste:**

| Caso | idade >= 18 | membro | Saída |
|------|-------------|--------|-------|
| CT1  | V | V | Permitido |
| CT2  | V | F | Negado |
| CT3  | F | F | Negado |

se idade for F ele nem vai verificar se é membro por isso 3
**C0 = 3**

---

## 5. Cobertura de Ramos (C1)

**Casos de teste:**

| Caso | idade >= 18 | membro | Saída |
|------|-------------|--------|-------|
| CT1 | V | V | Permitido |
| CT2 | V | F | Negado |
| CT3 | F | V | Negado | ???
| CT4 | F | F | Negado |

**C1 = 4**

---

## 6. Comparação

Sim, pois em **C0** são necessários **3 testes** para cobrir todas as condições, enquanto em **C1** são necessários **4 testes** para cobrir todos os ramos (**verdadeiro e falso**) das duas decisões.


