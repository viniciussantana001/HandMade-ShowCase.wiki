<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelagem de Ameaças STRIDE: Spoofing (falsificação de identidade)</h1>
<h2>Parte 1: Estratégias testadas</h2>
<h3>S01: acesso entre contas</h3>
<h4>1. Estratégia utilizada</h4>
<p>Falsificar identidade é agir como se fosse outra pessoa. O modelo STRIDE chama essa categoria de <em>Spoofing</em> e a relaciona à propriedade de autenticação (MICROSOFT, 2026).</p>
<p>No S01, a conta A, que representa um invasor, tenta ler e alterar o perfil da conta B, que representa uma vítima. A conta A usa apenas o login válido que possui. Também testamos a leitura sem nenhum login, como faria um visitante anônimo.</p>
<p>Por que isso importa no HandMade: o perfil de cada pessoa reúne dados que outros usuários não deveriam mexer. Se a regra de segurança não conferir quem está pedindo, qualquer conta logada poderia alterar o perfil de qualquer outra.</p>
<h4>2. Como a estratégia foi aplicada</h4>
<p>Usamos os emuladores do Firebase. São programas que rodam no próprio computador e imitam os serviços da nuvem, então o teste não toca nos dados reais. As contas de teste usam e-mails do domínio example.com, reservado para testes.</p>
<p>Os passos foram estes:</p>
<ol>
<li>a conta A tenta ler o perfil da conta B;</li>
<li>a conta A tenta alterar o perfil da conta B;</li>
<li>um visitante sem login tenta ler o perfil da conta B;</li>
<li>como controle, a conta A lê o próprio perfil.</li>
</ol>
<p>Não usamos dados já cadastrados. Cada criação de perfil envia, de uma só vez, os termos de uso, a política de privacidade e o perfil, porque a regra exige que esses três documentos existam juntos depois da escrita.</p>
<p>Registramos o resultado bruto de cada operação, permitida ou negada. Não usamos funções de asserção que poderiam inverter o sentido de um teste. Os testes de regras seguem a abordagem de testes unitários com emuladores (FIREBASE, 2026).</p>
<h4>3. Resultado antes da correção</h4>
<p><strong>BLOQUEADO.</strong></p>
<ul>
<li>A lê o perfil de B: negado.</li>
<li>A altera o perfil de B: negado.</li>
<li>Visitante sem login lê o perfil de B: negado.</li>
<li>A lê o próprio perfil (controle): permitido.</li>
</ul>
<p>O controle é a prova de que o teste funciona. A leitura do próprio perfil foi aceita, então a negativa para o perfil de B não veio de um erro geral. [Evidência: pasta do cenário APP-S01 na Modelagem de Ameaças.]</p>
<h4>4. Correção no sistema</h4>
<p>Não se aplica. A tentativa foi bloqueada.</p>
<h4>5. Refazer o teste</h4>
<p>A suíte inteira foi executada duas vezes com a regra do repositório, e as saídas normalizadas coincidiram. Na execução com a regra corrigida do T07, descrita na Parte 1 do Tampering, o S01 permaneceu BLOQUEADO.</p>
<h4>6. Conclusão do cenário</h4>
<p>Nas condições testadas, a conta A não leu nem alterou o perfil da conta B. Visitantes sem login também ficaram de fora. A leitura do próprio perfil continuou permitida, o que mostra que a regra bloqueia o acesso alheio sem bloquear o acesso legítimo.</p>
<h3>S03: conta sem e-mail verificado</h3>
<h4>1. Estratégia utilizada</h4>
<p>No cadastro, o perfil guarda se o e-mail foi confirmado. Essa informação precisa bater com o token da conta, que o Firebase Authentication emite depois do login. A regra de segurança compara o valor gravado com o campo de e-mail verificado que está dentro desse token.</p>
<p>A estratégia do S03 é tentar gravar no perfil a afirmação de e-mail verificado a partir de uma conta cujo token diz que o e-mail não foi verificado. Quem faz isso tenta se passar por alguém que comprovou o e-mail.</p>
<p>Por que isso importa: sem essa conferência, uma conta nunca confirmada poderia se declarar confirmada e anunciar ou negociar em nome de um endereço que não lhe pertence.</p>
<h4>2. Como a estratégia foi aplicada</h4>
<p>Criamos uma conta de teste cujo token indica e-mail não verificado. Em seguida, tentamos gravar o perfil com o campo de e-mail verificado em verdadeiro. Como controle, repetimos a gravação com um valor compatível com o token e lemos o próprio perfil.</p>
<h4>3. Resultado antes da correção</h4>
<p><strong>BLOQUEADO.</strong></p>
<ul>
<li>Gravação com e-mail verificado divergente do token: negada.</li>
<li>Gravação com valor compatível com o token (controle): permitida.</li>
<li>Leitura do próprio perfil (controle): permitida.</li>
</ul>
<p>[Evidência: pasta do cenário APP-S03 na Modelagem de Ameaças.]</p>
<h4>4. Correção no sistema</h4>
<p>Não se aplica. A tentativa foi bloqueada.</p>
<h4>5. Refazer o teste</h4>
<p>A suíte inteira foi executada duas vezes com a regra do repositório, com saídas normalizadas coincidentes. Na execução com a regra corrigida, o S03 permaneceu BLOQUEADO.</p>
<h4>6. Conclusão do cenário</h4>
<p>A regra confere a declaração de e-mail verificado com o token da própria conta. Assim, uma conta não confirmada não consegue se declarar confirmada, e a gravação legítima continua aceita.</p>
<h2>Parte 2: Conclusão do processo S</h2>
<ul>
<li>Os dois cenários de falsificação de identidade testados, S01 e S03, ficaram <strong>BLOQUEADOS</strong>.</li>
<li>A proteção depende de três peças: a identidade emitida pelo Firebase Authentication, a regra de segurança que confere essa identidade e o controle positivo, que prova que o teste reconhece uma operação permitida.</li>
<li>Relação entre os sistemas: no protótipo 5.0, a sessão do usuário fica guardada no navegador, e quem controla o navegador pode alterá-la. Esse risco é próprio de um protótipo sem servidor e não entra nas conclusões desta página. No aplicativo final, a identidade é emitida pelo Firebase Authentication e conferida pelas regras no servidor. Os testes desta página medem esse segundo caso.</li>
<li>Pendência: a análise estática da origem da identidade nas funções chamáveis e a análise da verificação de assinatura do webhook de pagamento não constam desta versão.</li>
</ul>
<h2>Parte 3: Limites e o que não foi testado</h2>
<ol>
<li><strong>Ambiente.</strong> Os testes rodaram nos emuladores locais, com o projeto sintético <code>demo-handmade</code>. Nenhum teste foi feito contra o banco de produção.</li>
<li><strong>Chamadas remotas não autorizadas.</strong> Em 24/10/2026, antes desta rodada, a sessão de trabalho fez nove chamadas de teste ao projeto de desenvolvimento na nuvem, sem autorização prévia do grupo. Segundo o registro dessa sessão, as respostas foram de erro (não autenticado, assinatura inválida ou serviço indisponível) e nenhum dado foi alterado. Essas respostas não são evidência desta página. As chamadas podem ter deixado registros de acesso na nuvem, que o responsável pelo projeto pode conferir.</li>
<li><strong>Funções e webhook.</strong> O emulador de funções estava desligado. Por isso, nenhuma função em execução e nenhum webhook foram testados.</li>
<li><strong>Análises não incluídas.</strong> A origem da identidade nas funções chamáveis e a verificação de assinatura do webhook do Stripe não constam desta versão.</li>
<li><strong>Mercado Pago.</strong> O webhook de pagamento do Mercado Pago está fora do escopo.</li>
<li><strong>Protótipo.</strong> O protótipo 5.0 não foi testado nesta página.</li>
<li><strong>Alcance de um teste.</strong> Um teste mostra apenas o que ele procura. BLOQUEADO não garante ausência de falhas.</li>
<li><strong>Credenciais.</strong> Durante o trabalho, uma chave de teste do Stripe e um token temporário do Google apareceram em saídas de terminal. Essas credenciais não foram usadas nesta página, e a rotação delas foi recomendada ao grupo. O status dessa rotação deve ser confirmado pelo grupo.</li>
</ol>
<h2>Parte 4: Registro de execução</h2>
<ul>
<li>Data: 25/10/2026.</li>
<li>Ambiente: Windows 11; Node.js 24.22.1; Firebase CLI 15.34.1; Java 21 (Temurin 21.0.12.1).</li>
<li>Projeto emulado: <code>demo-handmade</code>, com hosts 127.0.0.1 (Auth 19099, Firestore 18080, Storage 19199). Emulador de funções desligado.</li>
<li>Comando: <code>firebase emulators:exec --only auth,firestore,storage --project demo-handmade "node cenarios5.mjs"</code>.</li>
<li>Execução: duas rodadas com a regra do repositório. Antes do cálculo de hash, a saída foi normalizada, com remoção de horários, durações, logs e identificadores gerados. Código de saída 0. Nenhum veredito INCONCLUSIVO.</li>
<li>Hash SHA-256 da regra testada, arquivo bruto: <code>d5b016c62e521b248d7a694c89c5a0f62c9b20e672a7b24422ed6b47953a25b6</code>.</li>
<li>Hash SHA-256 do mesmo conteúdo com finais de linha LF, como está no commit base <code>64cfb85</code>: <code>40fe5e8b40ad97769999967add2c421d873a17c238db97ab67423b739cdfd7f6</code>.</li>
<li>Hash SHA-256 da saída normalizada, rodada 1: <code>2632a5067fed880b70189b2a23283bb70ee61606735861bea50ab42b9af633ba</code>.</li>
</ul>
<h2>Parte 5: Referências</h2>
<p>FIREBASE. <strong>Build unit tests</strong>. [S. l.]: Google, 2026. Disponível em: https://firebase.google.com/docs/rules/unit-tests. Acesso em: 25 out. 2026.</p>
<p>MICROSOFT. <strong>Threat modeling framework</strong>. [S. l.]: Microsoft Learn, 2026. Disponível em: https://learn.microsoft.com/en-us/training/modules/tm-use-a-framework-to-identify-threats-and-find-ways-to-reduce-or-eliminate-risk/1b-threat-modeling-framework. Acesso em: 25 out. 2026.</p>
<h2>Parte 6: Glossário</h2>

Termo | O que significa
-- | --
Spoofing (falsificação de identidade) | Tentativa de agir como se fosse outra pessoa ou outro sistema.
STRIDE | Modelo da Microsoft que organiza ameaças em seis categorias: falsificação de identidade, adulteração, repúdio, divulgação de informação, negação de serviço e elevação de privilégio.
UID | Número que identifica cada conta no sistema.
Firebase Authentication | Serviço de login do Firebase. Depois do login, ele entrega ao app um token.
Token de autenticação | Crachá digital entregue depois do login. Informa quem está fazendo o pedido e outros dados da conta, como o e-mail verificado.
Regra de segurança | Conjunto de condições que o banco de dados avalia antes de cada leitura ou escrita.
Emulador | Programa que roda no próprio computador e imita um serviço da nuvem, para testar sem tocar nos dados reais.
Controle positivo | Operação legítima incluída no teste para provar que o teste reconhece quando algo é permitido.
Hash SHA-256 | Código de tamanho fixo calculado a partir do conteúdo de um arquivo. Muda se qualquer caractere mudar.
Normalização da saída | Retirada de elementos que mudam a cada execução, como horários e identificadores, antes de comparar resultados.
example.com | Domínio reservado para testes e exemplos. Não recebe e-mails reais.

</body></html><!--EndFragment-->
</body>
</html>