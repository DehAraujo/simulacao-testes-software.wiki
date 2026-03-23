

<h1>🧩 Parte 3 — Test Doubles: Stub e Mock</h1>

<h2>🎯 Objetivo</h2>
<p>Testar a classe Calculadora em isolamento total do repositório utilizando stub e mock.</p>

<h2>🔹 Stub</h2>
<p>Simula o repositório sem executar lógica real.</p>

<pre><code>self.stub_repo = MagicMock()
self.calc = Calculadora(self.stub_repo)</code></pre>

<h2>🔹 Mock</h2>
<p>Verifica a interação com o repositório.</p>

<pre><code>self.mock_repo.salvar.assert_called_once()</code></pre>

<h2>🐞 Bug Detectado</h2>

<p>Erro na função potência:</p>

<pre><code>self.repositorio.salvar(f"{base} * {expoente} = {resultado}")</code></pre>

<p>Correção:</p>

<pre><code>self.repositorio.salvar(f"{base} ** {expoente} = {resultado}")</code></pre>

<h2>📊 Resultado</h2>
<ul>
<li>Testes executados com sucesso</li>
<li>Bug identificado e corrigido</li>
<li>Interações verificadas corretamente</li>
</ul>

<h2>🎯 Conclusão</h2>
<p>O uso de stub e mock permitiu isolar o sistema e identificar falhas com precisão.</p>

</div>

</body>
</html>

<img width="1003" height="325" alt="image" src="https://github.com/user-attachments/assets/c52264d2-3deb-44ce-9079-ec18d0064006" />
