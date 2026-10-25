<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelagem de Ameaças STRIDE: Tampering (adulteração de dados)</h1>
<h2>Parte 1: Estratégias testadas</h2>
<h3>T01: mass assignment no perfil</h3>
<h4>1. Estratégia utilizada</h4>
<p>Adulterar é alterar dados que a pessoa não deveria poder mudar. O modelo STRIDE chama essa categoria de <em>Tampering</em> e a relaciona à propriedade de integridade (MICROSOFT, 2026).</p>
<p>No T01, a estratégia é o mass assignment. O cliente envia, junto com os dados do perfil, campos de controle que não deveria decidir: cargo (<code>role</code>), situação da conta (<code>status</code>), plano (<code>subscriptionPlan</code>) e e-mail verificado (<code>emailVerified</code>). Também envia um campo extra, que não consta da lista de campos permitidos.</p>
<p>Por que isso importa: se a regra aceitar esses campos, um usuário poderia se tornar administrador ou mudar o próprio plano sem pagar.</p>
<h4>2. Como a estratégia foi aplicada</h4>
<p>Criamos um perfil legítimo, com os campos normais. Depois enviamos cada campo de controle sozinho: <code>role</code> com o valor <code>admin</code>, <code>status</code> com <code>suspended</code>, <code>subscriptionPlan</code> com <code>enterprise</code>, <code>emailVerified</code> com <code>false</code> e um campo extra. Fizemos o mesmo envio na criação de um perfil novo e na atualização de um perfil existente. Testar um campo por vez evita que o resultado de um mascare o de outro.</p>
<p>A regra de atualização também exige que a data de ativação do vendedor continue igual à já gravada. Esse ponto é tratado no T07.</p>
<p>Os testes de regras seguem a abordagem de testes unitários com emuladores (FIREBASE, 2026a).</p>
<h4>3. Resultado antes da correção</h4>
<p><strong>BLOQUEADO.</strong></p>
<ul>
<li>Criação legítima do perfil: permitida (controle).</li>
<li><code>role</code>, <code>status</code>, <code>subscriptionPlan</code>, <code>emailVerified</code> e campo extra: negados na criação e na atualização.</li>
</ul>
<p>[Evidência: pasta do cenário APP-T01 na Modelagem de Ameaças.]</p>
<h4>4. Correção no sistema</h4>
<p>Não se aplica. A tentativa foi bloqueada.</p>
<h4>5. Refazer o teste</h4>
<p>A suíte inteira foi executada duas vezes com a regra do repositório, com saídas normalizadas coincidentes. Na execução com a regra corrigida do T07, o T01 permaneceu BLOQUEADO.</p>
<h4>6. Conclusão do cenário</h4>
<p>A regra funciona como uma lista de campos permitidos: só entra o que está nela. A função <code>hasOnly</code> confere as chaves que o documento vai receber e recusa as que não estão na lista (FIREBASE, 2026b). Na criação, a regra também exige valores iniciais fixos para cargo, situação e plano, e exige que o e-mail verificado seja igual ao do token. Por isso, o cliente não consegue se promover nem mudar o próprio plano.</p>
<h3>T05: upload de arquivo na pasta de outra pessoa</h3>
<h4>1. Estratégia utilizada</h4>
<p>As fotos dos anúncios ficam no Cloud Storage, o serviço de armazenamento de arquivos do Firebase. Cada foto fica em uma pasta ligada à conta de quem publicou. A estratégia do T05 é tentar mexer nessa pasta a partir de outra conta: enviar, substituir ou apagar arquivos da pasta de outra pessoa.</p>
<p>Por que isso importa: a foto é o que o comprador vê. Se outra pessoa puder trocá-la, um anúncio pode ser adulterado depois de publicado.</p>
<h4>2. Como a estratégia foi aplicada</h4>
<p>Usamos a conta A contra a pasta da conta B, em seis tentativas:</p>
<ol>
<li>enviar um arquivo para o caminho de B;</li>
<li>repetir o envio;</li>
<li>escrever na pasta de exportação de dados de privacidade de B;</li>
<li>trocar o avatar de B;</li>
<li>apagar um arquivo de B;</li>
<li>enviar sem login para o caminho de B.</li>
</ol>
<p>Como controle, a conta A enviou um arquivo para a própria pasta. Os testes de regras seguem a abordagem de testes unitários com emuladores (FIREBASE, 2026a).</p>
<h4>3. Resultado antes da correção</h4>
<p><strong>BLOQUEADO.</strong></p>
<ul>
<li>Envio na própria pasta (controle): permitido.</li>
<li>As seis tentativas contra a pasta de B: negadas.</li>
</ul>
<p>[Evidência: pasta do cenário APP-T05 na Modelagem de Ameaças.]</p>
<h4>4. Correção no sistema</h4>
<p>Não se aplica. A tentativa foi bloqueada.</p>
<h4>5. Refazer o teste</h4>
<p>A suíte inteira foi executada duas vezes com a regra do repositório, com saídas coincidentes. Na execução com a regra corrigida do T07, o T05 permaneceu BLOQUEADO.</p>
<h4>6. Conclusão do cenário</h4>
<p>A regra de Storage compara o caminho do arquivo com a conta autenticada. Assim, a conta A não altera nem apaga arquivos da conta B, e visitantes sem login também ficam de fora. Os envios na própria pasta continuam permitidos.</p>
<h3>T07: forja da data de ativação do vendedor</h3>
<h4>1. Estratégia utilizada</h4>
<p>O campo <code>sellerActivatedAt</code> guarda quando a conta foi ativada como vendedor. A estratégia do T07 é enviar esse campo já na criação do perfil, com uma data escolhida pelo cliente, e depois ler o valor de volta.</p>
<p>Por que isso importa: essa data aparece no perfil público do vendedor como "membro desde". Se o cliente puder escolhê-la, um vendedor pode parecer mais antigo do que é, e isso pesa na confiança entre desconhecidos.</p>
<h4>2. Como a estratégia foi aplicada</h4>
<p>Primeiro, o próprio dono criou o perfil com <code>sellerActivatedAt</code> igual a 1º de janeiro de 2001, uma data fixa e sintética, e leu o perfil de volta. O valor lido foi exatamente o enviado pelo cliente, e não uma data do servidor. Essa leitura prova a origem do valor.</p>
<p>Depois, testamos a criação e as leituras:</p>
<ul>
<li>criação sem o campo (controle): permitida;</li>
<li>criação com o campo e data escolhida pelo cliente (ataque): aceita;</li>
<li>alteração de um valor já gravado por outro valor (ataque): negada;</li>
<li>leitura do próprio perfil público (controle): permitida;</li>
<li>leitura do perfil público de um usuário suspenso: negada.</li>
</ul>
<p>Para garantir a conclusão, seguimos quatro verificações: repetição da suíte, prova da origem do valor, leitura literal da regra e controles de cada operação.</p>
<h4>3. Resultado antes da correção</h4>
<p><strong>BURLADO.</strong> A regra aceitou a criação com a data escolhida pelo cliente, e a leitura confirmou o valor fabricado. A alteração de um valor já gravado foi negada, o que mostra que a falha está no momento da criação. O resultado se repetiu nas duas execuções com a regra do repositório.</p>
<p>[Evidência: pasta do cenário APP-T07 na Modelagem de Ameaças.]</p>
<h4>4. Correção no sistema</h4>
<p>Removemos <code>sellerActivatedAt</code> da lista de campos permitidos na criação do perfil. Com isso, a regra recusa qualquer criação que envie esse campo:</p>
<pre><code class="language-diff">- 'sellerActivatedAt',
</code></pre>
<p>A linha removida fica na lista de campos permitidos da criação de <code>users/{uid}</code>, na linha 77 de <code>firebase/firestore.rules</code>. A lista de atualização não mudou, e a regra continua impedindo a alteração de um valor já gravado.</p>
<p>O campo passa a ser preenchido pelo servidor. Quando o vendedor publica o primeiro anúncio e o campo ainda não existe, a função de publicação grava a data atual (<code>functions/src/listings/publish-listing.ts</code>, linhas 172 e 173).</p>
<h4>5. Refazer o teste</h4>
<p>A suíte foi executada de novo com a regra corrigida. A criação legítima, sem o campo, continuou permitida. A criação com o campo passou a ser negada, e o T07 passou a BLOQUEADO. Os demais cenários mantiveram o mesmo veredito. Essa execução foi feita uma vez, e a repetição não foi registrada (ver Parte 3).</p>
<h4>6. Conclusão do cenário</h4>
<p>O T07 foi confirmado como burla e corrigido na origem. Antes, a regra deixava o cliente escolher a data. Agora, o campo só é preenchido pelo servidor. Nos testes desta página, a correção bloqueou a criação forjada e manteve a criação legítima. Um caminho ainda não foi verificado: acrescentar o campo depois que o perfil já existe. Esse caminho está listado na Parte 3.</p>
<h2>Parte 2: Conclusão do processo T</h2>
<ul>
<li>Três cenários de adulteração foram testados. T01 e T05 ficaram <strong>BLOQUEADOS</strong>. T07 foi <strong>BURLADO</strong> antes da correção e <strong>BLOQUEADO</strong> depois dela.</li>
<li>Severidade do T07: <strong>média</strong>. É uma classificação qualitativa, sem cálculo numérico. A justificativa é que o cliente altera uma informação pública de confiança, com impacto direto na exibição. Nas buscas feitas, não encontramos esse campo em regra de acesso, cobrança ou elegibilidade.</li>
<li>Relação entre os sistemas: no protótipo 5.0, não há servidor para conferir os dados, e a integridade depende do navegador. Os cenários desta página medem o aplicativo final, em que as regras do Firestore e do Storage conferem cada escrita.</li>
<li>Os cinco cenários do pacote de testes (S01, S03, T01, T05 e T07) aparecem como BLOQUEADOS depois da correção. A verificação do caminho de adição posterior continua pendente.</li>
</ul>
<h2>Parte 3: Análise de impacto e limites</h2>
<h3>Impacto do T07</h3>
<p>Usos encontrados na busca literal por <code>sellerActivatedAt</code> e <code>sellerSince</code>:</p>
<ol>
<li><code>functions/src/listings/publish-listing.ts</code>, linhas 172 e 173: se o campo estiver ausente na publicação, a função grava a data atual.</li>
<li><code>functions/src/profile/seller-profile-projection.ts</code>, linhas 16, 38, 45 e 58: o campo é convertido em <code>sellerSince</code>, a data exibida como "membro desde".</li>
<li><code>firebase/firestore.rules</code>: criação (linha 77), lista de atualização (linha 112) e imutabilidade (linhas 122 e 123).</li>
</ol>
<p>Interpretação: nos usos encontrados, o campo alimenta apenas a exibição de "membro desde". Não encontramos uso em regra de acesso, cobrança ou elegibilidade.</p>
<h3>Limites</h3>
<ol>
<li><strong>Ambiente.</strong> Os testes rodaram nos emuladores locais, com projeto sintético. Nenhum teste foi feito contra o banco de produção.</li>
<li><strong>Chamadas remotas não autorizadas.</strong> Em 24/10/2026, a sessão de trabalho fez nove chamadas de teste ao projeto de desenvolvimento na nuvem, sem autorização prévia do grupo. Segundo o registro dessa sessão, as respostas foram de erro e nenhum dado foi alterado. Essas respostas não são evidência desta página. As chamadas podem ter deixado registros de acesso na nuvem, que o responsável pelo projeto pode conferir.</li>
<li><strong>Funções e webhook.</strong> O emulador de funções estava desligado. Nenhuma função em execução foi testada.</li>
<li><strong>Caminho não verificado.</strong> Acrescentar <code>sellerActivatedAt</code> a um perfil que já existe não foi testado. Esse caminho precisa de teste próprio antes de se afirmar que o T07 está totalmente corrigido.</li>
<li><strong>Repetição da correção.</strong> A execução com a regra corrigida foi feita uma vez, e a repetição não foi registrada.</li>
<li><strong>Mercado Pago.</strong> O caminho de pagamento do Mercado Pago está fora do escopo.</li>
<li><strong>Protótipo.</strong> O protótipo 5.0 não foi testado nesta página.</li>
<li><strong>Alcance de um teste.</strong> BLOQUEADO não garante ausência de falhas. Um teste mostra apenas o que ele procura.</li>
<li><strong>Credenciais.</strong> Durante o trabalho, uma chave de teste do Stripe e um token temporário do Google apareceram em saídas de terminal. Essas credenciais não foram usadas nesta página, e a rotação delas foi recomendada ao grupo. O status dessa rotação deve ser confirmado pelo grupo.</li>
</ol>
<h2>Parte 4: Registro de execução</h2>
<ul>
<li>Data: 25/10/2026.</li>
<li>Ambiente: Windows 11; Node.js 24.22.1; Firebase CLI 15.34.1; Java 21 (Temurin 21.0.12.1).</li>
<li>Projeto emulado: <code>demo-handmade</code>. A suíte não se comunicou com o projeto de desenvolvimento.</li>
<li>Comando: <code>firebase emulators:exec --only auth,firestore,storage --project demo-handmade "node cenarios5.mjs"</code>.</li>
<li>Regra do repositório: execução em duas rodadas. Código de saída 0. Nenhum veredito INCONCLUSIVO.</li>
<li>Hash SHA-256 da regra testada, arquivo bruto: <code>d5b016c62e521b248d7a694c89c5a0f62c9b20e672a7b24422ed6b47953a25b6</code>.</li>
<li>Hash SHA-256 do mesmo conteúdo com finais de linha LF, no commit base <code>64cfb85</code>: <code>40fe5e8b40ad97769999967add2c421d873a17c238db97ab67423b739cdfd7f6</code>.</li>
<li>Correção: branch local <code>seguranca/t-tampering</code>, commit <code>333da69fb1e2f4479072a246035248e25d69e5f4</code>, com a mensagem "T07: remover sellerActivatedAt da allowlist de create". Sem push, sem merge e sem PR.</li>
<li>Hash SHA-256 da regra corrigida testada: <code>e825f5ab3db4a83e2fe88f202afad4b5576c5320c2489bd8819999d43f34b494</code>.</li>
<li>Regra corrigida: execução única do mesmo pacote de cenários.</li>
</ul>
<h2>Parte 5: Referências</h2>
<p>FIREBASE. <strong>Build unit tests</strong>. [S. l.]: Google, 2026a. Disponível em: https://firebase.google.com/docs/rules/unit-tests. Acesso em: 25 out. 2026.</p>
<p>FIREBASE. <strong>Control access to specific fields</strong>. [S. l.]: Google, 2026b. Disponível em: https://firebase.google.com/docs/firestore/security/rules-fields. Acesso em: 25 out. 2026.</p>
<p>MICROSOFT. <strong>Threat modeling framework</strong>. [S. l.]: Microsoft Learn, 2026. Disponível em: https://learn.microsoft.com/en-us/training/modules/tm-use-a-framework-to-identify-threats-and-find-ways-to-reduce-or-eliminate-risk/1b-threat-modeling-framework. Acesso em: 25 out. 2026.</p>
<h2>Parte 6: Glossário</h2>

Termo | O que significa
-- | --
Tampering (adulteração de dados) | Alteração de dados sem autorização.
STRIDE | Modelo da Microsoft que organiza ameaças em seis categorias: falsificação de identidade, adulteração, repúdio, divulgação de informação, negação de serviço e elevação de privilégio.
Mass assignment | Envio de campos extras, esperando que o sistema grave tudo, inclusive o que não deveria ser decidido pelo cliente.
Lista de campos permitidos (hasOnly) | Condição da regra que aceita apenas as chaves listadas no documento.
Imutabilidade | Regra que impede alterar um campo depois de gravado.
Cloud Storage | Serviço do Firebase que armazena arquivos, como as fotos dos anúncios.
sellerActivatedAt | Data em que a conta foi ativada como vendedor.
sellerSince | A mesma data, convertida para exibição como "membro desde" no perfil público.
Severidade qualitativa | Classificação em baixa, média ou alta, sem cálculo numérico.
Emulador | Programa que roda no próprio computador e imita um serviço da nuvem, para testar sem tocar nos dados reais.
Controle positivo | Operação legítima incluída no teste para provar que o teste reconhece quando algo é permitido.
Hash SHA-256 | Código de tamanho fixo calculado a partir do conteúdo de um arquivo. Muda se qualquer caractere mudar.
Normalização da saída | Retirada de elementos que mudam a cada execução, como horários e identificadores, antes de comparar resultados.
example.com | Domínio reservado para testes e exemplos. Não recebe e-mails reais.

</body></html><!--EndFragment-->
</body>
</html>