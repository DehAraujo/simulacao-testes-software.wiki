# Simulação e Teste de Software (CC8550)
## Aula 04 — Técnicas de Caixa-Branca: Critérios de Cobertura Estrutural

**Professor:** Luciano Rossi  
**Curso:** Ciência da Computação — Centro Universitário FEI  
**Semestre:** 2º Semestre de 2025  

Este material contém os exercícios da atividade prática da Aula 04, focados em técnicas de **teste de software caixa-branca**.

## Objetivos da atividade

Aplicar técnicas de teste estrutural para:

- Construir **Grafos de Fluxo de Controle (GFC)**
- Calcular **Complexidade Ciclomática**
- Identificar **Caminhos Independentes**
- Elaborar **Casos de Teste**
- Aplicar critérios de cobertura:
  - **Cobertura de comandos (C0)**
  - **Cobertura de ramos (C1)**
  - **Cobertura de condição**
  - **Teste de ciclos**
  - **Teste de fluxo de dados**

Para **todos os exercícios**, deve-se:

1. Implementar o código
2. Desenhar o **grafo de fluxo de controle**
3. Calcular a **complexidade ciclomática**
4. Identificar **caminhos independentes**
5. Definir **casos de teste**

---

# Exercício 1 — Caminhos Independentes

## Código

```python
def verificar(n):
    if n > 0:
        if n % 2 == 0:
            return "Par positivo"
        else:
            return "Impar positivo"
    elif n < 0:
        return "Negativo"
    else:
        return "Zero"
```
# Grafo de Fluxo de Controle (GFC)

## Estrutura do Grafo

O grafo de fluxo de controle contém os seguintes nós:

- Início
- Condição **n > 0**
- Condição **n % 2 == 0**
- Retorno **Par positivo**
- Retorno **Impar positivo**
- Condição **n < 0**
- Retorno **Negativo**
- Retorno **Zero**

### Representação do Fluxo


<img width="643" height="655" alt="image" src="https://github.com/user-attachments/assets/a78a7292-8f1d-4b37-8559-561d3e994f44" />

---

# Complexidade Ciclomática

## Fórmulas

**1ª Fórmula**

\[
V(G) = E - N + 2P
\]

onde:

- **E** = número de arestas  
- **N** = número de nós  
- **P** = número de componentes conexos  

**2ª Fórmula (mais usada)**

\[
V(G) = número\ de\ decisões + 1
\]

---

## Decisões do Programa

1. **n > 0**
2. **n % 2 == 0**
3. **n < 0**

Portanto:

\[
V(G) = 3 + 1 = 4
\]

**Complexidade Ciclomática = 4**

Isso significa que existem **4 caminhos independentes** no programa.

---

# Caminhos Independentes

1. **n > 0** e **n % 2 == 0** → Par positivo  
2. **n > 0** e **n % 2 != 0** → Impar positivo  
3. **n < 0** → Negativo  
4. **n == 0** → Zero  

---

# Casos de Teste

| Caso | Entrada | Saída Esperada |
|-----|--------|---------------|
| CT1 | n = 4 | Par positivo |
| CT2 | n = 3 | Impar positivo |
| CT3 | n = -2 | Negativo |
| CT4 | n = 0 | Zero |

---

# Conclusão

A análise de **complexidade ciclomática** mostrou que o programa possui **4 caminhos independentes**.  
Portanto, **4 casos de teste** são suficientes para garantir a cobertura básica de caminhos no teste estrutural (caixa-branca).



<img width="426" height="479" alt="image" src="https://github.com/user-attachments/assets/7ba5de93-7aa7-40f6-bdb5-ec475eb2acb2" />
<img width="803" height="548" alt="image" src="https://github.com/user-attachments/assets/6afed4c2-efa3-4988-a425-ff8ebe2bd001" />
