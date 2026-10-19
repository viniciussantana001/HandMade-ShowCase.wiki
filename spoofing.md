# STRIDE S --- Spoofing

## Escopo e conclusão

Esta análise considera exclusivamente a aplicação móvel final HandMade,
implementada em Flutter, e as fronteiras de identidade que ela utiliza
no Firebase e nas Cloud Functions. O foco é a tentativa de se apresentar
como outra pessoa usuária, assumir privilégios que não pertencem à conta
ou forjar a origem de uma confirmação de pagamento.

A revisão do código e dos registros de testes disponíveis identificou
controles que vinculam as operações ao usuário autenticado e à
titularidade definida no servidor. Nos cenários cobertos pelos testes
registrados, não foi demonstrada falsificação de identidade
bem-sucedida. Não é possível afirmar certeza de 100% a partir de
inspeção estática, testes em emuladores e capturas de interface: isso
não comprova a configuração do Firebase implantado, a proteção de todas
as rotas em execução ou a ausência de vulnerabilidades em cenários não
testados.

## Identidades, ativos e fronteiras de confiança

Os principais ativos relacionados a Spoofing são a identidade da conta
Firebase, os perfis de compradores e vendedores, anúncios e mídias,
conversas, pedidos, dados de pagamento e ações administrativas.
Visitantes, compradores e vendedores interagem pelo dispositivo móvel,
que deve ser tratado como ambiente não confiável: campos, IDs de
documentos e estado visual enviados pelo cliente não são, por si só,
prova de identidade ou titularidade.

No fluxo de autenticação, o aplicativo usa Firebase Authentication. Após
a autenticação, o Firebase fornece o UID e os atributos do token de ID;
as regras e funções de backend usam esse contexto para decidir quem pode
acessar ou executar cada operação. Firestore, Storage e Cloud Functions
constituem fronteiras distintas de autorização. A tela de retorno do
checkout tampouco é fonte confiável de confirmação: o processamento de
pagamento depende da validação do evento recebido do provedor.

### Diagrama de fluxo de dados (DFD) do aplicativo

O diagrama abaixo representa os atores, componentes e fluxos de
confiança considerados nesta análise de Spoofing.

![Diagrama de fluxo de dados do aplicativo
HandMade](https://raw.githubusercontent.com/viniciussantana001/HandMade-ShowCase/main/docs/Modelagens%20de%20Amea%C3%A7as/DFD-app.png)

[Ver o arquivo original do diagrama no
GitHub](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/DFD-app.png)

## Controles de identidade observados

### Autenticação e sessão

`apps/mobile/lib/features/auth/data/firebase_auth_repository.dart`
implementa autenticação por e-mail e senha e por Google, associação
controlada de provedor, observação de alterações de token, atualização
do usuário e encerramento da sessão Firebase. A identidade usada pelo
aplicativo deriva do objeto de usuário do Firebase Authentication; dados
de perfil apresentados na interface não substituem essa identidade. Nas
callable functions, o Firebase documenta que o SDK pode anexar tokens de
Authentication e App Check quando disponíveis; o protocolo callable
valida automaticamente os tokens de Authentication e fornece os dados
autenticados em `request.auth`. App Check é uma verificação separada,
sujeita à configuração/enforcement do serviço. Os campos enviados pelo
cliente em `request.data` são entrada da solicitação, não identidade.
Isso é distinto de endpoints HTTP comuns, que não recebem
automaticamente o mesmo tratamento de callable. Fonte: [Firebase ---
Callable
functions](https://firebase.google.com/docs/functions/callable).

O código de inicialização em
`apps/mobile/lib/core/config/firebase_bootstrap.dart` valida a
correspondência entre o ambiente selecionado e as opções do Firebase e
ativa Firebase App Check, com provedores de integridade apropriados à
configuração debug ou release. Essa configuração no cliente não
demonstra, isoladamente, que App Check esteja exigido nos serviços
implantados. A documentação do Firebase trata Authentication e App Check
como controles complementares: Authentication identifica a pessoa
usuária; App Check atesta o app/dispositivo, e a rejeição das
solicitações sem atestado válido depende de enforcement habilitado no
produto. App Check reduz alguns vetores de abuso, mas não todos. Fonte:
[Firebase --- App Check](https://firebase.google.com/docs/app-check).

### Verificação de e-mail e operações sensíveis

O cadastro envia uma solicitação de verificação de e-mail. O aplicativo
atualiza o usuário e o token ao retornar da verificação. Guardas de
navegação limitam algumas operações sensíveis a contas verificadas; as
figuras 32--34 e 49 da monografia final documentam as telas de
autenticação/verificação e a intenção desse fluxo.

A guarda de interface melhora o fluxo, mas não deve ser considerada uma
barreira de autorização independente. As regras de backend e os handlers
que exigem e-mail verificado precisam aplicar a mesma condição no
contexto autenticado. Capturas de tela de login, cadastro ou verificação
demonstram somente o estado visual apresentado, não a autenticidade da
sessão nem o enforcement no servidor.

### Titularidade e privilégios em Firestore e Storage

Em `firebase/firestore.rules`, a função `isOwner(uid)` compara o UID
solicitado com `request.auth.uid`. As regras de criação de perfil
vinculam UID, e-mail e indicador de verificação aos dados do token
autenticado e limitam valores iniciais de papel, estado da conta e
plano. Esse uso está alinhado ao modelo documentado do Firebase Security
Rules: `request.auth.uid` identifica a conta autenticada,
`request.auth.token` contém atributos/claims e as condições de Rules são
aplicadas pelo serviço que protege os dados. Fonte: [Firebase --- Rules
and
Authentication](https://firebase.google.com/docs/rules/rules-and-auth).
Atualizações de perfil preservam campos privilegiados e limitam quais
atributos podem mudar. Registros de consentimento são vinculados ao
mesmo UID e à operação de conclusão do perfil.

As regras também condicionam leituras de dados privados à titularidade,
à participação em uma negociação ou a privilégios presentes em claims do
token Firebase, conforme o recurso. Várias coleções gerenciadas pelo
servidor não aceitam escrita direta do cliente. Portanto, alterar
localmente um UID, um campo `role` ou um estado exibido não concede, por
si só, a identidade ou autorização correspondente.

Há uma fronteira importante: a documentação do Firestore esclarece que
bibliotecas server-side (incluindo o uso de Admin SDK) ignoram as
Firestore Security Rules e se autenticam por credenciais de
servidor/IAM. Assim, regras negando escritas do cliente não substituem a
validação de negócio dentro das Cloud Functions que usam Admin SDK, nem
a revisão das permissões IAM. Os handlers inspecionados fazem
verificações próprias de contexto e propriedade em fluxos relevantes;
IAM do projeto implantado não foi verificado. Fonte: [Firebase ---
Security Rules
conditions](https://firebase.google.com/docs/firestore/security/rules-conditions).

Em `firebase/storage.rules`, o UID é vinculado ao caminho do avatar e à
propriedade do anúncio. Uploads originais de mídia requerem registro de
mídia correspondente, estado permitido, caminho esperado, prazo válido e
atributos de arquivo compatíveis. Leituras de mídia dependem do estado
do anúncio e da relação de propriedade ou participação. Caminhos não
cobertos são negados por padrão. O uso de `request.auth.uid` e de
`request.resource` para condicionar operações está de acordo com o
modelo documentado pelo Firebase Storage Rules. Fonte: [Firebase ---
Storage Security Rules
conditions](https://firebase.google.com/docs/storage/security/rules-conditions).

### Cloud Functions e operações de negócio

Os handlers callable relevantes verificam `request.auth` por meio dos
helpers de autenticação e derivam o ator do UID autenticado. Ações de
publicação de anúncio, chat, propostas, pedidos, painel de vendedor,
moderação e pagamentos também validam a relação entre a conta
autenticada e o recurso de negócio. A identidade não deve ser aceita a
partir de um UID fornecido livremente no payload.

A interface pode ler claims do token para apresentar recursos
administrativos, mas a autorização efetiva precisa ocorrer no backend.
As regras Firestore e handlers de moderação consultados usam claims do
token autenticado, além de verificações de estado da conta onde
aplicável. A revisão do código não verificou como as claims são
provisionadas no ambiente implantado nem a configuração IAM do projeto.

### Autenticidade do webhook de pagamento

O endpoint Stripe em `functions/src/payments/payment-webhook.ts` é
público por desenho e não usa sessão Firebase nem App Check como prova
de origem; o próprio código o declara como endpoint HTTP sem Auth/App
Check. Antes de processar eventos, exige configuração de teste,
cabeçalho `stripe-signature` e valida a assinatura por
`constructEvent(request.rawBody, signature, webhookSecret)`. Em seguida
limita os tipos de evento aceitos e rejeita eventos em modo live. A
confirmação apresentada no retorno do checkout não substitui essa
validação do servidor. A Stripe recomenda verificar `Stripe-Signature`
usando o corpo bruto inalterado, a assinatura e o segredo específico do
endpoint; a implementação observada passa `request.rawBody` e a
assinatura ao SDK. Fontes: [Stripe --- Resolve signature verification
errors](https://docs.stripe.com/webhooks/signature) e [Stripe --- Verify
events are sent from
Stripe](https://docs.stripe.com/webhooks#verify-events-are-sent-from-stripe).
A Stripe também recomenda restringir a origem por IP além da verificação
criptográfica. Não foi verificada uma política de allowlist no código ou
na infraestrutura implantada; portanto, isso permanece um item de
validação/configuração, não uma propriedade comprovada do endpoint.

Os registros de teste disponíveis mostram recusa de uma requisição sem
assinatura (HTTP 503, com configuração inerte) e de uma assinatura
inválida (HTTP 401, após alcançar a verificação criptográfica com
valores de teste fabricados). Não foi enviado evento assinado, e esse
ensaio não inspecionou estado persistente no Firestore. Não foi
identificado teste automatizado que invoque diretamente o handler HTTP
`stripeWebhook`.

## Cenários de Spoofing considerados

  ---------------------------------------------------------------------------
  Cenário                 Controle observado          Limite da evidência
  ----------------------- --------------------------- -----------------------
  Pessoa não autenticada  Regras e handlers exigem    Os resultados de testes
  tenta acessar uma       contexto autenticado;       abrangem casos
  operação privada ou     alguns fluxos também exigem específicos, não todas
  invocar uma ação        conta ativa e e-mail        as combinações de
  protegida.              verificado.                 operação e estado.

  Conta autenticada tenta Regras comparam             A revisão estática e os
  se passar por outra por titularidade a              testes cobertos não
  meio de UID, caminho ou `request.auth.uid`;         comprovam todas as
  identificador de        handlers derivam o ator do  combinações de payload
  recurso alterado.       contexto autenticado e      e handlers.
                          validam                     
                          participação/propriedade.   

  Pessoa usuária tenta    Regras limitam campos de    Não foi verificado o
  atribuir a si mesma     perfil e comparam valores   provisionamento de
  papel administrativo,   relevantes com o token;     claims ou a
  estado privilegiado ou  operações administrativas   configuração do
  verificação de e-mail.  consultam claims            Firebase implantado.
                          autenticadas.               

  Cliente tenta enviar ou Regras de Storage vinculam  O teste de Rules cobre
  ler mídia de anúncio    UID, anúncio, registro da   cenários específicos de
  como se fosse outro     mídia, estado e             propriedade, acesso e
  vendedor ou             participantes.              atributos de upload.
  participante do pedido.                             

  Requisição externa      O handler verifica          Evidência histórica
  tenta forjar uma        assinatura no corpo bruto   cobre
  confirmação Stripe.     antes de processar,         ausência/invalidade de
                          restringe eventos e rejeita assinatura, mas não
                          modo live.                  evento assinado,
                                                      persistência ou
                                                      endpoint implantado.
  ---------------------------------------------------------------------------

## Evidências automatizadas e limites

Os artefatos JSON que acompanham o diagrama registram resultados de
testes executados com o Firebase Emulator Suite no projeto de
demonstração: **53 testes de regras em 11 arquivos** e **43 testes de
integração em 18 suítes**, após a compilação das Cloud Functions. A
suíte de integração é ampla e não exclusivamente dedicada a Spoofing;
seus totais não devem ser interpretados como cobertura completa de
identidade. Os testes simulam identidades e claims no emulador e não
validam o Firebase de produção.

Os testes de regras incluem cenários de titularidade, acesso entre
contas, claims de moderação, tentativas de alterar campos privilegiados
e negação de escritas de cliente para recursos gerenciados pelo
servidor. Os testes de integração existentes cobrem algumas chamadas não
autenticadas, operações por terceiros e estados inválidos. Esses
resultados sustentam somente as verificações específicas registradas nos
respectivos outputs; não equivalem a teste manual do aplicativo final.

A monografia final fornece contexto documental sobre a arquitetura
Flutter/Firebase, telas de autenticação e verificação, regras de
Firestore e controles de moderação. As imagens finais podem corroborar
as telas de login, cadastro, verificação e pagamento, mas não provam
identidade autenticada, integridade da captura ou autorização
efetivamente aplicada.

## Avaliação

A revisão estática não confirmou um caminho de personificação de
comprador, vendedor ou moderador que contorne os controles observados no
código. Também não confirmou um bypass da validação de assinatura do
webhook nos casos de teste registrados. A conclusão é limitada ao código
inspecionado e aos cenários documentados.

Permanecem fora do alcance desta evidência a configuração e o estado
atuais do Firebase implantado, o provisionamento e a revogação de
claims, a exigência efetiva de App Check, as permissões
administrativas/IAM e o comportamento em dispositivos ou sessões reais.
Comprometimento de credenciais, dispositivo ou conta de provedor também
está fora do que os testes de Rules e de integração demonstram. Para
sustentar conclusões sobre esses pontos, seriam necessárias evidências
específicas do ambiente implantado e/ou validação autorizada nele.
