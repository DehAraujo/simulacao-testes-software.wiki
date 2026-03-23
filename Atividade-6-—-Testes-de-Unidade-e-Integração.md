# 📚 Exercício 06 — Testes de Unidade e Integração

🧪 Simulação e Teste de Software (CC8550)
👨‍🏫 **Professor:** Prof. Luciano Rossi  
🎓 **Curso:** Ciência da Computação  
🏫 **Instituição:** Centro Universitário FEI  
📅 **Semestre:** 2º Semestre de 2025  

---

## **Objetivo**

O objetivo da atividade é aplicar na prática diferentes técnicas de teste, incluindo:

- Testes de unidade
- Testes de integração
- Uso de test doubles (stub e mock)
- Análise de cobertura com coverage.py

---

## 📌 Descrição do Sistema

O sistema é composto por dois módulos principais:

- **Calculadora** → realiza operações matemáticas
- **HistoricoRepositorio** → armazena o histórico das operações

---

## 🧪 Estrutura de Testes

### 🔹 Parte 1 — Testes de Unidade
- Testes isolados da calculadora
- Uso de **stub (MagicMock)** para simular o repositório
- Tipos de testes:
  - Entrada e saída
  - Tipagem
  - Limite
  - Valores fora do intervalo
  - Mensagens de erro
  - Fluxo de controle

---

### 🔹 Parte 2 — Testes de Integração
- Uso do repositório real
- Verificação de:
  - Operações sequenciais
  - Consistência do histórico

---

### 🔹 Parte 3 — Test Doubles
- **Stub** → isola comportamento
- **Mock** → verifica interações

Inclui:
- Verificação de chamadas ao método `salvar()`
- Validação dos argumentos enviados
- Detecção de bug na função `potencia`

---

## 🐞 Bug Identificado

Foi identificado um bug no método `potencia`:


self.repositorio.salvar(f"{base} * {expoente} = {resultado}")

## 📊 Cobertura de Testes

**🛠️ Execução:**

coverage run -m unittest discover -s tests<br>
coverage report

**✅ Resultado:**

src/calculadora.py → 100% de cobertura<br>
TOTAL → 100%

```python
