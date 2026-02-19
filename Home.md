# 📚 Simulação e Teste de Software (CC8550)

Este repositório contém os exercícios desenvolvidos na disciplina **Simulação e Teste de Software**, ministrada no Centro Universitário FEI.

---

## 🎯 Objetivo da Disciplina

Aplicar técnicas formais de teste e validação para garantir:

- Confiabilidade
- Robustez
- Qualidade do software
- Conformidade com requisitos

---

## 📂 Exercícios Desenvolvidos

### 📝 Exercício 01 – Sistema de Notas

Implementação de um sistema para:

- Validação de notas (0 a 10)
- Cálculo de média
- Classificação de situação (Aprovado, Recuperação, Reprovado)
- Tratamento de exceções

Testes aplicados:
- Testes positivos
- Testes negativos
- Testes de exceção
- Parametrização com pytest

---

### 📝 Exercício 02 – Validação de CPF

Implementação de:

- Verificação de formato
- Cálculo de dígitos verificadores
- Validação completa do CPF

Testes aplicados:
- Testes parametrizados
- Casos válidos e inválidos
- Testes de exceção
- Cobertura de regras matemáticas do algoritmo

---

## 🧪 Tecnologias Utilizadas

- Python
- pytest
- Parametrização de testes
- Testes de exceção (`pytest.raises`)
- Estrutura `src/` e `tests/`

---

## ▶️ Como Executar os Testes

Na raiz do projeto:

python -m pytest -v

---

## 📊 Conceitos Aplicados

- Teste de Unidade
- Teste Funcional
- Verificação e Validação (V&V)
- Princípios FIRST
- Padrão AAA (Arrange – Act – Assert)
- Tratamento de exceções
