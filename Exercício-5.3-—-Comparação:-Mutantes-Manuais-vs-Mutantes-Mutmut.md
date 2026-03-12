# Comparação: Mutantes Manuais vs Mutantes Mutmut

<img width="1060" height="372" alt="image" src="https://github.com/user-attachments/assets/4ed8ec24-ec4f-4e8a-869e-9a4f47540c52" />

## Explicação da Análise de Mutação

A análise de mutação consiste em introduzir pequenas modificações no código
(mutantes) com o objetivo de verificar se a suíte de testes é capaz de detectar
essas alterações. Quando um teste falha ao executar um mutante, dizemos que o
mutante foi **morto**. Caso os testes não detectem a alteração, o mutante é
considerado **sobrevivente**.

Essa técnica é utilizada para avaliar a qualidade e a eficácia dos testes
implementados.

## Comparação das Abordagens

Neste trabalho foram utilizadas duas abordagens de mutação:

- **Mutação Manual:** mutantes criados manualmente modificando operadores
  no código fonte.
- **Mutação Automática (Mutmut):** geração automática de mutantes utilizando
  a ferramenta mutmut.

A mutação manual permite analisar casos específicos, enquanto a ferramenta
mutmut gera uma quantidade maior de mutantes automaticamente, possibilitando
uma avaliação mais abrangente da suíte de testes.

## Mutation Score

O Mutation Score mede a eficácia da suíte de testes em detectar mutantes.

### Fórmula

Mutation Score = (Mutantes mortos / Mutantes totais) × 100

### Resultado da Mutação Manual

Mutantes mortos: **9**  
Mutantes totais: **10**

Mutation Score = **90%**

### Resultado da Mutação Mutmut

Mutantes mortos: **51**  
Mutantes totais: **71**

Mutation Score ≈ **71.8%**

## Conclusão

A análise de mutação foi utilizada para avaliar a eficácia da suíte de testes
implementada para as funções analisadas. Essa técnica permite verificar se os
testes são capazes de detectar pequenas alterações no código, simulando
possíveis erros de programação.

Na mutação manual foram criados 10 mutantes, dos quais 9 foram mortos pelos
testes, resultando em um **Mutation Score de 90%**. Esse resultado indica que os
testes implementados possuem boa capacidade de detectar falhas introduzidas
manualmente no código.

Já na mutação automática, utilizando a ferramenta **Mutmut**, foram gerados
71 mutantes distribuídos entre as funções analisadas. Desses, 51 foram mortos,
19 sobreviveram e 1 resultou em timeout, resultando em um **Mutation Score de
aproximadamente 71.8%**.

A diferença entre os resultados ocorre porque a ferramenta automática gera uma
quantidade maior e mais variada de mutantes, revelando cenários que podem não
ter sido considerados na mutação manual. Dessa forma, a análise automática
permite identificar pontos onde a suíte de testes pode ser aprimorada.

Portanto, a combinação de mutação manual e mutação automática fornece uma
avaliação mais completa da qualidade dos testes, evidenciando tanto a eficácia
da cobertura atual quanto oportunidades de melhoria na detecção de defeitos.