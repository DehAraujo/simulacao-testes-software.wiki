# 📝 Exercício 01 – Sistema de Validação de Notas

Disciplina: **Simulação e Teste de Software (CC8550)**  
Curso: **Ciência da Computação – FEI**  
Professor: **Luciano Rossi**

---

## 🎯 Objetivo do Exercício

Implementar e testar um sistema de validação e cálculo de notas aplicando conceitos fundamentais de:

- Teste de Unidade  
- Verificação e Validação (V&V)  
- Testes Positivos e Negativos  
- Tratamento de Exceções  
- Parametrização com pytest  
- Padrão AAA (Arrange–Act–Assert)

---

## 📂 Estrutura do Projeto

![Estrutura do Projeto](https://github.com/user-attachments/assets/bfdbe5c6-b70d-4826-9fe4-daf4b149c9a8)

A estrutura segue boas práticas do **pytest**:

- Arquivos de teste iniciam com `test_`
- Funções de teste iniciam com `test_`
- Separação entre código-fonte e testes

---

## 🧩 Funcionalidades Implementadas

### 1️⃣ validar_nota(nota)

Valida se a nota está no intervalo **[0, 10]**.

Retorna:

- `True` → Nota válida  
- `False` → Nota inválida

---

### 2️⃣ calcular_media(notas)

Calcula a média das notas válidas.

Regras:

- Ignora notas inválidas  
- Lança `ValueError` se lista estiver vazia  
- Lança `ValueError` se todas as notas forem inválidas

---

### 3️⃣ obter_situacao(media)

Classifica a situação do aluno:

| Média | Situação |
|------|---------|
| ≥ 7.0 | Aprovado |
| ≥ 5.0 e < 7.0 | Recuperação |
| < 5.0 | Reprovado |

Lança `ValueError` se a média for inválida.

---

### 4️⃣ calcular_estatisticas(notas)

Retorna um dicionário:

```python
{
  "media": float,
  "maior": float,
  "menor": float,
  "aprovados": int,
  "recuperacao": int,
  "reprovados": int
}










# Atividade 1 — Sistema de Notas

Implementação de um sistema simples para validação e cálculo de notas.

---

## Exercício

- [[Exercício 01 : Sistema de Notas]]

---

## Objetivo

Desenvolver funções para:

- Validação de notas (0 a 10)
- Cálculo da média
- Classificação da situação do aluno
- Tratamento de exceções

---

## Funcionalidades

- validar_nota(nota)
- calcular_media(notas)
- obter_situacao(media)

---

## Testes aplicados

- Testes positivos
- Testes negativos
- Testes de exceção
- Parametrização com pytest