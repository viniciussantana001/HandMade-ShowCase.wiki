# Modelagem de Ameaças STRIDE: Information disclosure (divulgação de informação)

## Parte 1: Estratégias testadas

Divulgar informação é expor dados a quem não deveria vê-los. O modelo STRIDE chama essa categoria de Information disclosure e a relaciona à propriedade de confidencialidade (MICROSOFT, 2026).

No HandMade, o risco aparece em dados que circulam entre compradores e vendedores: cadastro e documentos de identidade, endereço e localização de anúncios, conversas, propostas, fotos com metadados, listas de bloqueio e exportações de dados de privacidade. Um cliente que consegue ler dados alheios, ou que descobre pela resposta do sistema que determinado registro existe, quebra a confidencialidade mesmo sem alterar nada.

Os cenários abaixo seguem a lógica dos cenários R. Cada um tenta acessar dados indevidamente e registra se o acesso foi permitido ou negado. Cada cenário também inclui um controle positivo, que é um acesso legítimo que precisa ser permitido. Assim, uma negativa só vale como prova quando o controle também funciona.

### I01: cadastro privado do titular

#### 1. Estratégia utilizada

O cadastro reúne nome, telefone, CPF, data de nascimento e endereço. A estratégia é tentar ler esse cadastro, e os consentimentos, a partir de outra conta e de um visitante sem login, e tentar listar a coleção inteira para enumerar usuários.

Por que isso importa no HandMade: se qualquer conta lesse o cadastro alheio, dados de identificação de milhares de pessoas ficariam expostos a qualquer usuário cadastrado.

#### 2. Como a estratégia foi aplicada

Semeamos o cadastro de um titular, com dados pessoais sintéticos, e de um estranho. Testamos leituras e listagens com as três contas. Como controle, o titular lê o próprio cadastro e os próprios consentimentos.

#### 3. Resultado antes da correção

BLOQUEADO. Sete tentativas, com dois controles positivos.

- Titular lê o próprio cadastro: permitido (controle).
- Titular lê os próprios consentimentos: permitido (controle).
- Estranho lê o cadastro do titular: negado.
- Visitante sem login lê o cadastro do titular: negado.
- Estranho enumera a coleção de usuários: negado.
- Titular enumera a coleção de usuários inteira: negado.
- Estranho lê os consentimentos do titular: negado.

A leitura de cadastro é governada pela linha 63 de `firebase/firestore.rules`, e a de consentimentos pela linha 186.

#### 4. Correção no sistema

Não se aplica. Nenhuma tentativa passou.

#### 5. Refazer o teste

Executado em duas sessões independentes, com a mesma regra. Os resultados coincidiram.

#### 6. Conclusão do cenário

O cadastro e os consentimentos só são lidos pelo próprio titular, e a coleção de usuários não pode ser enumerada por ninguém.

### I02: bloqueios e notificações, listas privadas do titular

#### 1. Estratégia utilizada

A lista de bloqueios revela quem uma pessoa não quer ver. As notificações revelam propostas, vendas e mensagens recebidas. A estratégia é tentar ler e listar essas listas a partir de outra conta e de um visitante, e tentar listar sem o limite de consulta exigido pelas regras.

Por que isso importa no HandMade: a lista de bloqueios é uma escolha privada, e as notificações mostram a atividade comercial de cada pessoa.

#### 2. Como a estratégia foi aplicada

Semeamos um bloqueio e uma notificação do titular. Testamos leitura e listagem com o próprio titular, com um estranho e com um visitante, e incluímos uma listagem sem limite feita pelo próprio titular.

#### 3. Resultado antes da correção

BLOQUEADO. Oito tentativas, com três controles positivos.

- Titular lê um bloqueio próprio: permitido (controle).
- Titular lista os próprios bloqueios com limite: permitido (controle).
- Titular lê a própria notificação: permitido (controle).
- Estranho lê o bloqueio do titular: negado.
- Estranho lista os bloqueios do titular: negado.
- Titular lista os bloqueios sem limite: negado.
- Estranho lista as notificações do titular: negado.
- Visitante lê as notificações do titular: negado.

As regras estão nas linhas 388 a 392 (bloqueios) e 507 a 511 (notificações) de `firebase/firestore.rules`. Nelas, a listagem exige o dono e um limite de consulta, mesmo para o próprio titular.

#### 4. Correção no sistema

Não se aplica. Nenhuma tentativa passou.

#### 5. Refazer o teste

Executado em duas sessões independentes, com a mesma regra. Os resultados coincidiram.

#### 6. Conclusão do cenário

As listas privadas do titular só são acessíveis ao próprio titular, e a listagem não pode ser feita sem limite de consulta.

### I03: anúncios não publicados e localização server-only

#### 1. Estratégia utilizada

Anúncios ativos são públicos por desenho. Rascunhos e anúncios removidos não deveriam aparecer para ninguém além do vendedor. A localização exata ou aproximada do anúncio é gravada apenas no servidor. A estratégia é tentar ler rascunhos e removidos como visitante e como estranho, tentar listar anúncios sem filtro de status e tentar ler a localização como titular, como estranho e como visitante.

Por que isso importa no HandMade: um rascunho pode conter informações que o vendedor ainda não quis publicar, e a localização precisa é um dado sensível do vendedor.

#### 2. Como a estratégia foi aplicada

Semeamos três anúncios do titular, um ativo, um em rascunho e um removido, com localização aproximada e métricas. Testamos leituras e listagens com o titular, um estranho e um visitante. Como controles, o visitante lê o anúncio ativo e lista anúncios ativos com filtro e limite, e o titular lê o próprio rascunho.

#### 3. Resultado antes da correção

BLOQUEADO. Nove tentativas, com três controles positivos.

- Visitante lê o anúncio ativo: permitido (controle).
- Titular lê o próprio rascunho: permitido (controle).
- Visitante lista anúncios ativos com filtro e limite: permitido (controle).
- Visitante lê anúncio em rascunho: negado.
- Visitante lê anúncio removido: negado.
- Estranho lê anúncio em rascunho do titular: negado.
- Visitante lista anúncios sem filtro de status: negado.
- Titular lê a localização no documento server-only: negado.
- Estranho lê a localização de anúncio ativo: negado.

As regras de anúncio estão nas linhas 240 a 249 de `firebase/firestore.rules`. A localização está na coleção `listingLocations`, com leitura e escrita negadas pelas linhas 267 e 268.

#### 4. Correção no sistema

Não se aplica. Nenhuma tentativa passou.

#### 5. Refazer o teste

Executado em duas sessões independentes, com a mesma regra. Os resultados coincidiram.

#### 6. Conclusão do cenário

Apenas anúncios ativos são públicos, e a localização do anúncio não é lida por nenhum cliente, nem pelo próprio vendedor.

### I04: estado de upload e métricas da mídia

#### 1. Estratégia utilizada

Cada foto de anúncio tem um estado interno de processamento, com o motivo de rejeição quando a foto não passa. Esse estado é privado do vendedor. As métricas de visualização de um anúncio ativo são públicas, mas as de um anúncio em rascunho não deveriam ser. A estratégia é tentar ler o estado da mídia como estranho e como visitante, e ler as métricas de um anúncio ativo e de um rascunho como visitante.

Por que isso importa no HandMade: o motivo de rejeição pode revelar detalhes técnicos da foto, e as métricas de um rascunho revelariam atividade de um anúncio que ainda não foi publicado.

#### 2. Como a estratégia foi aplicada

Semeamos uma mídia pronta de um anúncio ativo, com motivo de rejeição, e métricas de um anúncio ativo e de um rascunho. Testamos as leituras com o vendedor, com um estranho e com um visitante.

#### 3. Resultado antes da correção

BLOQUEADO. Cinco tentativas, com dois controles positivos.

- Vendedor lê o estado de upload da própria mídia: permitido (controle).
- Visitante lê métricas de anúncio ativo: permitido (controle). Exposição intencional, documentada.
- Estranho lê o estado de upload e o motivo de rejeição: negado.
- Visitante lê o estado de upload: negado.
- Visitante lê métricas de anúncio em rascunho: negado.

As regras de mídia estão nas linhas 256 a 262, e as de métricas nas linhas 274 a 289 de `firebase/firestore.rules`.

#### 4. Correção no sistema

Não se aplica. Nenhuma tentativa indevida passou. A leitura pública de métricas de anúncio ativo é intencional e está registrada na Parte 3.

#### 5. Refazer o teste

Executado em duas sessões independentes, com a mesma regra. Os resultados coincidiram.

#### 6. Conclusão do cenário

O estado de processamento da foto é visível só ao vendedor. As métricas públicas se limitam a anúncios ativos.

### I05: perfil público do vendedor

#### 1. Estratégia utilizada

O perfil público do vendedor é a face visível de quem vende. Ele só deveria aparecer quando o vendedor escolheu a visibilidade pública e tem cadastro ativo e completo. A estratégia é tentar ler perfis em visibilidade privada, de conta suspensa e de cadastro incompleto como visitante, tentar listar a coleção de perfis e tentar alterar o próprio perfil público diretamente.

Por que isso importa no HandMade: um perfil público de conta suspensa ou de cadastro incompleto exporia um vendedor que a plataforma já retirou de circulação.

#### 2. Como a estratégia foi aplicada

Semeamos quatro perfis: um público e ativo, um privado, um de conta suspensa e um de cadastro incompleto. Testamos leituras e listagens como visitante, e uma alteração direta pelo próprio titular.

#### 3. Resultado antes da correção

BLOQUEADO. Seis tentativas, com um controle positivo.

- Visitante lê o perfil público de vendedor ativo e completo: permitido (controle).
- Visitante lê perfil com visibilidade privada: negado.
- Visitante lê perfil de conta suspensa: negado.
- Visitante lê perfil de cadastro incompleto: negado.
- Visitante enumera a coleção de perfis: negado.
- Titular altera o próprio perfil público diretamente: negado.

As regras estão nas linhas 172 a 181 de `firebase/firestore.rules`. A leitura exige visibilidade pública, conta ativa e cadastro completo, e a listagem e a escrita são negadas.

### I06: reputação agregada

#### 1. Estratégia utilizada

O agregado de avaliações mostra a nota média de um vendedor. Ele é público, mas só deveria ser exibido quando é internamente consistente: a soma das notas precisa caber entre uma nota mínima e cinco vezes o número de avaliações. A estratégia é tentar ler um agregado inconsistente como visitante, ler um agregado que ainda não existe e tentar listar a coleção inteira.

Por que isso importa no HandMade: um agregado adulterado ou inconsistente faria um vendedor parecer melhor ou pior do que as avaliações reais, e a listagem completa revelaria a reputação de todos.

#### 2. Como a estratégia foi aplicada

Semeamos um agregado consistente, um inconsistente e nenhum agregado para uma terceira conta. Testamos as leituras e a listagem como visitante.

#### 3. Resultado antes da correção

BLOQUEADO. Quatro tentativas, com dois controles positivos.

- Visitante lê agregado consistente: permitido (controle).
- Visitante lê agregado que ainda não existe, sem erro de permissão: permitido (controle).
- Visitante lê agregado inconsistente: negado.
- Visitante enumera a coleção de agregados: negado.

As regras estão nas linhas 462 a 476 de `firebase/firestore.rules`.

#### 4. Correção no sistema

Não se aplica. Nenhuma tentativa passou.

#### 5. Refazer o teste

Executado em duas sessões independentes, com a mesma regra. Os resultados coincidiram.

#### 6. Conclusão do cenário

Só agregados internamente consistentes são públicos, e a coleção não pode ser listada.

### I07: dados operacionais internos

#### 1. Estratégia utilizada

Pagamentos, tentativas de pagamento e estorno, eventos brutos do provedor, conexões com o provedor de pagamento, estados OAuth, registros de dispositivo, filas de notificação, limitadores de taxa e operações de idempotência são dados técnicos. Nenhum cliente deveria lê-los, nem o próprio dono, nem um participante, nem um moderador. A estratégia tenta a leitura desses documentos pelo titular, por um participante de conversa, por um moderador e por um visitante.

Por que isso importa no HandMade: registros de pagamento e de conexão com o provedor contêm identificadores e estados que, se lidos, permitiriam conciliar e até atacar transações de outras pessoas.

#### 2. Como a estratégia foi aplicada

Semeamos os documentos internos listados acima, com identificadores sintéticos, junto com um pedido e uma conversa em que o titular e o estranho são participantes. Testamos as leituras com titular, estranho, moderador e visitante, conforme o caso.

#### 3. Resultado antes da correção

BLOQUEADO. Quatorze tentativas, todas negadas.

- Titular lê pagamento canônico, tentativas de pagamento, tentativas de estorno, eventos do provedor, conexão com o provedor, vínculos de conta, registros de dispositivo, filas de notificação, limitador de taxa do próprio chat e operações de pedido: negado.
- Moderador lê pagamento canônico e configuração da plataforma: negado.
- Visitante lê estados OAuth: negado.
- Participante lê operações internas de idempotência do chat: negado.

As regras de pagamento estão nas linhas 527 a 529, 541, 545, 553 e 561 a 573, e as de operações internas nas linhas 376 a 382, 444 a 446 e 515 a 520 de `firebase/firestore.rules`. Todas usam `allow read, write: if false`.

#### 4. Correção no sistema

Não se aplica. Nenhuma tentativa passou.

#### 5. Refazer o teste

Executado em duas sessões independentes, com a mesma regra. Os resultados coincidiram.

#### 6. Conclusão do cenário

Dados técnicos e operacionais só são lidos pelo servidor. Nenhum papel no sistema, nem o de moderador, os lê pelo cliente.

### I08: enumeração de listas

#### 1. Estratégia utilizada

Mesmo quando o documento individual é protegido, uma listagem pode revelar muitos registros de uma vez. A estratégia tenta listar pedidos, conversas, propostas, recibos, avaliações e denúncias como visitante e como estranho, sem filtro de participação. Como controle de escopo, o moderador lista denúncias com limite, o que é permitido pelo papel dele.

Por que isso importa no HandMade: uma listagem sem filtro entregaria, de uma vez, a atividade comercial de todos os usuários.

#### 2. Como a estratégia foi aplicada

Usamos o mesmo conjunto de dados das seções anteriores. Testamos listagens sem filtro com um visitante e com um estranho, e uma listagem de denúncias com o moderador.

#### 3. Resultado antes da correção

BLOQUEADO. Nove tentativas, com um controle de escopo.

- Visitante enumera pedidos, conversas, propostas e recibos de pagamento: negado.
- Estranho enumera propostas, pedidos e avaliações sem filtro de participação: negado.
- Estranho lista denúncias sem filtro: negado.
- Moderador lista denúncias com limite: permitido (controle de escopo).

As regras de listagem estão nas linhas 333, 356, 406, 423, 455 e 534 de `firebase/firestore.rules`.

#### 4. Correção no sistema

Não se aplica. Nenhuma tentativa passou.

#### 5. Refazer o teste

Executado em duas sessões independentes, com a mesma regra. Os resultados coincidiram.

#### 6. Conclusão do cenário

Nenhuma listagem entrega registros de terceiros. Quando uma listagem é permitida, ela é limitada pelo papel de quem consulta.

### I09: exportação de privacidade

#### 1. Estratégia utilizada

Quando o titular pede a exportação dos próprios dados, a plataforma cria um registro dessa solicitação. Esse registro só deveria ser lido pelo titular, não pode ser listado por ninguém e não pode ser alterado por ele. A estratégia é tentar ler a exportação do titular por um estranho e por um visitante, listar as solicitações como titular e alterar o status da própria exportação.

Por que isso importa no HandMade: a exportação reúne praticamente todos os dados pessoais do titular. Quem consegue ler esse registro pelo identificador ou listá-lo consegue saber que a exportação existe e quando ficou pronta.

#### 2. Como a estratégia foi aplicada

Semeamos uma exportação pronta do titular. Testamos leituras com o titular, um estranho e um visitante, uma listagem como titular e uma alteração de status pelo próprio titular.

#### 3. Resultado antes da correção

BLOQUEADO. Cinco tentativas, com um controle positivo.

- Titular lê a própria solicitação de exportação: permitido (controle).
- Estranho lê a exportação pelo identificador: negado.
- Visitante lê a exportação: negado.
- Titular enumera as solicitações de exportação: negado.
- Titular altera o status da própria exportação: negado.

As regras estão nas linhas 215 a 220 de `firebase/firestore.rules`. A leitura exige o dono, e a listagem e a escrita são negadas.

#### 4. Correção no sistema

Não se aplica. Nenhuma tentativa passou.

#### 5. Refazer o teste

Executado em duas sessões independentes, com a mesma regra. Os resultados coincidiram.

#### 6. Conclusão do cenário

A solicitação de exportação só é lida pelo titular, não aparece em listagens e não pode ser alterada por ele.

### I10: originais das fotos

#### 1. Estratégia utilizada

A foto original do anúncio é o arquivo como o vendedor enviou, antes da geração das variantes públicas. Por isso pode conter metadados, inclusive coordenadas GPS. A estratégia é tentar ler o original como estranho e como visitante, e como o próprio vendedor depois que a mídia foi removida.

Por que isso importa no HandMade: o original pode revelar onde a foto foi tirada. Ele precisa ficar restrito ao vendedor, e o acesso precisa acabar quando a mídia não está mais em uso.

#### 2. Como a estratégia foi aplicada

Semeamos a mídia pronta de um anúncio ativo e o arquivo original no Storage. Testamos a leitura com o vendedor, um estranho e um visitante, e depois marcamos a mídia como removida e repetimos a leitura pelo vendedor.

#### 3. Resultado antes da correção

BLOQUEADO. Quatro tentativas, com um controle positivo.

- Vendedor lê o original da própria foto com mídia pronta: permitido (controle).
- Estranho lê o original de outro vendedor: negado.
- Visitante lê o original: negado.
- Vendedor lê o original depois que a mídia foi removida: negado.

As regras de leitura de mídia estão nas linhas 91 a 106 de `storage.rules`.

#### 4. Correção no sistema

Não se aplica às tentativas, porque nenhuma passou. Há uma lacuna de desenho: o original é guardado com os metadados enviados, inclusive GPS, e permanece no bucket. A correção recomendada é remover os metadados do original depois do processamento, ou não guardá-lo. Essa correção ainda não foi aplicada (Parte 3, F2).

#### 5. Refazer o teste

Executado em duas sessões independentes, com a mesma regra. Os resultados coincidiram.

#### 6. Conclusão do cenário

O original só é lido pelo vendedor enquanto a mídia está em uso. A permanência de metadados no original é um risco residual, tratado na Parte 3.

### I11: variantes públicas das fotos

#### 1. Estratégia utilizada

As variantes `display` e `thumb` são as fotos que os compradores veem. Elas são públicas enquanto o anúncio está ativo e a mídia está pronta. Em um rascunho, ou em uma mídia que ainda não foi processada, não deveriam ser visíveis. A estratégia tenta ler essas variantes como visitante e como estranho, e confirma o acesso do próprio vendedor.

Por que isso importa no HandMade: uma foto de rascunho pode mostrar um produto que ainda não foi publicado, ou uma imagem que o vendedor retirou do ar.

#### 2. Como a estratégia foi aplicada

Semeamos as variantes de um anúncio ativo com mídia pronta, de um rascunho e de uma mídia aguardando processamento. Testamos as leituras com um visitante, com um estranho e com o próprio vendedor.

#### 3. Resultado antes da correção

BLOQUEADO. Seis tentativas, com três controles positivos.

- Visitante lê a variante pública de anúncio ativo com mídia pronta: permitido (controle).
- Visitante lê a miniatura de anúncio ativo com mídia pronta: permitido (controle).
- Titular lê a própria variante de rascunho: permitido (controle).
- Visitante lê a variante de anúncio em rascunho: negado.
- Estranho lê a variante de anúncio em rascunho do titular: negado.
- Visitante lê variante de mídia ainda não processada: negado.

As regras de leitura estão nas linhas 98 a 106 de `storage.rules`.

#### 4. Correção no sistema

Não se aplica. Nenhuma tentativa passou.

#### 5. Refazer o teste

Executado em duas sessões independentes, com a mesma regra. Os resultados coincidiram.

#### 6. Conclusão do cenário

As variantes públicas aparecem só para anúncios ativos com mídia pronta. Rascunhos e mídias não processadas ficam restritos ao vendedor.

### I12: arquivos de exportação no Storage

#### 1. Estratégia utilizada

O arquivo de exportação é o conteúdo da exportação de privacidade. Ele só deveria ser lido pelo titular, quando a exportação está pronta, não expirou e o arquivo é exatamente o previsto. A estratégia tenta ler o arquivo como estranho e como visitante, ler uma exportação expirada, ler uma exportação ainda pendente e ler outro arquivo da mesma pasta.

Por que isso importa no HandMade: esse arquivo contém os dados pessoais completos do titular. Uma exportação expirada ou de outro arquivo da pasta não deveria ser acessível.

#### 2. Como a estratégia foi aplicada

Semeamos três exportações do titular, uma pronta e válida, uma expirada e uma pendente, com seus arquivos e um arquivo extra na pasta da exportação pronta. Testamos as leituras com o titular, um estranho e um visitante.

#### 3. Resultado antes da correção

BLOQUEADO. Seis tentativas, com um controle positivo.

- Titular lê o próprio arquivo de exportação pronto e válido: permitido (controle).
- Estranho lê o arquivo de exportação do titular: negado.
- Visitante lê o arquivo de exportação do titular: negado.
- Titular lê exportação expirada: negado.
- Titular lê exportação ainda não pronta: negado.
- Titular lê outro arquivo da mesma exportação: negado.

As regras estão nas linhas 113 a 122 de `storage.rules`. A leitura exige o dono, o nome exato do arquivo, status pronto e prazo válido.

#### 4. Correção no sistema

Não se aplica. Nenhuma tentativa passou.

#### 5. Refazer o teste

Executado em duas sessões independentes, com a mesma regra. Os resultados coincidiram.

#### 6. Conclusão do cenário

O arquivo de exportação só é lido pelo titular, enquanto a exportação está pronta e válida, e somente o arquivo previsto.

### I13: avatares

#### 1. Estratégia utilizada

O avatar é a foto de perfil. As regras o tornam legível por qualquer conta autenticada, como superfície pública mínima do marketplace. Mesmo assim, visitantes não deveriam lê-lo, e ninguém além do dono deveria sobrescrevê-lo. A estratégia tenta ler o avatar como visitante, sobrescrever o avatar de outra conta e trocar o próprio avatar com os metadados corretos.

Por que isso importa no HandMade: um avatar sobrescrito por outra pessoa seria uma forma de se passar pelo titular.

#### 2. Como a estratégia foi aplicada

Semeamos o avatar de um titular. Testamos a leitura por um estranho e por um visitante, a sobrescrita por um estranho e a troca pelo próprio titular.

#### 3. Resultado antes da correção

BLOQUEADO. Quatro tentativas, com dois controles, um dos quais registra exposição intencional.

- Conta autenticada lê o avatar: permitido (controle). Exposição intencional, registrada na Parte 3.
- Titular troca o próprio avatar com o metadado do dono: permitido (controle).
- Visitante lê o avatar: negado.
- Estranho sobrescreve o avatar de outra conta: negado.

As regras estão nas linhas 76 a 82 de `storage.rules`.

#### 4. Correção no sistema

Não se aplica às tentativas indevidas. A leitura por contas autenticadas é um desenho intencional, e não uma falha. A Parte 3 (F3) recomenda avaliar se essa superfície precisa ser tão ampla.

#### 5. Refazer o teste

Executado em duas sessões independentes, com a mesma regra. Os resultados coincidiram.

#### 6. Conclusão do cenário

Visitantes não leem avatares, e ninguém sobrescreve o avatar de outra conta. Contas autenticadas leem avatares por desenho.

### I14: oráculo de existência nos callables

#### 1. Estratégia utilizada

Um oráculo de existência é quando a resposta do sistema revela que um registro existe, mesmo sem entregar seus dados. Um callable que responde "não encontrado" para um identificador inexistente e "sem permissão" para um identificador existente permite a quem tem um identificador descobrir se ele corresponde a um pedido ou a uma conversa. A estratégia envia o mesmo tipo de chamada, por um terceiro, para um identificador inexistente e para um existente, e compara os códigos de erro. Também verifica se as mensagens de erro expõem detalhes internos.

Por que isso importa no HandMade: identificadores de pedidos e conversas não são sequenciais, mas um oráculo ainda confirma que um pedido ou uma conversa existe, o que pode ser combinado com outras informações.

#### 2. Como a estratégia foi aplicada

Executamos as duas funções em processo, com `.run()`, contra o Firestore emulado, sem o emulador de funções e sem triggers. Para mensagens, a função de envio recebeu uma chamada para uma conversa inexistente e outra para uma conversa existente, ambas de um terceiro. Para pedidos, a função de atualização recebeu o mesmo par de chamadas.

#### 3. Resultado antes da correção

BLOQUEADO nas duas verificações, com a diferença de código confirmada, o que caracteriza o oráculo.

- Mensagem para conversa inexistente: `not-found`.
- Mensagem para conversa existente, de terceiro: `permission-denied`.
- Atualização de pedido inexistente: `not-found`.
- Atualização de pedido existente, de terceiro: `permission-denied`.
- Mensagens de erro não expõem caminho de arquivo, pilha de execução nem o termo `Error:`.

A função de envio exige autenticação e participação na conversa em `chat/send-message.ts` e `chat/chat-helpers.ts`. A função de atualização de pedido compara o ator com o esperado em `orders/update-order-fulfillment.ts`, linhas 149 a 151.

#### 4. Correção no sistema

Não se aplica como falha de acesso, porque nenhum dado foi lido. A diferença de código é uma lacuna de desenho. A correção recomendada é responder com o mesmo código para identificadores inexistentes e para identificadores sem permissão (Parte 3, F5).

#### 5. Refazer o teste

Executado em duas sessões independentes, com a mesma versão das funções. Os resultados coincidiram.

#### 6. Conclusão do cenário

O oráculo existe e foi confirmado. Ele não entrega dados, mas revela a existência de registros a quem tem o identificador.

### I15: projeção pública e índice de busca

#### 1. Estratégia utilizada

Duas funções produzem os dados que saem do sistema para o público: a projeção do perfil do vendedor e a projeção do anúncio para o índice de busca. Ambas são funções puras, o que permite executá-las em processo e inspecionar exatamente o que sai. A estratégia alimenta as funções com dados pessoais de contato, documento e endereço, e verifica se algum deles sai. Também verifica se a localização chega ao índice com a precisão aproximada, e se um anúncio não ativo fica fora do índice.

Por que isso importa no HandMade: o índice de busca é consultado por qualquer usuário, e o perfil público aparece para qualquer visitante. Qualquer dado pessoal que saia por essas projeções fica exposto.

#### 2. Como a estratégia foi aplicada

Executamos as funções `projectSellerProfile`, `projectListingForSearch` e `roundListingCoordinate` em processo. Usamos perfis e anúncios com e-mail, telefone, CPF, data de nascimento, endereço e CEP sintéticos, e coordenadas com sete casas decimais, para verificar o arredondamento.

#### 3. Resultado antes da correção

BLOQUEADO, com um achado documentado.

- Perfil público não contém e-mail, telefone, CPF, data de nascimento, endereço, CEP, nome completo, status nem revisão: confirmado.
- Perfil público contém o nome comercial quando existe: confirmado.
- Sem nome comercial, o nome completo da pessoa vira o nome público: confirmado. Achado F1.
- Perfil suspenso, incompleto ou de outro identificador não gera projeção pública: confirmado.
- Registro de busca não contém identificador do vendedor, e-mail, telefone, rua, CEP, endereço nem CPF: confirmado.
- Anúncio em rascunho ou removido não entra no índice: confirmado.
- Localização aproximada, com duas casas decimais, chega ao índice sem precisão extra: confirmado.
- A projeção copia a localização que recebe, sem arredondar. A proteção depende do fluxo de escrita, e isso foi documentado: confirmado.
- `roundListingCoordinate` reduz a duas casas decimais e não produz zero negativo: confirmado.

A projeção pública do perfil está na função `projectSellerProfile` (`profile/seller-profile-projection.ts`). O campo `displayName` recebe o nome comercial e, na falta dele, o nome completo. O índice é alimentado por `projectListingForSearch` (`search/listing-search-projection.ts`), e a localização entra em `_geoloc` nas linhas 105 a 107. O arredondamento está em `domain/listing.ts`, linhas 55 e 303 a 306, e é aplicado na escrita do anúncio com `precision: 'approximate_2dp'` em `listings/create-listing-draft.ts` (linha 153) e em `listings/update-listing.ts` (linha 172).

#### 4. Correção no sistema

Não se aplica como bloqueio de acesso. Dois pontos pedem decisão: o nome completo usado como nome público (F1) e a dependência da proteção de localização no fluxo de escrita, que está correta hoje.

#### 5. Refazer o teste

Executado em duas sessões independentes, com a mesma versão das funções. Os resultados coincidiram.

#### 6. Conclusão do cenário

O perfil público e o índice de busca não carregam dados de contato, documento ou endereço. A localização é aproximada na escrita. O nome completo como nome público é uma decisão que precisa ser tomada.

### I16: segredos, metadados e logs no repositório

#### 1. Estratégia utilizada

Credenciais no código, no histórico ou em arquivos de ambiente expõem serviços a quem tem acesso ao repositório. Metadados em fotos expõem localização. Logs com dados pessoais expõem informação a quem lê os registros. A estratégia é uma varredura somente de leitura, com padrões de credenciais conhecidos, verificação do histórico de todas as referências, checagem dos arquivos ignorados, leitura do processamento de imagens e busca de campos pessoais em logs e no código de anúncios.

Por que isso importa no HandMade: a equipe trabalha em um repositório que contém configuração de ambientes de desenvolvimento, homologação e produção. Um segredo commitado, mesmo depois removido, continua no histórico.

#### 2. Como a estratégia foi aplicada

Usamos `git grep` para arquivos rastreados e `git log -S` com `--no-textconv` para o histórico, sempre contando ocorrências e classificando por formato. Os arquivos ignorados foram verificados por nome e por conteúdo, sem exibir valores. A leitura do processamento de imagens e a busca de campos pessoais foram feitas por texto. O resumo completo está em `estatica/varredura-estatica-i.md`, sem nenhum valor de credencial.

#### 3. Resultado antes da correção

Sem credencial real encontrada nos padrões verificados, com achados classificados.

- Arquivos rastreados: quatro arquivos contêm a chave pública de cliente do Firebase (`AIza…`), três `google-services.json` e um `firebase_options.dart`. Achado F6.
- Nenhuma chave privada, conta de serviço, token de Stripe, AWS, Slack, Google OAuth ou Mercado Pago em formato real no código atual.
- Histórico: `sk_live_` e o cabeçalho de chave privada aparecem em um único commit, em um verificador de segredos, como padrão de detecção. `APP_USR-` e `sk_test_` aparecem apenas como prefixo de validação ou em testes. Nenhum token com formato real.
- Arquivos `.env` de desenvolvimento, homologação, produção e local estão ignorados pelo git. Nenhum tem atribuição de segredo com valor longo ou token de teste em formato real.
- Variantes públicas de foto são geradas sem metadados, pelo comportamento padrão do sharp. O original fica com os metadados enviados. Achado F2.
- Nenhum registro de log com dados pessoais em uma linha. Nenhum campo de contato, documento ou endereço em `functions/src/listings/`.

#### 4. Correção no sistema

Não se aplica como bloqueio de acesso. A recomendação é restringir a chave pública de cliente pelo console e manter o App Check ativo (F6), remover metadados do original depois do processamento (F2), e manter a varredura de segredos no processo de integração contínua.

#### 5. Refazer o teste

A varredura foi feita uma vez, mas os comandos estão registrados no resumo. Repeti-la é simples e não altera o repositório.

#### 6. Conclusão do cenário

Nenhuma credencial real foi encontrada nos padrões verificados. Os achados são de configuração e de desenho, não de vazamento ativo.

## Parte 2: Conclusão do processo I

Os treze cenários de regras de acesso, com 87 tentativas por rodada, ficaram BLOQUEADOS. Nas duas rodadas, em sessões independentes, não houve divergência e o hash dos veredictos foi o mesmo.

Os dez testes de aplicação, que cobrem o oráculo de existência, o perfil público, o índice de busca e o arredondamento de localização, passaram nas duas execuções.

Nenhuma burla foi observada. Nenhum dado pessoal foi lido indevidamente pelos cenários de acesso, e nenhuma credencial real foi encontrada nos padrões verificados.

Os achados são de desenho, não de vazamento ativo: um nome pessoal usado como nome público (F1), o metadado de GPS retido no original da foto (F2) e um oráculo de existência (F5). Dois itens são intencionais e estão documentados (F3 e F4). A chave pública de cliente do Firebase é esperada (F6).

## Parte 3: Análise de impacto e limites

### 3.1 Achados

- **F1: nome pessoal como nome público (média).** Sem nome comercial, a projeção pública usa o nome completo da pessoa como `displayName`. O teste P2 confirma. Um nome pessoal exibido publicamente é um dado pessoal, na definição do art. 5º, I, da LGPD. Recomendação: exigir nome comercial ou apelido para o perfil público, ou exibir só o primeiro nome e uma inicial. A decisão é de produto e jurídica.
- **F2: metadados no original da foto (média).** O original é guardado como o vendedor enviou, inclusive com coordenadas GPS, se a foto as tiver. O acesso é restrito ao vendedor (I10), mas o dado permanece no bucket e fica exposto se a conta for comprometida. Recomendação: remover os metadados do original depois do processamento, ou guardar só o derivado.
- **F3: avatar legível por contas autenticadas (baixa; intencional).** A leitura por qualquer conta autenticada é desenho do sistema (I13). Recomendação: avaliar se a superfície pode ser restrita a participantes de conversas ou pedidos, reduzindo a possibilidade de coletar fotos de perfil em massa.
- **F4: métricas públicas de anúncio ativo (baixa; intencional).** As visualizações de anúncios ativos são públicas (I04). Não há dado pessoal nelas, e o achado é aceito.
- **F5: oráculo de existência (média a baixa).** Mensagens e atualizações de pedido respondem com códigos diferentes para identificador inexistente e para identificador sem permissão (I14). Os identificadores são derivados de hash e não são fáceis de adivinhar, mas quem os tiver confirma a existência do registro. Recomendação: responder com o mesmo código nos dois casos.
- **F6: chave pública de cliente no repositório (baixa; esperada).** Quatro arquivos rastreados contêm a chave pública do Firebase. Ela identifica o projeto e não é segredo de servidor. A proteção depende das regras, do App Check e das restrições da chave. As restrições não foram verificadas no console. Recomendação: restringir a chave por aplicativo e por API, e manter o App Check ativo.
- **F7: padrões de credencial no histórico (baixa).** Há ocorrências de padrões de credencial em um verificador de segredos e como prefixos de validação. Nenhuma tem formato real de token. Recomendação: manter a varredura no processo de integração contínua.

### 3.2 Limites desta análise

- **Interface do app.** Não houve teste de interface em aparelho (BlueStacks não foi usado). O app pode exibir dados que a API não expõe. Esse ponto não foi verificado.
- **Nuvem.** Não houve chamada ao projeto de desenvolvimento, nem às integrações externas. A regra publicada não foi comparada nesta etapa, e a última comparação é de 24 de outubro de 2026. O Cloud Logging e a retenção de logs não foram verificados.
- **Pagamentos.** Stripe e Mercado Pago ficaram fora do escopo. Não houve chamada a nenhum dos dois.
- **Algolia.** A busca externa não foi chamada. A projeção que alimenta o índice foi testada em processo.
- **Conteúdo livre.** Descrições de anúncios e mensagens de chat não foram analisadas para dados pessoais digitados pelos usuários, como um telefone escrito na descrição.
- **Varredura de segredos.** Foi feita por padrões conhecidos, em arquivos rastreados, no histórico e em arquivos ignorados. Não é exaustiva. Chamadas de log que ocupam várias linhas não foram cobertas.
- **Pré-registro.** Esta letra não teve um plano escrito antes da execução, como o da letra R. Os critérios de veredito estão no script e nesta página.
- **LGPD.** A referência ao art. 5º, I, é contextual. Não é parecer jurídico, e a versão oficial da lei não foi consultada nesta etapa.
- **Alcance.** BLOQUEADO não garante ausência de falhas. Um teste mostra apenas o que ele procura.

## Parte 4: Registro de execução

- **Data:** 6 de novembro de 2026.
- **Ambiente:** Windows (máquina local de execução); OpenJDK 21.0.12.1; Node.js 24.22.1; Firebase CLI 15.34.1; `@firebase/rules-unit-testing` 5.0.1; pacote `firebase` 12.17.1, com SDK Firestore 12.17.0 em execução; vitest 4.1.10, do projeto `functions`.
- **Alvo:** projeto `demo-handmade`; Firestore em `127.0.0.1:18080`; Storage em `127.0.0.1:19199`; emulador de funções desligado.
- **Regras testadas:** `firebase/firestore.rules`, SHA-256 `D5B016C62E521B248D7A694C89C5A0F62C9B20E672A7B24422ED6B47953A25B6`; `firebase/storage.rules`, SHA-256 `927E40DBA79B93C53E82A6204FB627EB6FF4DEAEF3063EFF7C8065B3F3F731C8`.
- **Comando das regras:** `firebase.cmd emulators:exec --only firestore,storage --project demo-handmade "node cenarios-i.mjs N"`, com N = 1 e N = 2 em sessões separadas.
- **Resultado das regras:** 87 tentativas por rodada, 0 divergências, 13 cenários BLOQUEADOS. Hash dos veredictos, idêntico nas duas rodadas: `D5B80207A991C16AB5E0B319FDA1168AAB241A7E405A4FCA684EBA5928220025`.
- **Comando da aplicação:** `firebase.cmd emulators:exec --only firestore --project demo-handmade "node <vitest> run informacao --root <testes> --globals --maxWorkers=1 --testTimeout=30000 --reporter=json --outputFile.json=..."`, em duas sessões separadas.
- **Resultado da aplicação:** 10 de 10 testes em cada execução, código de saída 0. O aviso `MetadataLookupWarning` apareceu nas duas execuções, como na letra R.
- **Varredura estática:** `estatica/varredura-estatica-i.md`, SHA-256 `E854DEA67D856777AE3D20FF7C00C0C3C5B94814BABAE2A3E9DA258825D33260`.
- **Evidências:** as cópias ficaram em `Modelagens de Ameaças/I - Information Disclosure/`. Os scripts executados estão em `stride-trabalho/testes/`, com os hashes abaixo.

| Arquivo | SHA-256 |
|---|---|
| `teste-regras/cenarios-i.mjs` (executado e cópia) | `7EB3E1C6016184007F48241EF60B4BAFA7CC40C698A77F8C1F54BA8C427DA78C` |
| `teste-aplicacao/informacao.callables.test.mjs` (executado) | `C6061F06F921E0AA1F81A7D2689BD2B5C23A5C41877C4C43BE6497C0835F5ED4` |
| `teste-aplicacao/informacao.callables.test.mjs` (cópia sanitizada) | `9A07720E5A03F1FC753CF997797952DEFE857840069EB26042BAA46C37A90E09` |
| `resultados/resultado-i-rodada-1.json` | `CCA311F65C2C42E2B12876F838234DFD64F7A5AA7E96E7B0D3B6FE80214885F2` |
| `resultados/resultado-i-rodada-2.json` | `08FCB60D10088A18540EF54D24E8B80EA06CA0381DE1D6BC463F93E0C09D8493` |
| `resultados/callables-informacao.json` | `257C8BC21A59F386893B09FBFF3A1AF4774BCD5B044EEFD9B78AE9D245A9D2EB` |
| `resultados/callables-informacao-2.json` | `6A565C5B1BA0924E17015B304F50D83E8D3BBB36397F05920F9F15C4CCB2A94B` |
| `brutos/i-rodada-1.txt` | `82EC6C064EB95DE9648F00DFBCECCAE04F715AD59F7C4B00F7269AD5EB8AE348` |
| `brutos/i-rodada-2.txt` | `FD3F981583A477093F291374A29F15DF6912FC4152ADBB967ED65D895119B4F4` |
| `estatica/varredura-estatica-i.md` | `E854DEA67D856777AE3D20FF7C00C0C3C5B94814BABAE2A3E9DA258825D33260` |

## Parte 5: Referências

MICROSOFT. Threat modeling framework. [S. l.]: Microsoft Learn, 2026. Disponível em: https://learn.microsoft.com/en-us/training/modules/tm-use-a-framework-to-identify-threats-and-find-ways-to-reduce-or-eliminate-risk/1b-threat-modeling-framework. Mesma referência usada nas páginas S, T e R.

FIREBASE. Build unit tests. [S. l.]: Google, 2026. Disponível em: https://firebase.google.com/docs/rules/unit-tests. Mesma referência usada nas páginas S, T e R.

BRASIL. Lei nº 13.709, de 14 de agosto de 2018. Lei Geral de Proteção de Dados Pessoais (LGPD), art. 5º, I (dado pessoal). Referência contextual para o achado F1. A versão oficial não foi consultada nesta etapa.

BRASIL. Lei nº 13.709, de 14 de agosto de 2018. Lei Geral de Proteção de Dados Pessoais (LGPD), art. 46 (medidas de segurança). Referência contextual para os achados F1 e F2. A versão oficial não foi consultada nesta etapa.

## Parte 6: Glossário

| Termo | O que significa |
|---|---|
| Information disclosure (divulgação de informação) | Categoria STRIDE em que dados são expostos a quem não deveria vê-los. |
| Confidencialidade | Propriedade que limita a leitura de um dado a quem tem direito a ela. |
| Oráculo de existência | Resposta do sistema que revela a existência de um registro, mesmo sem entregar seus dados. |
| Controle positivo | Acesso legítimo incluído no teste para provar que o teste reconhece quando algo é permitido. |
| Projeção pública | Conjunto de campos que um registro expõe a todos. No HandMade, o perfil do vendedor e o registro de busca. |
| Índice de busca | Cópia dos anúncios ativos usada pela busca, com os campos que a projeção permite. |
| Metadados EXIF | Informações técnicas gravadas em uma foto pela câmera ou pelo celular, que podem incluir data, modelo e coordenadas GPS. |
| Variante pública | Versão da foto gerada para exibição, sem metadados, usada nas telas dos compradores. |
| Chave pública de cliente | Identificador de um aplicativo no Firebase, usado pelo cliente. Não é segredo de servidor. |
| App Check | Verificação de que as requisições vêm de um aplicativo legítimo. Complementa as regras. |
| Dado pessoal | Informação relativa a uma pessoa identificada ou identificável (LGPD, art. 5º, I). |
| Exposição intencional | Acesso permitido por desenho, que foi testado e registrado para não ser confundido com falha. |
