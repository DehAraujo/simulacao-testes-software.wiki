# Sistema de Estoque com TDD

## Descrição
Este projeto implementa um sistema de controle de estoque utilizando a metodologia **TDD (Test-Driven Development)**.

A abordagem seguida foi baseada no ciclo:
- 🔴 RED: escrever teste que falha
- 🟢 GREEN: implementar código mínimo
- 🔵 REFACTOR: melhorar o código mantendo os testes passando

---

## Objetivo
Garantir que todas as funcionalidades do sistema sejam desenvolvidas com base em testes automatizados, promovendo:
- Código confiável
- Baixo acoplamento
- Alta coesão
- Facilidade de manutenção

---

## Funcionalidades

- `adicionar_produto(nome, quantidade)`
- `remover_produto(nome, quantidade)`
- `consultar_quantidade(nome)`
- `listar_produtos()`
- `produto_mais_estocado()`

---

## Regras de Negócio

- Não é permitido adicionar/remover quantidade ≤ 0
- Não é possível remover mais do que o disponível
- Produto existente soma quantidade (não substitui)
- Produto inexistente retorna 0 na consulta
- Se o estoque estiver vazio → retorna `None`

---

## Testes

Os testes foram implementados utilizando `unittest`.

- Cada funcionalidade foi criada seguindo TDD  
- Primeiro o teste foi escrito (RED)  
- Depois o código mínimo foi implementado (GREEN)  
- Por fim, melhorias foram aplicadas (REFACTOR)  

Exemplo:

```python
def test_adicionar_produto():
    estoque = Estoque()
    estoque.adicionar_produto("Arroz", 10)
    assert estoque.consultar_quantidade("Arroz") == 10