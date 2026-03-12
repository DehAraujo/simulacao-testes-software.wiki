# Atividade 4 — Teste de Caixa-Branca

# 🧪 Simulação e Teste de Software (CC8550)

## 📚 Aula 04 — Técnicas Caixa-Branca: Critérios de Cobertura Estrutural

👨‍🏫 **Professor:** Prof. Luciano Rossi  
🎓 **Curso:** Ciência da Computação  
🏫 **Instituição:** Centro Universitário FEI  
📅 **Semestre:** 2º Semestre de 2025  

---

# 🎯 Objetivo

Esta atividade prática tem como objetivo aplicar técnicas de **teste estrutural (caixa-branca)** para analisar o comportamento de diferentes trechos de código.

Os exercícios exploram conceitos como:

- 🔄 Grafo de Fluxo de Controle (GFC)
- 📊 Complexidade Ciclomática
- 🧭 Caminhos Independentes
- ✔️ Cobertura de Comandos (C0)
- 🔀 Cobertura de Ramos (C1)
- 🔍 Cobertura de Condição (CC)
- 🔁 Testes de Laços
- 📌 Fluxo de Dados (Def-Use)

Para todos os exercícios foram implementados **casos de teste em Python**.

---

# 1️⃣ Exercício 1 — Caminhos Independentes

## 💻 Código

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

## 📝 Tarefas

- 📉 Desenhar o **grafo de fluxo de controle**
- 📊 Calcular a **complexidade ciclomática**
- 🧭 Identificar os **caminhos independentes**
- 🧪 Definir os **casos de teste**

---

# 2️⃣ Exercício 2 — Cobertura de Comandos e Ramos

## 💻 Código

```python
def classificar(x):
    if x > 100:
        return "Alto"
    if x > 50:
        return "Medio"
    return "Baixo"
```

## 📝 Tarefas

- 📉 Desenhar o **grafo de fluxo de controle**
- 📊 Calcular **V(G)**
- 🧭 Identificar **caminhos independentes**

### ✔️ Cobertura de Comandos (C0)

Executar **todos os comandos** pelo menos uma vez.

### 🔀 Cobertura de Ramos (C1)

Executar **todos os ramos das decisões**.

---

# 3️⃣ Exercício 3 — Cobertura de Condição

## 💻 Código

```python
def acesso(idade, membro):
    if idade >= 18 and membro:
        return "Permitido"
    return "Negado"
```

## 📝 Tarefas

- 📉 Desenhar o **Grafo de Fluxo de Controle**
- 📊 Calcular **V(G)**
- 🧭 Identificar **caminhos independentes**

Criar testes para **Cobertura de Condição (CC)** explorando:

| idade >= 18 | membro |
|-------------|--------|
| False | False |
| False | True |
| True | False |
| True | True |

Comparar com **Cobertura de Ramos (C1)**.

---

# 4️⃣ Exercício 4 — Teste de Ciclo

## 💻 Código

```python
def somar_ate(n):
    soma = 0
    for i in range(n):
        soma += i
    return soma
```

## 🧪 Cenários de teste

| Caso | Iterações |
|-----|----------|
| 🔁 Laço ignorado | 0 |
| 🔁 Executado uma vez | 1 |
| 🔁 Executado várias vezes | n > 1 |

---

# 5️⃣ Exercício 5 — Teste de Ciclo Aninhado

## 💻 Código

```python
def percorrer_matriz(m, n):
    for i in range(m):
        for j in range(n):
            print(f"Posicao ({i}, {j})")
```

## 🧪 Cenários de teste

| Caso | m | n | Execuções do print |
|----|----|----|----------------|
| Ambos ignorados | 0 | 0 | 0 |
| Apenas j ignorado | 1 | 0 | 0 |
| Um executa uma vez e outro várias | 1 | 3 | 3 |
| Ambos várias vezes | 3 | 3 | 9 |

---

# 6️⃣ Exercício 6 — Teste Completo

## 💻 Código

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

## 📝 Tarefas

Criar testes para:

- ✔️ Cobertura de comandos (C0)
- 🔀 Cobertura de ramos (C1)
- 🔍 Cobertura de condição (CC)

Explorar comportamento do laço:

| Iterações |
|-----------|
| 0 |
| 1 |
| várias |

Analisar também **pares Def-Use da variável `total`**.

---

# 7️⃣ Exercício 7 — Fluxo de Dados

## 💻 Código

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

## 📝 Tarefas

- 🔎 Identificar **definições e usos das variáveis**
- 📌 Listar **pares Def-Use (DU-pairs)**
- 🧪 Criar testes para:

### ✔️ All-Defs

Cada definição deve alcançar **pelo menos um uso**.

### ✔️ All-Uses

Todos os pares **Def-Use devem ser exercitados**.

---

# 🛠 Tecnologias Utilizadas

- 🐍 Python
- 🧪 Pytest
- 🌳 Git
- 🐙 GitHub

---

# 📂 Estrutura do Projeto

```
Exercicio04
│
├── Exercicio4.1
├── Exercicio4.2
├── Exercicio4.3
├── Exercicio4.4
├── Exercicio4.5
├── Exercicio4.6
└── Exercicio4.7
```

---

# 🏁 Conclusão

A aplicação das técnicas de **teste estrutural** permite:

- 🔍 identificar caminhos não testados
- ✔️ aumentar a cobertura de testes
- 🧠 melhorar a qualidade do software

Essas técnicas ajudam a garantir **maior confiabilidade e robustez no desenvolvimento de sistemas**.