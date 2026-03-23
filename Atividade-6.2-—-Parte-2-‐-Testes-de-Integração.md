# 🔗 Parte 2 — Testes de Integração com Repositório Real

Esta etapa da atividade tem como objetivo testar a integração entre os módulos:

- **Calculadora**
- **HistoricoRepositorio**

Diferente dos testes de unidade, aqui é utilizada a implementação real do repositório, sem uso de stubs ou mocks.

---

## 🎯 Objetivo

Verificar se os componentes do sistema funcionam corretamente em conjunto, garantindo:

- Comunicação correta entre os módulos
- Persistência adequada do histórico
- Consistência do estado do sistema

---

## 🧪 Testes Implementados

### 🔹 3.1 Operações Sequenciais

Verifica se múltiplas operações encadeadas produzem o resultado correto.

```python
self.calc.somar(2, 3)
self.calc.multiplicar(self.calc.obter_ultimo_resultado(), 4)
self.calc.dividir(self.calc.obter_ultimo_resultado(), 2)