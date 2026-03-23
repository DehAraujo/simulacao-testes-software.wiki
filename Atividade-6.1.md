# 🧪 Parte 1 — Testes de Unidade

Esta etapa da atividade tem como objetivo testar a classe **Calculadora** de forma isolada, sem depender da implementação real do repositório.

📄 Conforme especificado na atividade 

---

## 🎯 Objetivo

Validar o comportamento da calculadora em diferentes cenários, garantindo:

* Correção dos resultados
* Tratamento adequado de erros
* Robustez do sistema

---

## 🧩 Estratégia

Foi utilizado um **stub (MagicMock)** para simular o repositório:

```python
from unittest.mock import MagicMock

self.repo = MagicMock()
self.calc = Calculadora(self.repo)
```

Isso permite testar apenas a lógica da calculadora.

---

## 🧪 Tipos de Testes Implementados

### ✔ Testes de Entrada e Saída

* Verificam se os resultados das operações estão corretos
* Confirmam atualização do último resultado

---

### ✔ Testes de Tipagem

* Rejeitam tipos inválidos (string, None)
* Testam comportamento com booleanos

---

### ✔ Testes de Limite

* Valores próximos de zero
* Valores muito grandes
* Expoentes negativos e fracionários

---

### ✔ Testes Fora do Intervalo

* Divisão por zero
* Casos inválidos

---

### ✔ Testes de Mensagens de Erro

* Validação das mensagens retornadas
* Uso de `assertRaisesRegex`

---

### ✔ Testes de Fluxo de Controle

* Cobertura de todos os caminhos do código
* Testes para cada condição (`if`)

---

## 📊 Cobertura

Os testes atingiram:

```
100% de cobertura em calculadora.py
```

Isso garante que:

* Todos os métodos foram testados
* Todos os fluxos de execução foram exercitados

---

## 🚀 Execução dos Testes

```bash
python -m unittest discover -s tests -v
```

---

## ✅ Conclusão

Os testes de unidade garantem que a calculadora funciona corretamente de forma isolada, cobrindo:

* Casos normais
* Casos extremos
* Casos inválidos

Isso aumenta significativamente a confiabilidade do sistema.
