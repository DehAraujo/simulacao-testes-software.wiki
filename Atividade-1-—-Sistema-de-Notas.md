# 📝 Exercício 01 – Sistema de Validação de Notas

Disciplina: Simulação e Teste de Software (CC8550)  
Curso: Ciência da Computação – FEI  
Professor: Luciano Rossi  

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


<img width="789" height="206" alt="image" src="https://github.com/user-attachments/assets/bfdbe5c6-b70d-4826-9fe4-daf4b149c9a8" />


A estrutura segue as boas práticas do pytest:

- Arquivos de teste iniciam com `test_`
- Funções de teste iniciam com `test_`
- Separação entre código-fonte e testes

---

## 🧩 Funcionalidades Implementadas

### 1️⃣ validar_nota(nota)

Valida se a nota está no intervalo `[0, 10]`.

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
|--------|----------|
| ≥ 7.0 | Aprovado |
| ≥ 5.0 e < 7.0 | Recuperação |
| < 5.0 | Reprovado |

Lança `ValueError` se a média for inválida.

---

### 4️⃣ calcular_estatisticas(notas)

Retorna um dicionário com:

```python
{
  "media": float,
  "maior": float,
  "menor": float,
  "aprovados": int,
  "recuperacao": int,
  "reprovados": int
}
```
---

### 5️⃣ normalizar_notas(notas, nota_maxima)

Converte notas para escala 0–10.

Lança `ValueError` se:

- `nota_maxima <= 0`
- Existirem notas fora do intervalo permitido

---

## 🧪 Estratégia de Testes

Foram implementados:

### ✔ Testes Positivos
Validam comportamento correto com entradas válidas.

### ✔ Testes Negativos
Verificam rejeição de entradas inválidas.

### ✔ Testes de Exceção
Uso de:

```python
with pytest.raises(ValueError):
```
---

## 📚 Conceitos Aplicados

- ✔ Erro → Defeito → Falha  
- ✔ Verificação vs Validação (V&V)  
- ✔ Teste Funcional  
- ✔ Teste de Unidade  
- ✔ Casos de Borda (0 e 10)  
- ✔ Tratamento de Exceções  
- ✔ Princípios FIRST  
- ✔ Padrão AAA  

---

## ▶️ Como Executar os Testes

Na raiz do projeto:

```bash
python -m pytest -v
```

---

## 🏁 Resultado

O sistema atende aos requisitos especificados e possui cobertura abrangente de testes, garantindo:

- Robustez  
- Confiabilidade  
- Qualidade validada por testes automatizados  
- Conformidade com especificação da atividade  

