# 🧪 Exercício 5 – Testes de Mutação

📚 Disciplina: **Simulação e Teste de Software (CC8550)**  
👨‍🏫 Professor: **Prof. Luciano Rossi**  
🎓 Curso: **Ciência da Computação – Centro Universitário FEI**  
📅 Semestre: **1º Semestre de 2026**

---

# 🎯 Objetivo

O objetivo deste exercício é aplicar **testes de mutação (mutation testing)** para avaliar a qualidade de uma suíte de testes.

O teste de mutação é uma técnica de **teste estrutural (white-box)** que consiste em introduzir pequenas alterações no código (**mutantes**) e verificar se os testes existentes conseguem detectar essas alterações.

- ☠️ **Mutante morto** → os testes detectaram o erro  
- 🧬 **Mutante sobrevivente** → os testes não detectaram o erro

Se um teste falha ao executar um mutante, dizemos que o mutante foi **morto**. Caso os testes não detectem a alteração, o mutante **sobreviveu**, indicando possíveis falhas na suíte de testes.

---

# 📁 Estrutura do Projeto

<img width="723" height="534" alt="image" src="https://github.com/user-attachments/assets/eeae5a16-7dfc-4737-b193-05680f693978" />

---

# 🔧 Funções Testadas

As seguintes funções foram utilizadas para o exercício:

- 🔢 Classificação de números
- ➗ Cálculo de fatorial
- 📊 Maior entre dois números
- 📈 Média de uma lista de números
- 🔍 Verificação de número primo

Cada função possui uma suíte de **testes unitários implementados com pytest**.

---

# ✏️ Mutação Manual

Foram criados **10 mutantes manualmente**, modificando operadores no código para simular erros comuns de programação.

## 📊 Resultados

| Função | Mutante | Alteração | Testes executados | Testes que falharam | Status |
|------|------|------|------|------|------|
| classificar | M1 | `< → >` | 15 | 14 | ☠️ morto |
| classificar | M2 | `> → >=` | 15 | 15 | ☠️ morto |
| fatorial | M3 | `< → <=` | 16 | 1 | ☠️ morto |
| fatorial | M4 | `*= → +=` | 16 | 9 | ☠️ morto |
| maior | M5 | `> → <` | 24 | 19 | ☠️ morto |
| maior | M6 | `> → >=` | 24 | 0 | 🧬 vivo |
| media | M7 | `< → <=` | 15 | 1 | ☠️ morto |
| media | M8 | `+ → -` | 15 | 9 | ☠️ morto |
| primo | M9 | `<= → >=` | 30 | 11 | ☠️ morto |
| primo | M10 | `+= → *=` | 30 | 18 | ☠️ morto |

### 📈 Mutation Score (Mutação Manual)

Mutantes mortos: **9**  
Mutantes totais: **10**

---

# 🤖 Mutação Automática (Mutmut)

Foi utilizada a ferramenta **mutmut** para gerar mutantes automaticamente no código.

O mutmut cria diversas variações do código e executa os testes para verificar se os mutantes são detectados.

## 📊 Resultados

| Função | Mutantes | Mortos | Sobreviventes | Timeout |
|------|------|------|------|------|
| classificador_de_numeros | 10 | 10 | 0 | 0 |
| fatorial | 17 | 12 | 5 | 0 |
| maior | 1 | 0 | 1 | 0 |
| media | 16 | 8 | 8 | 0 |
| primo | 27 | 21 | 5 | 1 |

Total de mutantes gerados: **71**

- ☠️ Mutantes mortos: **51**
- 🧬 Mutantes sobreviventes: **19**
- ⏱️ Timeout: **1**

### 📈 Mutation Score (Mutmut)

---

# ⚖️ Comparação das Abordagens

| Abordagem | Mutantes | Mortos | Mutation Score |
|------|------|------|------|
| ✏️ Mutação Manual | 10 | 9 | **90%** |
| 🤖 Mutmut | 71 | 51 | **71.8%** |

A mutação manual permite analisar mutações específicas no código, enquanto a mutação automática gera uma quantidade maior de mutantes e revela cenários adicionais que podem não ter sido considerados manualmente.

---

# ⚙️ Como Executar

## Instalar dependências

```bash
pip install pytest mutmut

```
## Executar testes

pytest


## Executar mutação com mutmut


PYTHONPATH=src mutmut run

## Ver resultados


mutmut results


# 🧾 Conclusão

A análise de mutação permitiu avaliar a eficácia da suíte de testes desenvolvida para as funções do projeto.

Na mutação manual, a maioria dos mutantes foi detectada pelos testes, resultando em um Mutation Score de 90%, indicando boa cobertura para os cenários considerados.

Já utilizando a ferramenta mutmut, foram gerados mais mutantes automaticamente, resultando em um Mutation Score de aproximadamente 71.8%. Esse resultado mostra que ainda existem mutantes sobreviventes, indicando oportunidades de melhoria na suíte de testes.

Dessa forma, a análise de mutação demonstrou ser uma técnica eficaz para identificar fraquezas nos testes e melhorar a qualidade do software.