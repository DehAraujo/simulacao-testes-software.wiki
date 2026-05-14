# Exercício 11 — Pipeline de CI/CD com GitHub Actions

## Descrição

Este exercício tem como objetivo praticar a criação de um pipeline de integração contínua (CI/CD) utilizando GitHub Actions. O pipeline automatiza a verificação de qualidade do código a cada push ou pull request na branch `main`.

---

## Tecnologias utilizadas

- Python 3.11
- pytest + pytest-cov (testes e cobertura)
- flake8 (lint)
- GitHub Actions (pipeline CI/CD)

---

## Estrutura do repositório

```
teste_de_software/
├── .github/
│   └── workflows/
│       └── ci.yml          # Pipeline de CI/CD
├── calculadora.py          # Módulo com as funções matemáticas
├── test_calculadora.py     # Testes unitários
├── requirements.txt        # Dependências do projeto
└── README.md
```

---

## O pipeline — ci.yml

O pipeline roda automaticamente em todo `push` e `pull_request` para a branch `main` e executa as seguintes etapas:

| Etapa | O que faz |
|---|---|
| Checkout | Baixa o código do repositório |
| Setup Python | Configura o Python 3.11 |
| Instalar dependências | Roda `pip install -r requirements.txt` |
| Lint | Verifica estilo com `flake8` |
| Testes com cobertura | Roda `pytest` e exige mínimo de 80% de cobertura |
| Publicar relatório | Salva o relatório HTML de cobertura como artefato |

---

## O que é Lint?

Lint é uma ferramenta que analisa o código em busca de erros de estilo e formatação sem executar o programa. O **flake8** foi utilizado neste projeto e verificou:

- **F401** — imports não utilizados
- **F811** — imports duplicados
- **W292** — arquivo sem newline no final
- **W293** — linha em branco contendo espaços

---

## Progressão do pipeline

### 1. Pipeline vermelho — cobertura insuficiente

Ao criar o pipeline inicialmente, ele falhou porque:

- A cobertura estava em **69%** (abaixo do mínimo de 80%)
- As funções `divisao`, `percentual` e `eh_par` não tinham testes suficientes
- Erros de lint foram detectados no arquivo de testes

### 2. Correção dos testes

Foram adicionados os testes que faltavam:

```python
# divisao
def test_divisao_por_zero():
    with pytest.raises(ValueError):
        divisao(10, 0)

def test_divisao_resultado_decimal():
    assert divisao(7, 2) == 3.5

# percentual
def test_percentual_valido():
    assert percentual(200, 10) == 20.0

def test_percentual_negativo():
    with pytest.raises(ValueError):
        percentual(100, -5)

# eh_par
def test_eh_par_true():
    assert eh_par(4) is True

def test_eh_par_false():
    assert eh_par(5) is False
```

### 3. Pipeline verde — 100% de cobertura

Após as correções, a cobertura atingiu **100%** e o pipeline ficou verde.

```
Name                  Stmts   Miss  Cover
-----------------------------------------
calculadora.py           16      0   100%
test_calculadora.py      34      0   100%
-----------------------------------------
TOTAL                    50      0   100%
```

---

## Como rodar localmente

```bash
# Instalar dependências
pip install -r requirements.txt

# Rodar o lint
python -m flake8 . --max-line-length=100

# Rodar os testes com cobertura
python -m pytest --cov=. --cov-report=term-missing

# Simular o comportamento do CI (exige 80%)
python -m pytest --cov=. --cov-report=term-missing --cov-fail-under=80
```

---

## Histórico de commits

| Commit | Resultado no CI |
|---|---|
| `ci: adiciona pipeline inicial` | 🔴 falha — cobertura < 80% |
| `test: completa cobertura para divisao, percentual e eh_par` | ✅ passa |
| `fix: corrige lint W292 e W293` | ✅ passa |

---

## Conclusão

O exercício demonstrou na prática o ciclo de CI/CD:

1. Criar o pipeline automatizado
2. Observar a falha e identificar o problema nos logs
3. Corrigir o código e verificar que o pipeline fica verde

A integração contínua garante que todo código enviado ao repositório passa por verificações automáticas de qualidade antes de ser integrado à branch principal.
