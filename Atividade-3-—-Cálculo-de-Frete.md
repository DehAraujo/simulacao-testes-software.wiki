# 📘 Exercício 03 – Sistema de Cálculo de Frete

**Disciplina:** Simulação e Teste de Software (CC8550)  
**Professor:** Luciano Rossi  
**Curso:** Ciência da Computação – Centro Universitário FEI  
**Semestre:** 1º Semestre de 2026  

---

# 📌 Objetivo

Implementar e testar um sistema de cálculo de frete aplicando técnicas de **teste caixa-preta**, incluindo:

- Classes de Equivalência  
- Análise de Valor Limite  
- Tabela de Decisão  
- Property-Based Testing com Hypothesis  

---

# 🚚 Especificação do Sistema

## Regras de Cálculo

### 📦 Peso

- Até 1 kg → R$ 10,00  
- De 1 kg a 5 kg → R$ 15,00  
- De 5 kg a 20 kg → R$ 25,00  
- Acima de 20 kg → **erro**
- Peso zero ou negativo → **erro**

---

### 🌎 Destino

- Nacional mesma região → sem acréscimo  
- Nacional outra região → +50%  
- Internacional → +100%  

---

### 💰 Valor do Pedido

- Pedido acima de R$ 200,00 → **frete grátis**

---

# 🧠 Técnicas de Teste Aplicadas

---

# 1️⃣ Classes de Equivalência

## 🔹 Parâmetro: Peso

| Classe | Intervalo | Tipo |
|--------|------------|------|
| CE1 | peso ≤ 0 | Inválida |
| CE2 | 0 < peso ≤ 1 | Válida |
| CE3 | 1 < peso ≤ 5 | Válida |
| CE4 | 5 < peso ≤ 20 | Válida |
| CE5 | peso > 20 | Inválida |

---

## 🔹 Parâmetro: Destino

| Classe | Valor | Tipo |
|--------|--------|------|
| CE6 | mesma_regiao | Válida |
| CE7 | outra_regiao | Válida |
| CE8 | internacional | Válida |
| CE9 | outro valor | Inválida |

---

## 🔹 Parâmetro: Valor do Pedido

| Classe | Intervalo | Tipo |
|--------|------------|------|
| CE10 | valor ≤ 0 | Inválida |
| CE11 | 0 < valor ≤ 200 | Válida |
| CE12 | valor > 200 | Válida (frete grátis) |

---

# 2️⃣ Análise de Valor Limite

## 📌 Fronteiras Identificadas

- 0 kg  
- 1 kg  
- 5 kg  
- 20 kg  
- 200 reais  

## 📌 Valores Canônicos

### Fronteira 1 kg
- 0.9  
- 1.0  
- 1.1  

### Fronteira 5 kg
- 4.9  
- 5.0  
- 5.1  

### Fronteira 20 kg
- 19.9  
- 20.0  
- 20.1  

### Fronteira 200 reais
- 199.99  
- 200.00  
- 200.01  

---

# 3️⃣ Tabela de Decisão

Condições consideradas:

- Peso inválido?
- Peso > 20?
- Valor > 200?
- Tipo de destino?

| Regra | Peso inválido | Peso > 20 | Valor > 200 | Destino | Ação |
|--------|---------------|------------|--------------|----------|-------|
| R1 | Sim | - | - | - | Erro |
| R2 | Não | Sim | - | - | Erro |
| R3 | Não | Não | Sim | Qualquer | Frete = 0 |
| R4 | Não | Não | Não | mesma_regiao | Frete base |
| R5 | Não | Não | Não | outra_regiao | Base +50% |
| R6 | Não | Não | Não | internacional | Base +100% |

---

# 4️⃣ Property-Based Testing

Framework utilizado: **Hypothesis**

## ✅ Propriedades Verificadas

### 🔹 Propriedade 1 – Frete nunca é negativo

---

### 🔹 Propriedade 2 – Pedido acima de R$ 200 retorna frete zero

---

### 🔹 Propriedade 3 – Outra região ≥ mesma região

---

# 🧪 Estratégia de Teste

Foram implementados:

- 5 testes de classes de equivalência
- 9 testes de valores limite
- 6 regras da tabela de decisão
- 2 testes de entradas inválidas
- 3 propriedades com Hypothesis

Execução:

```bash
python -m pytest -v

```
<img width="716" height="188" alt="image" src="https://github.com/user-attachments/assets/b0ea926b-13c1-48e0-a8ab-3aaa7f26fc22" />

---

# 📚 Conceitos Aplicados

- **Teste Caixa-Preta**
- **Particionamento em Classes de Equivalência**
- **Análise de Valor Limite**
- **Tabela de Decisão**
- **Property-Based Testing**
- **Redução do problema da exaustividade**

---

# 🎯 Conclusão

A aplicação das técnicas de teste caixa-preta permitiu:

- Redução significativa do número de testes  
- Alta cobertura comportamental  
- Validação sistemática das regras de negócio  
- Identificação de possíveis erros em fronteiras  
- Verificação de propriedades universais do sistema  

O uso do **Hypothesis** complementou os testes tradicionais, aumentando a robustez e a confiabilidade da validação.