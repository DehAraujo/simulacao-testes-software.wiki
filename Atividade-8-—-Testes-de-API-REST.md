In# 🌐 Atividade — Testes de API REST

## 🧪 Exercício 08 — Suíte de Testes para API REST

**Disciplina:** Simulação e Teste de Software (CC8550)
**Curso:** Ciência da Computação – FEI
**Professor:** Luciano Rossi

---

## 🎯 Objetivo do Exercício

Construir uma suíte de testes automatizados para uma API REST pública, aplicando conceitos fundamentais de testes de sistema.

O objetivo é validar o funcionamento correto da API, incluindo comportamento esperado, tratamento de erros e desempenho.

---

## 📚 Conceitos Aplicados

Durante este exercício, foram aplicados os seguintes conceitos:

* ✅ Testes de Status Code
* ✅ Validação de Schema
* ✅ Testes Positivos e Negativos
* ✅ Testes CRUD (Create, Read, Update, Delete)
* ✅ Testes de Autenticação
* ✅ Testes de Performance
* ✅ Uso de Fixtures (setup/teardown)
* ✅ Organização com pytest

---

## 🌍 API Utilizada

**Nome:** JSONPlaceholder
**Link:** https://jsonplaceholder.typicode.com/

### 📌 Justificativa

A API JSONPlaceholder foi escolhida por ser pública, simples e adequada para testes de operações CRUD, permitindo validar diversos cenários sem necessidade de configuração complexa.

---

## ⚙️ Tecnologias Utilizadas

* Python
* requests
* pytest
* jsonschema

---

## 📂 Estrutura do Projeto

```id="projstruct8"
meu-projeto/
│── test_api.py         # suíte de testes
│── requirements.txt    # dependências
│── README.md           # documentação
```

---

## 🧪 Testes Implementados

A suíte contém os seguintes testes:

### ✔️ 1. GET em coleção

* Verifica status 200
* Garante que a lista não está vazia

### ✔️ 2. GET em recurso existente

* Verifica status 200
* Valida estrutura com jsonschema

### ✔️ 3. GET em recurso inexistente

* Verifica retorno 404

### ✔️ 4. POST (Create)

* Cria recurso
* Verifica status 201
* Confirma presença de ID

### ✔️ 5. UPDATE (PUT/PATCH)

* Atualiza recurso
* Verifica alteração dos dados

### ✔️ 6. DELETE

* Remove recurso
* Verifica status 200 ou 204

### ✔️ 7. Dados inválidos

* Envia dados incorretos
* Verifica retorno de erro (4xx quando aplicável)

### ✔️ 8. Autenticação

* Testa requisições com e sem token

### ✔️ 9. Fixture

* Criação automática de dados para testes
* Uso de setup e teardown

### ✔️ 10. Performance

* Verifica tempo de resposta (< 2 segundos)

---

## ⚠️ Observações Importantes

* A API JSONPlaceholder não valida completamente dados inválidos
* Não exige autenticação real (testes simulados)
* Alguns cenários foram adaptados para fins didáticos

---

## 📦 Instalação

1. Clone o repositório:

```id="clone8"
git clone https://github.com/seu-usuario/seu-repositorio.git
cd seu-repositorio
```

2. Instale as dependências:

```id="install8"
pip install -r requirements.txt
```

---

## ▶️ Execução dos Testes

Executar todos os testes:

```id="run8"
python -m pytest -v
```

Executar com exibição de prints:

```id="run8b"
python -m pytest -v -s
```

---

## 📊 Resultado Esperado

Todos os testes devem passar:

```id="result8"
10 passed
```

---

## 🚀 Conclusão

A suíte de testes desenvolvida garante a validação das principais funcionalidades de uma API REST, cobrindo operações CRUD, tratamento de erros, autenticação e desempenho, assegurando qualidade e confiabilidade do sistema.

---
