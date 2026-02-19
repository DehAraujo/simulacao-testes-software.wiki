# 🪪 Exercício 02 – Sistema de Validação de CPF

Disciplina: Simulação e Teste de Software (CC8550)  
Curso: Ciência da Computação – FEI  
Professor: Luciano Rossi  

Baseado na Aula 02 – Teste de Unidade com pytest :contentReference[oaicite:1]{index=1}

---

## 🎯 Objetivo do Exercício

Implementar um sistema completo de validação de CPF aplicando técnicas profissionais de teste unitário com pytest.

O exercício inclui:

- Validação de formato (11 dígitos)
- Cálculo dos dígitos verificadores
- Formatação de CPF
- Testes automatizados utilizando boas práticas

---

## 📂 Estrutura do Projeto

<img width="803" height="228" alt="image" src="https://github.com/user-attachments/assets/21009f25-dc64-40a6-9046-6ed0a9e830cd" />


---


---

## 🧩 Funcionalidades Implementadas

### 1️⃣ validar_cpf(cpf: str) -> bool

Valida:

- Quantidade de dígitos (11)
- Se todos os caracteres são numéricos
- Se os dígitos verificadores estão corretos
- Rejeita CPFs com todos dígitos iguais

Retorna:
- `True` se válido
- `False` se inválido

---

### 2️⃣ formatar_cpf(cpf: str) -> str

Recebe CPF sem formatação:

"12345678901"

Retorna formatado:

"123.456.789-01"

---


Lança `ValueError` se CPF for inválido.

---

## 🧮 Algoritmo dos Dígitos Verificadores

O cálculo segue a regra oficial:

1. Multiplicação sequencial decrescente
2. Soma dos produtos
3. Cálculo do resto da divisão por 11
4. Regra:
   - Resto < 2 → dígito = 0
   - Caso contrário → 11 - resto

Processo repetido para o segundo dígito verificador.

---

## 🧪 Estratégia de Testes

Conforme requisitos da Aula 02 :contentReference[oaicite:2]{index=2}:

### ✔ Princípios FIRST

- Fast
- Independent
- Repeatable
- Self-validating
- Timely

---

### ✔ Padrão AAA

Cada teste segue:

- Arrange
- Act
- Assert

---

### ✔ Fixtures

Uso de fixtures para fornecer:

- Lista de CPFs válidos
- Lista de CPFs inválidos

---

### ✔ Parametrização

Uso de:

```python
@pytest.mark.parametrize(...)
```
---

### ✔ Testes de Exceção

Uso de:

```python
with pytest.raises(ValueError):
```

---

## 🧪 Casos de Teste Cobertos

- CPF válido padrão  
- CPF válido com zeros  
- CPF inválido (dígitos errados)  
- CPF com todos dígitos iguais  
- CPF com menos de 11 dígitos  
- CPF com mais de 11 dígitos  
- CPF com letras  
- CPF vazio  
- CPF `None`  
- Formatação válida  
- Formatação inválida (exceção)  

--- 


