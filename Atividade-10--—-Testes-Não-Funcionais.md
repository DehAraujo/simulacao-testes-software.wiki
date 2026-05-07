# Teste Integrado de E-commerce

##  Testes Não Funcionais

**Disciplina:** <br>
Simulação e Teste de Software (CC8550)<br>
**Curso:** Ciência da Computação – FEI<br>
**Professor:** Luciano Rossi

---

##  Objetivo

Desenvolver um plano de testes não funcionais para um sistema de e-commerce que será utilizado durante a Black Friday, garantindo que o sistema suporte carga elevada, tenha bom desempenho e seja seguro.

---

##  Cenário

O sistema será utilizado em um evento de alta demanda (Black Friday), exigindo validação de desempenho, capacidade e segurança.

---

##  Requisitos do Sistema

*  10.000 usuários simultâneos
*  Tempo de resposta < 500ms (P95)
*  Throughput > 2000 requisições/segundo
*  Proteção contra ataques e acessos indevidos
*  Disponibilidade de 99.9%

---

##  Tipos de Testes Implementados

###  1. Teste de Desempenho

* Métrica: Tempo de resposta
* Objetivo: Garantir respostas rápidas
* Critério: < 500ms

---

###  2. Teste de Carga

* Métrica: Throughput (req/s)
* Objetivo: Simular uso real
* Critério: > 2000 req/s

---

###  3. Teste de Estresse

* Métrica: Ponto de quebra
* Objetivo: Identificar limite máximo do sistema
* Critério: > 15.000 usuários

---

###  4. Teste de Escalabilidade

* Métrica: Eficiência
* Objetivo: Avaliar crescimento do sistema
* Critério: > 80%

---

###  5. Teste de Segurança

* Métrica: Rate limiting
* Objetivo: Evitar abusos
* Critério: 100 req/min/IP

---

##  Estrutura do Projeto

```id="estrutura_nf"
projeto-ecommerce/
│── test_nao_funcional.py   # testes de desempenho, carga, estresse, etc.
│── requirements.txt        # dependências
│── README.md               # documentação
```

---

##  Tecnologias Utilizadas

* Python
* requests
* pytest

---

##  Instalação

```id="install_nf"
pip install -r requirements.txt
```

---

##  Execução dos Testes

```id="run_nf"
python -m pytest -v
```

---

##  Descrição dos Testes

###  Desempenho

Verifica o tempo de resposta de uma requisição HTTP.

###  Carga

Simula múltiplas requisições para medir throughput.

###  Estresse

Aumenta a carga até identificar falhas.

###  Escalabilidade

Compara desempenho com diferentes volumes de requisição.

###  Segurança

Simula múltiplas requisições para verificar controle de acesso.

---

##  Observações

* A API utilizada não possui limitações reais de segurança ou carga
* Alguns testes foram simulados para fins didáticos
* Os valores de métricas podem variar dependendo da rede

---

##  Resultado Esperado

Todos os testes devem passar, demonstrando que o sistema atende aos critérios definidos.

```id="result_nf"
5 passed
```

---

##  Conclusão

Os testes não funcionais são essenciais para garantir que o sistema funcione adequadamente em cenários reais de uso, especialmente em eventos de alta demanda como a Black Friday.

---
