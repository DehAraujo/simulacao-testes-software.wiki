<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🧪 Teste de Software com Mutation Testing</h1><p>📚 <strong>Disciplina:</strong> Simulação e Teste de Software (CC8550)<br>👨‍🏫 <strong>Professor:</strong> Prof. Luciano Rossi<br>🎓 <strong>Curso:</strong> Ciência da Computação – Centro Universitário FEI<br>📅 <strong>Semestre:</strong> 1º Semestre de 2026</p><hr><h1>🎯 Objetivo</h1><p>O objetivo deste trabalho é avaliar a eficácia de uma suíte de testes utilizando <strong>Mutation Testing</strong>.</p><p>Foram utilizadas duas abordagens:</p><ul><li><p><strong>Mutação Manual</strong> – mutantes criados manualmente para cada funcionalidade.</p></li><li><p><strong>Mutação Automática</strong> – mutantes gerados automaticamente utilizando o framework <strong>Mutmut</strong>.</p></li></ul><p>O propósito é verificar se os testes conseguem detectar alterações na lógica do programa.</p><hr><h1>🧩 Funcionalidades Implementadas</h1><p>O programa possui <strong>5 funcionalidades principais</strong>:</p><p>1️⃣ <strong>Classificar número</strong></p><ul><li><p>Classifica um número como <strong>negativo</strong>, <strong>zero</strong> ou <strong>positivo</strong>.</p></li></ul><p>2️⃣ <strong>Fatorial</strong></p><ul><li><p>Calcula o fatorial de um número inteiro.</p></li></ul><p>3️⃣ <strong>Maior número</strong></p><ul><li><p>Retorna o maior entre dois números.</p></li></ul><p>4️⃣ <strong>Média</strong></p><ul><li><p>Calcula a média de dois números.</p></li></ul><p>5️⃣ <strong>Número primo</strong></p><ul><li><p>Verifica se um número é primo.</p></li></ul><hr><h1>📁 Estrutura do Projeto</h1><pre><code>Exercicio05_corrigido
│
├── operacoes.py            # Implementação das funcionalidades
├── operacoes_mutante.py    # Versão com mutações manuais
├── test_operacoes.py       # Suíte de testes (pytest)
│
├── pyproject.toml          # Configuração do mutmut
├── pytest.ini              # Configuração do pytest
├── README.md               # Documentação do projeto
└── .gitignore
</code></pre><p>Pastas geradas automaticamente durante a execução:</p><pre><code>__pycache__        → cache do Python
.pytest_cache      → cache do pytest
mutants            → mutantes gerados pelo mutmut
</code></pre><p>Essas pastas não fazem parte da estrutura lógica do projeto.</p><hr><h1>🧪 Suíte de Testes</h1><p>A suíte de testes foi implementada utilizando <strong>Pytest</strong>.</p><p>Total de testes criados:</p><pre><code>19 testes
</code></pre><p>Os testes verificam:</p><ul><li><p>valores válidos</p></li><li><p>valores inválidos</p></li><li><p>exceções</p></li><li><p>diferentes combinações de entrada</p></li></ul><hr><h1>🧬 Mutação Manual</h1><p>Foram criados <strong>2 mutantes para cada funcionalidade</strong>.</p><p>Total:</p><pre><code>5 funcionalidades × 2 mutantes = 10 mutantes
</code></pre><p>Exemplos de mutações aplicadas:</p>
Tipo de Mutação | Exemplo
-- | --
Troca de operador relacional | < → >
Troca de operador relacional | > → >=
Troca de operador aritmético | + → -
Alteração de condição | <= → >=
Alteração de incremento | += → *=

<hr><h1>📊 Cálculo do Mutation Score</h1><p>O <strong>Mutation Score</strong> mede a eficácia da suíte de testes.</p><p>Fórmula:</p><pre><code>Mutation Score = (Mutantes Mortos / (Mutantes Gerados − Mutantes Equivalentes)) × 100
</code></pre><hr><h1>📈 Resultados</h1><h2>Mutação Manual</h2><pre><code>Mutantes Gerados: 10
Mutantes Mortos: 9
Mutantes Sobreviventes: 1
</code></pre><pre><code>Mutation Score = 90%
</code></pre><hr><h2>Mutação Automática (Mutmut)</h2><p>Resultados obtidos com o Mutmut:</p><pre><code>Mutantes Gerados: 71
Mutantes Mortos: 44
Mutantes Sobreviventes: 26
Mutantes Equivalentes: 1
</code></pre><pre><code>Mutation Score ≈ 62.8%
</code></pre><hr><h1>⚙️ Como Executar o Projeto</h1><p>Instalar dependências:</p><pre><code>pip install pytest mutmut
</code></pre><p>Executar os testes:</p><pre><code>pytest
</code></pre><p>Executar mutation testing:</p><pre><code>mutmut run
</code></pre><p>Ver resultados:</p><pre><code>mutmut results
</code></pre><hr><h1>🛠 Tecnologias Utilizadas</h1><ul><li><p>Python</p></li><li><p>Pytest</p></li><li><p>Mutmut</p></li><li><p>GitHub</p></li><li><p>GitHub Codespaces</p></li></ul><hr><h1>🧠 Conclusão</h1><p>A suíte de testes apresentou boa capacidade de detectar falhas na lógica do programa.</p><p>Os testes foram capazes de identificar a maioria dos <strong>mutantes manuais</strong>, atingindo um <strong>Mutation Score de 90%</strong>.</p><p>Entretanto, ao utilizar <strong>Mutation Testing automático com Mutmut</strong>, alguns mutantes sobreviveram, indicando que a suíte de testes ainda pode ser aprimorada para aumentar sua cobertura e eficácia.</p><p>O uso de Mutation Testing demonstrou ser uma técnica eficiente para avaliar a qualidade de testes automatizados.</p></body></html><!--EndFragment-->
</body>
</html>