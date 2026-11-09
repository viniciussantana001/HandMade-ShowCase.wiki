# Modelagem de Ameaças STRIDE: Repudiation (repúdio)

## Parte 1: Estratégias testadas

Repudiar é negar uma ação que a própria pessoa praticou. O modelo STRIDE chama essa categoria de Repudiation e a relaciona à propriedade de não repúdio (MICROSOFT, 2026). Em outras palavras: o sistema precisa conseguir provar quem fez cada ação e quando.

No HandMade, isso aparece em situações reais. O comprador pode dizer que nunca aceitou a proposta. O vendedor pode dizer que não marcou o pedido como enviado. Um moderador pode decidir uma denúncia, e depois ninguém saber quem decidiu. Para resolver esses casos, a plataforma precisa de registros confiáveis e de regras que impeçam o próprio cliente de reescrevê-los.

Os dez cenários abaixo seguem a lógica dos cenários S e T. O teste tenta uma ação indevida e registra se ela foi permitida ou negada. Cada cenário também inclui um controle positivo, que é uma ação legítima que precisa ser permitida. Assim, uma negativa só vale como prova quando o controle também funciona.

### R01: trilha de envio e entrega do pedido

#### 1. Estratégia utilizada

Cada mudança de status do pedido, como "enviado" ou "entregue", gera um evento que registra quem fez a mudança. A estratégia é tentar falsificar essa trilha a partir do próprio cliente. O comprador tenta trocar o autor de um evento existente. O vendedor tenta apagar um evento. O comprador tenta criar um evento em nome do vendedor. O vendedor tenta mudar o status do pedido diretamente. Um terceiro tenta ler a trilha.

Por que isso importa no HandMade: se o comprador puder reescrever a trilha, ele consegue negar que recebeu o produto. Se o vendedor puder fazê-lo, consegue alegar um envio que nunca aconteceu.

#### 2. Como a estratégia foi aplicada

Criamos um pedido com dois participantes e um evento de envio registrado em nome do vendedor. Em produção, esses registros são gravados pelo servidor. No teste, eles foram gravados com as regras desligadas, para simular o servidor. Depois, cada tentativa do cliente foi executada e registrada como permitida ou negada.

Controles positivos: o comprador e o vendedor leem o evento, e a listagem com limite é permitida para o participante.

#### 3. Resultado antes da correção

BLOQUEADO.

- Participantes leem o evento: permitido (controle).
- Terceiro e visitante sem login leem o evento: negado.
- Comprador altera o autor do evento: negado.
- Vendedor apaga o evento: negado.
- Comprador cria evento em nome do vendedor: negado.
- Vendedor altera o status do pedido diretamente: negado.
- Terceiro lista a trilha: negado.

As regras que negaram as tentativas estão nas linhas 427 e 440 de `firebase/firestore.rules`.

#### 4. Correção no sistema

Não se aplica. Nenhuma tentativa passou.

#### 5. Refazer o teste

O cenário foi executado em duas sessões independentes, com a mesma regra. Os resultados coincidiram.

#### 6. Conclusão do cenário

A trilha de transições do pedido não pode ser reescrita pelo cliente, e quem não participa do pedido também não consegue lê-la. Na fase 2, a função de atualização foi executada em processo: o envio gravado pelo vendedor ficou atribuído a ele, e a tentativa do comprador de marcar envio foi recusada sem deixar rastro (Parte 4).

### R02: mensagens do chat, quem escreveu o quê

#### 1. Estratégia utilizada

A conversa é uma das provas mais próximas do que foi combinado entre comprador e vendedor. A estratégia é tentar gravar mensagem em nome da outra pessoa, gravar mensagem diretamente, alterar o texto de uma mensagem já enviada, apagar a mensagem da outra pessoa e alterar o status da conversa.

Por que isso importa no HandMade: se a mensagem puder ser editada ou forjada, uma das partes pode alegar que o valor combinado foi outro.

#### 2. Como a estratégia foi aplicada

Criamos uma conversa entre comprador e vendedor, com uma mensagem do comprador. Testamos cada escrita direta, com leituras de participantes e de um terceiro como controle.

#### 3. Resultado antes da correção

BLOQUEADO.

- Participantes leem a mensagem: permitido (controle).
- Terceiro lê a mensagem: negado.
- Vendedor grava mensagem com autoria do comprador: negado.
- Comprador grava mensagem direta: negado.
- Comprador altera o texto da própria mensagem: negado.
- Vendedor apaga a mensagem do comprador: negado.
- Comprador altera o status da conversa: negado.
- Participante lista mensagens com limite: permitido (controle). Terceiro: negado.

As regras que negaram as tentativas estão nas linhas 360 e 373 de `firebase/firestore.rules`.

#### 4. Correção no sistema

Não se aplica. Nenhuma tentativa passou.

#### 5. Refazer o teste

O cenário foi executado em duas sessões independentes, com a mesma regra. Os resultados coincidiram.

#### 6. Conclusão do cenário

No nível das regras, o cliente não consegue gravar mensagens. Na fase 2, a função de envio foi executada em processo: o autor gravado veio do token de autenticação, um senderId enviado pelo cliente foi recusado, e terceiros, conversas encerradas e conteúdos inválidos não geraram mensagem (Parte 4).

### R03: propostas e aceite

#### 1. Estratégia utilizada

A proposta registra quem propôs e qual valor foi oferecido. Ao aceitar, o vendedor compromete esse valor. A estratégia é tentar aceitar a proposta sem passar pelo fluxo oficial, reduzir o próprio valor, apagar a proposta, criar uma proposta nova diretamente e ler a proposta como terceiro.

Por que isso importa no HandMade: um aceite forjado ou um valor alterado depois do acordo geram disputa sem prova.

#### 2. Como a estratégia foi aplicada

Criamos uma proposta pendente, com o valor e uma cópia do preço do anúncio no momento da proposta, o chamado snapshot. Testamos as escritas diretas. Controles positivos: as partes leem a proposta, e a listagem filtrada por participante é permitida.

#### 3. Resultado antes da correção

BLOQUEADO.

- Partes leem a proposta: permitido (controle).
- Terceiro lê a proposta: negado.
- Vendedor marca a proposta como aceita diretamente: negado.
- Comprador reduz o valor da própria proposta: negado.
- Comprador apaga a proposta: negado.
- Comprador cria proposta nova diretamente: negado.
- Comprador lista propostas filtrando participação: permitido (controle). Terceiro lista sem filtro: negado.

A regra que negou as escritas está na linha 410 de `firebase/firestore.rules`.

#### 4. Correção no sistema

Não se aplica às tentativas, porque nenhuma passou. Na fase 2, a função de aceite foi executada em processo: com o preço do anúncio alterado, o aceite foi recusado com a mensagem "The listing changed after this proposal was created."; sem alteração, o pedido foi criado com o evento de criação atribuído ao vendedor (Parte 4).

#### 5. Refazer o teste

O cenário foi executado em duas sessões independentes, com a mesma regra. Os resultados coincidiram.

#### 6. Conclusão do cenário

A proposta não pode ser alterada diretamente pelas partes. O valor acordado fica preso ao snapshot do anúncio, e a aceitação só passa se o anúncio não tiver mudado (Parte 3).

### R04: pagamentos, recibos e eventos do provedor

#### 1. Estratégia utilizada

O estado do pagamento vem do provedor, Stripe ou Mercado Pago, e é gravado pelo servidor. A estratégia é tentar que o comprador leia o registro interno do pagamento, que o vendedor leia os eventos do provedor, que o comprador marque o próprio recibo como estornado, que o vendedor grave um evento falso do provedor e que o vendedor altere o estado do pagamento.

Por que isso importa no HandMade: se o cliente pudesse marcar um pagamento como aprovado ou estornado, uma das partes poderia negar uma transação com base em um registro falso.

#### 2. Como a estratégia foi aplicada

Semeamos pagamento, recibo e evento com as regras desligadas, como o servidor faria. A integração real com o provedor não foi usada.

#### 3. Resultado antes da correção

BLOQUEADO.

- Comprador lê o recibo: permitido (controle).
- Terceiro lê o recibo: negado.
- Comprador lê o pagamento interno: negado.
- Vendedor lê os eventos do provedor: negado.
- Comprador altera o status do recibo: negado.
- Vendedor grava evento falso do provedor: negado.
- Vendedor altera o estado do pagamento: negado.
- Comprador lista os próprios recibos: permitido (controle).

As regras que negaram as tentativas estão nas linhas 528, 538 e 546 de `firebase/firestore.rules`.

#### 4. Correção no sistema

Não se aplica. Nenhuma tentativa passou.

#### 5. Refazer o teste

O cenário foi executado em duas sessões independentes, com a mesma regra. Os resultados coincidiram.

#### 6. Conclusão do cenário

Os registros de pagamento são gravados pelo servidor. O recibo é a única visão do pagamento que o participante consegue ler. A integração com Stripe e Mercado Pago ficou fora do escopo desta página (Parte 3).

### R05: trilha administrativa e notas de moderação

#### 1. Estratégia utilizada

A trilha de auditoria registra quem fez cada ação administrativa e de moderação. A estratégia é tentar ler, criar, alterar e apagar essa trilha, e ler as notas internas da moderação, usando três perfis: um comprador comum, um moderador com papel válido e um visitante sem login.

Por que isso importa no HandMade: se a trilha pudesse ser editada, a plataforma não conseguiria provar as decisões tomadas, nem quem as tomou.

#### 2. Como a estratégia foi aplicada

Criamos um registro de auditoria, uma nota interna de moderação e uma denúncia. Testamos cada tentativa com os três perfis. Como controle, o moderador lê a denúncia. Esse controle prova que o papel de moderador funciona, então as negativas não vêm de uma configuração quebrada.

#### 3. Resultado antes da correção

BLOQUEADO.

- Comprador comum lê a trilha: negado.
- Moderador lê a trilha: negado.
- Moderador grava um registro de auditoria falso: negado.
- Moderador altera ou apaga a trilha: negado.
- Visitante lê a trilha: negado.
- Moderador lê a nota interna do caso: negado.
- Moderador altera o caso diretamente: negado.
- Moderador lê a denúncia (controle): permitido.

A coleção de auditoria não tem regra própria. As negativas vieram da regra de fallback, na linha 580 de `firebase/firestore.rules`. A nota interna e o caso de moderação foram negados pela linha 342.

#### 4. Correção no sistema

Não se aplica às tentativas, porque nenhuma passou. Como recomendação de endurecimento, a coleção de auditoria deveria ter uma regra explícita de bloqueio, em vez de depender do fallback (Parte 3, L6).

#### 5. Refazer o teste

O cenário foi executado em duas sessões independentes, com a mesma regra. Os resultados coincidiram.

#### 6. Conclusão do cenário

Nenhum cliente, nem mesmo um moderador, consegue ler ou alterar a trilha pelo cliente. Hoje essa proteção existe, mas depende da regra de fallback, e não de uma regra específica para a auditoria.

### R06: denúncias e disputas, quem vê e quem decide

#### 1. Estratégia utilizada

Denúncias e disputas têm partes definidas: quem denuncia, quem está na disputa, a moderação e os terceiros. A estratégia testa quem consegue ler cada registro, quem consegue listar sem filtro e se alguém consegue mudar o status diretamente, inclusive um moderador.

Por que isso importa no HandMade: quem decide uma disputa precisa agir pelo caminho oficial, que registra a decisão e quem a tomou. Uma mudança direta de status apaga essa prova.

#### 2. Como a estratégia foi aplicada

Criamos uma denúncia e uma disputa entre comprador e vendedor. Testamos leitura, listagem e escrita direta com quatro perfis: denunciante, parte da disputa, moderador e terceiro.

#### 3. Resultado antes da correção

BLOQUEADO.

- Denunciante lê a própria denúncia: permitido (controle).
- Terceiro lê a denúncia: negado.
- Moderador lê a denúncia: permitido (controle).
- Moderador lista denúncias com limite: permitido (controle).
- Denunciante lista denúncias sem filtro: negado.
- Denunciante lista as próprias denúncias, com filtro: permitido (controle).
- Denunciante altera o status da denúncia: negado.
- Moderador altera o status da denúncia diretamente: negado.
- Parte da disputa lê a disputa: permitido (controle).
- Terceiro lê a disputa: negado.
- Moderador lê a disputa: permitido (controle).
- Comprador marca a disputa como resolvida: negado.
- Moderador marca a disputa como resolvida diretamente: negado.

As escritas foram negadas pelas linhas 338 (denúncias) e 496 (disputas) de `firebase/firestore.rules`.

#### 4. Correção no sistema

Não se aplica às tentativas. Na fase 2, a decisão pelo caminho oficial foi executada em processo: o moderador iniciou a análise da disputa, e o comprador sem claim de moderador foi recusado (Parte 4).

#### 5. Refazer o teste

O cenário foi executado em duas sessões independentes, com a mesma regra. Os resultados coincidiram.

#### 6. Conclusão do cenário

A leitura respeita o papel de cada perfil, e nenhuma decisão pode ser tomada por escrita direta. Na fase 2, a decisão pelo caminho oficial registrou o moderador nos testes executados: o início da análise da disputa e o arquivamento da denúncia ficaram atribuídos a ele.

### R07: consentimento de termos e privacidade

#### 1. Estratégia utilizada

Ao criar a conta, a pessoa aceita os termos de uso e a política de privacidade. Esse aceite precisa ter data do servidor, não pode ser alterado nem apagado depois e precisa estar amarrado ao cadastro. A estratégia tenta: gravar o aceite com data forjada; aceitar os termos sem a privacidade; usar uma versão diferente da fixada; registrar o aceite no caminho de outra pessoa; e alterar ou apagar o aceite depois de gravado.

Por que isso importa no HandMade: se a empresa não consegue provar que a pessoa aceitou os termos em determinada data, não consegue se defender de uma alegação de desconhecimento.

#### 2. Como a estratégia foi aplicada

Testamos um cadastro legítimo, como controle, e depois cada variação indevida, sempre em uma conta nova. Os aceites são gravados no mesmo lote do perfil, porque a regra exige que os três documentos existam juntos depois da escrita.

#### 3. Resultado antes da correção

BLOQUEADO.

- Cadastro legítimo com termos e privacidade: permitido (controle).
- Titular lê o próprio aceite de termos: permitido (controle).
- Terceiro lê o aceite de outra pessoa: negado.
- Titular altera o aceite gravado: negado.
- Titular apaga o aceite de privacidade: negado.
- Cadastro com data de aceite forjada: negado.
- Cadastro com termos não concedidos: negado.
- Cadastro sem o aceite de privacidade: negado.
- Termos com identificador de cadastro diferente: negado.
- Termos com versão diferente da fixada (2.0): negado.
- Titular grava aceite no caminho de outra pessoa: negado.

As negativas vieram das linhas 64 (criação do perfil), 187 (criação do aceite), 208 (alteração do aceite) e 209 (exclusão do aceite) de `firebase/firestore.rules`.

#### 4. Correção no sistema

Não se aplica. Nenhuma tentativa passou.

#### 5. Refazer o teste

O cenário foi executado em duas sessões independentes, com a mesma regra. Os resultados coincidiram.

#### 6. Conclusão do cenário

O aceite é gravado uma única vez, com data do servidor, e fica preso ao cadastro. Nenhuma variação testada conseguiu gravar um aceite diferente do que foi concedido.

### R08: perfil do titular e histórico de alterações

#### 1. Estratégia utilizada

O titular pode editar o próprio perfil, mas não deveria conseguir apagá-lo por esse caminho, mudar o próprio status ou subir o próprio papel. A estratégia tenta: apagar o próprio perfil; mudar o status para excluído; elevar o papel para administrador; repetir uma revisão sem incrementá-la; e verificar se o valor anterior do nome continua no documento depois de uma alteração legítima.

Por que isso importa no HandMade: dados de identidade mudam, e o sistema precisa conseguir reconstruir como era o perfil quando um acordo foi feito.

#### 2. Como a estratégia foi aplicada

Testamos um perfil legítimo. Depois, cada tentativa indevida. Em seguida, uma alteração legítima do nome, como controle, e a leitura do documento para verificar se o valor anterior ficou guardado.

#### 3. Resultado antes da correção

BLOQUEADO nas tentativas indevidas.

- Titular lê o próprio perfil: permitido (controle).
- Terceiro lê o perfil do titular: negado.
- Titular apaga o próprio perfil: negado.
- Titular muda o status para excluído: negado.
- Titular eleva o próprio papel para administrador: negado.
- Titular repete uma revisão sem incrementá-la: negado.
- Titular altera o nome com incremento de revisão: permitido (controle).

Observação: depois da alteração, o nome anterior não permaneceu no documento (`valor-anterior-preservado=false`). As negativas vieram das linhas 104 e 166 de `firebase/firestore.rules`.

#### 4. Correção no sistema

Não se aplica às tentativas, porque nenhuma passou. A ausência de histórico, porém, é uma lacuna de desenho. A correção recomendada é guardar os valores anteriores dos campos de identidade, ou pelo menos uma versão do documento a cada alteração. Essa correção ainda não foi aplicada (Parte 3, L3).

#### 5. Refazer o teste

O cenário foi executado em duas sessões independentes, com a mesma regra. Os resultados coincidiram, inclusive a observação sobre o valor anterior.

#### 6. Conclusão do cenário

O titular não consegue apagar a conta pelo perfil, nem mudar o próprio status ou papel. Mas o documento guarda apenas o valor atual. A auditoria registra quais campos mudaram, sem registrar os valores. Por isso, o sistema não consegue reconstruir o perfil de uma data passada.

### R09: pedidos de exclusão e exportação de dados

#### 1. Estratégia utilizada

Quando a pessoa pede a exclusão ou a exportação dos dados, a plataforma guarda um registro desse pedido e um segredo que liga o registro anonimizado à conta original. A estratégia tenta: ler o pedido de outra pessoa; listar os pedidos; cancelar o próprio pedido mudando o status; ler e gravar o segredo de anonimização; e alterar a exportação.

Por que isso importa no HandMade: se o titular pudesse mexer no segredo, a anonimização deixaria de ser confiável. Se pudesse mudar o status do pedido, poderia tentar escapar de uma revisão de retenção.

#### 2. Como a estratégia foi aplicada

Semeamos um pedido de exclusão em revisão manual, o segredo correspondente e uma exportação pronta. Testamos cada leitura e escrita com o titular e com um terceiro.

#### 3. Resultado antes da correção

BLOQUEADO.

- Titular lê o próprio pedido de exclusão: permitido (controle).
- Terceiro lê o pedido de exclusão: negado.
- Titular lista os pedidos de exclusão: negado.
- Titular muda o status do próprio pedido: negado.
- Titular lê o segredo de anonimização: negado.
- Titular grava um segredo de anonimização falso: negado.
- Titular lê a própria exportação: permitido (controle).
- Titular altera o status da exportação: negado.

As negativas vieram das linhas 218, 224 e 232 de `firebase/firestore.rules`.

#### 4. Correção no sistema

Não se aplica. Nenhuma tentativa passou. O trade-off entre anonimização e rastreabilidade é uma decisão de produto e jurídica, e está detalhado na Parte 3 (L2).

#### 5. Refazer o teste

O cenário foi executado em duas sessões independentes, com a mesma regra. Os resultados coincidiram.

#### 6. Conclusão do cenário

O titular vê o próprio pedido e a própria exportação, mas não consegue ler nem alterar o segredo que sustenta a anonimização.

### R10: avaliações, autoria e imutabilidade

#### 1. Estratégia utilizada

As avaliações ficam ligadas a um pedido e a um autor. A estratégia tenta: alterar a nota depois de publicada; apagar a avaliação; gravar uma segunda avaliação para o mesmo pedido; e verificar se terceiros conseguem lê-la.

Por que isso importa no HandMade: uma avaliação alterada depois da negociação pode prejudicar a reputação de um vendedor, sem que exista prova do que foi de fato dito.

#### 2. Como a estratégia foi aplicada

Semeamos uma avaliação do comprador sobre o vendedor, ligada a um pedido. Testamos as leituras das partes e de um terceiro, além das escritas indevidas.

#### 3. Resultado antes da correção

BLOQUEADO.

- Autor lê a própria avaliação: permitido (controle).
- Avaliado lê a avaliação recebida: permitido (controle).
- Terceiro lê a avaliação: negado.
- Autor altera a nota: negado.
- Avaliado apaga a avaliação: negado.
- Autor grava uma segunda avaliação para o mesmo pedido: negado.
- Autor lista avaliações filtrando participação: permitido (controle).

A regra que negou as escritas está na linha 459 de `firebase/firestore.rules`.

#### 4. Correção no sistema

Não se aplica. Nenhuma tentativa passou.

#### 5. Refazer o teste

O cenário foi executado em duas sessões independentes, com a mesma regra. Os resultados coincidiram.

#### 6. Conclusão do cenário

Quem avaliou não consegue mudar a nota depois, a outra parte não consegue apagar a avaliação, e a escrita direta de uma segunda avaliação para o mesmo pedido é negada.

## Parte 2: Conclusão do processo R

Os dez cenários de repúdio testados na camada de regras ficaram BLOQUEADOS. Foram 92 tentativas por rodada: 65 negativas e 27 controles positivos. Nas duas rodadas não houve divergência, e o hash dos veredictos foi o mesmo.

Nenhuma burla foi observada. Nenhuma tentativa de falsificar, apagar ou alterar registros, a partir do cliente, foi aceita.

O processo também encontrou lacunas que não aparecem nas regras, mas no desenho do sistema: retenção de conversas, exclusão de conta, histórico do perfil e cobertura da trilha administrativa. Elas estão na Parte 3, com severidade.

Por fim, a execução das funções que gravam as trilhas foi feita na fase 2, em processo: pedido (9 testes), proposta (8), disputa e moderação (10) e mensagens (9). Os 36 testes passaram em execução sequencial, sem o emulador de funções e sem triggers. A Parte 4 traz o registro, e a Parte 3.1 mantém a análise de código que motivou os testes.

## Parte 3: Análise de impacto e limites

### 3.1 Trilhas gravadas pelas funções

As regras controlam quem pode ler e escrever. Mas a plataforma também depende das funções que gravam as ações, que ficam em `functions/src`. Nos pontos analisados, essas funções obtêm o autor a partir do token de autenticação e gravam o carimbo de tempo do servidor:

- **Mensagens:** `chat/send-message.ts`, linha 36 (autor obtido do token), e linhas 184 e 202 (operação e notificação com o autor).
- **Transições de pedido:** `orders/update-order-fulfillment.ts`, linhas 149 a 151 (conferência do ator esperado para cada ação), 261 a 275 (evento com `fromStatus`, `toStatus`, `actorUid`, `actorRole` e `createdAt`) e 287 a 292 (auditoria com o mesmo ator).
- **Disputas:** `disputes/open-order-dispute.ts`, linhas 183 (autor da abertura), 203 a 208 (evento) e 224 a 225 (auditoria). Em `disputes/resolve-order-dispute.ts`, a linha 241 registra `resolvedBy`, as linhas 257 a 262 gravam o evento e as linhas 299 e 300 gravam a auditoria.
- **Moderação:** `moderation/resolve-listing-report.ts`, linha 219 (`resolvedBy`) e linhas 251 e 252 (auditoria com o moderador).
- **Pagamentos:** `payments/payment-webhook.ts`, linhas 578 a 595 (registro do evento do provedor, sem o corpo bruto) e 597 e 598 (auditoria com o ator `system`). Em `payments/payment-refund.ts`, a linha 125 restringe o reembolso ao vendedor ou ao moderador, e as linhas 311 e 312 gravam a auditoria.
- **Propostas:** `proposals/create-proposal.ts`, linhas 237 a 264, e `proposals/respond-to-proposal.ts`, linhas 277 a 447.

Interpretação: nesses pontos, a autoria vem do token, e não do cliente. Essa é a base da não repúdio no nível das funções. Para os fluxos de pedido, proposta, disputa, moderação e mensagens, a afirmação foi confirmada em processo na fase 2 (Parte 4). Para pagamentos e as demais funções, ela continua apoiada apenas na leitura do código.

### 3.2 Valor acordado preso ao anúncio

Ao criar uma proposta, o sistema grava o valor oferecido e uma cópia do preço do anúncio (`proposals/create-proposal.ts`, linhas 206 a 213). Na aceitação, `proposals/respond-to-proposal.ts`, linhas 212 a 233, confere se o anúncio continua ativo, com o mesmo dono, a mesma revisão, o mesmo preço e o mesmo modo de precificação. Se algo mudou, o aceite falha com a mensagem `The listing changed after this proposal was created.` O pedido recebe o mesmo snapshot (linhas 258 a 261).

Isso impede que o vendedor mude o preço depois da proposta e ainda aceite o valor antigo como se nada tivesse acontecido.

### 3.3 Lacunas identificadas

A severidade foi classificada pelo impacto em uma eventual disputa.

- **L1: retenção de conversas não considera pedido ou disputa aberta (média).** O domínio define 24 meses de retenção a partir da última mensagem (`domain/chat.ts`, linhas 9 e 183 a 185). Cada mensagem renova o prazo (`chat/send-message.ts`, linhas 141, 142 e 173). A rotina `chat/cleanup-expired-conversations.ts` apaga as conversas vencidas (seleção nas linhas 26 e 27; registro de auditoria nas linhas 91 a 93), sem verificar pedido ou disputa. Também não encontramos prazo para abrir disputa no código de disputas nem no domínio. Consequência: uma disputa aberta depois da exclusão da conversa perde as mensagens da negociação. O pedido, as propostas e os eventos continuam existindo.
- **L2: exclusão de conta torna a atribuição irreversível (média; trade-off com a LGPD).** Ao pedir exclusão, o sistema cria um identificador substituto, o tombstone (`privacy/request-account-deletion.ts`, linha 104). Quem tem pedidos ou pagamentos vai para revisão manual (linha 206), e o mapeamento é gravado em `accountDeletionSecrets` (linha 263). Na conclusão (`privacy/process-account-deletions.ts`), as mensagens passam para o tombstone e o conteúdo é substituído por um marcador (linha 292); as auditorias são anonimizadas (linhas 601 a 611); e o segredo do tombstone é apagado (linhas 634 a 649). Depois disso, o fato continua registrado, mas a plataforma não consegue mais dizer quem o praticou. A LGPD prevê a conservação de dados para cumprimento de obrigação legal ou regulatória (art. 16, I). Definir o prazo e a base legal é uma decisão jurídica e de produto.
- **L3: o perfil não guarda valores anteriores (média para identidade; baixa para os demais campos).** A auditoria de atualização de perfil registra apenas os nomes dos campos alterados (`profile/update-profile.ts`, linhas 125 a 134). O documento guarda o valor atual e um contador de revisão. A observação do cenário R08 confirmou que o nome anterior não permanece no documento.
- **L4: a auditoria de anúncio não guarda o preço anterior (baixa).** A alteração de anúncio grava apenas os campos alterados (`listings/update-listing.ts`, linhas 210 a 222). A lacuna é mitigada pelos snapshots de preço em propostas e pedidos (Parte 3.2).
- **L5: concessão de papéis administrativos e suspensões não aparece no código (média; não verificado).** Não encontramos em `functions/src` nenhuma chamada que conceda papéis administrativos nem rotina de suspensão de conta. As únicas leituras de papéis estão em `privacy/process-account-deletions.ts`, linhas 166 a 169. Se a concessão acontece fora do repositório, ela não gera trilha no sistema. Esta etapa não verificou o procedimento real.
- **L6: a auditoria depende da regra de fallback (baixa; endurecimento).** Não há regra explícita para `auditLogs` em `firestore.rules`. A negativa vem da regra de fallback da linha 580. A proteção funciona, mas uma regra explícita a tornaria visível e auditável.
- **L7: logs do Cloud Logging não verificados (fora do escopo).** Chamadas de função podem registrar UIDs nos logs do Cloud Logging. A retenção desses logs não foi verificada.

### 3.4 Limites desta análise

- **Ambiente.** Todos os testes desta página rodaram em emuladores locais, com o projeto sintético `demo-handmade`. Não houve chamada ao projeto de desenvolvimento na nuvem. As chamadas remotas registradas em 24/10/2026, descritas nas páginas S e T, não se repetiram.
- **Funções.** Os callables de pedido, proposta, disputa, moderação e envio de mensagens foram executados em processo, com `.run()`, contra o emulador do Firestore. Os triggers não foram executados, e o emulador de funções ficou desligado. Pagamentos e as demais funções continuam como análise de código.
- **Pagamentos.** A integração com Stripe e Mercado Pago ficou fora do escopo. Não houve chamada a nenhum dos dois provedores.
- **Protótipo.** O protótipo 5.0 não foi testado nesta página.
- **Cloud Logging.** A retenção dos logs não foi verificada.
- **Credenciais.** Nesta etapa, não foram lidos arquivos de configuração com segredos (`.env*` e `.firebaserc`), e nenhum valor de credencial apareceu nas saídas dos comandos.
- **LGPD.** O texto desta página não é parecer jurídico. A referência legal foi citada, mas a versão oficial não foi consultada nesta etapa.
- **Alcance.** BLOQUEADO não garante ausência de falhas. Um teste mostra apenas o que ele procura.

## Parte 4: Registro de execução

- **Data:** 1º de novembro de 2026.
- **Ambiente:** Windows (maquina local de execucao); OpenJDK 21.0.12.1; Node.js 24.22.1; Firebase CLI 15.34.1; `@firebase/rules-unit-testing` 5.0.1; pacote `firebase` 12.17.1, com SDK Firestore 12.17.0 em execução.
- **Alvo:** projeto `demo-handmade`; Firestore em `127.0.0.1:18080`; emulador de funções desligado.
- **Comando:** `firebase.cmd emulators:exec --only firestore --project demo-handmade "node cenarios-r.mjs N"`, com N = 1 e N = 2.
- **Execução:** duas sessões independentes, cada uma com código de saída 0. Em cada rodada, 92 tentativas, 0 divergências e nenhum veredito INCONCLUSIVO.
- **Regra testada:** `firebase/firestore.rules` do repositório. SHA-256 do arquivo bruto: `d5b016c62e521b248d7a694c89c5a0f62c9b20e672a7b24422ed6b47953a25b6`. O identificador de blob do Git, igual no commit `64cfb85` e no working tree, é `0be5f3d57f82638eab6e6ee73724222b2edd0e50`.
- **Hash SHA-256 dos veredictos:** `54b0779e95f72ff6a5a80725b154ff6237f222359d494cd57a637b758dad3aab`, idêntico nas duas rodadas.
- **Errata do pré-registro:** as contagens por cenário na tabela do plano eram aproximadas. Valem as contagens do script e dos resultados: 65 negativas e 27 controles.
- **Evidências:** `resultado-r-rodada-1.json`, `resultado-r-rodada-2.json`, `r-rodada-1.txt`, `r-rodada-2.txt`, `cenarios-r.mjs` e `PLANO-EXECUCAO-R.md`. Os arquivos foram copiados para `Modelagens de Ameaças/R - Repudiation/` e registrados em `MANIFESTO-SHA256.txt`.
- **Execução das funções (fase 2):** os callables foram invocados em processo com `.run()`, sem o emulador de funções e sem triggers. Arquivos: `pedido.callables.test.mjs` (9 testes), `proposta.callables.test.mjs` (8) e `disputa-moderacao.callables.test.mjs` (10) e `mensagem.callables.test.mjs` (9). Rodaram com o vitest 4.1.10 do projeto `functions`, `firebase-functions` 7.3.2 e `firebase-admin` 14.2.0.
- **Resultado da fase 2:** 36 de 36 testes passaram na execução final, em sequência (`--maxWorkers=1`, timeout de 30 segundos), código de saída 0. Antes dela, uma execução sequencial dos três primeiros arquivos já tinha passado 27 de 27. Callables executados: `updateOrderFulfillment`, `respondToProposal`, `openOrderDispute`, `resolveOrderDispute`, `createListingReport`, `resolveListingReport` e `sendMessage`.
- **Execução paralela (invalidada):** uma rodada com os três arquivos em paralelo teve 10 falhas. Os arquivos compartilham o mesmo emulador, e cada teste limpa o banco com `clearFirestore()`, então um arquivo apagava os dados do outro. A mesma sequência, rodada em série, passou por completo. A rodada paralela foi mantida como evidência dessa interferência, e não como veredito.
- **Aviso de rede:** em todas as execuções, o Node registrou `MetadataLookupWarning`, uma tentativa de localizar credenciais pelo serviço de metadados do Google. A tentativa falhou. Os clientes foram configurados para o emulador (`FIRESTORE_EMULATOR_HOST` = `127.0.0.1:18080`), e a origem exata do aviso não foi investigada.
- **Hashes dos scripts executados (SHA-256):** `pedido.callables.test.mjs` 9E91CD8D509F83F05C0E0E068B1820E541288DCEE6A72689AF9A70E2F5EE6466; `proposta.callables.test.mjs` 7385B43C9342E309AF846C43EB6CF75465898B1D3104D3E64A1DF6ECF4E746E1; `disputa-moderacao.callables.test.mjs` CCC1F78DD27CEA88575B7327C94ED41B0FBB994E76D5429375122BD4FCB78F7B; `mensagem.callables.test.mjs` 3B8041F533A37261FB58D6C1EE2AB71B724429D59847EC0507CEA1121C9CA29A.
- **Evidências da fase 2:** `resultado-final.json` (36 testes, execução válida), `resultado-sequencial.json` (27 testes, etapa anterior) e `execucao-paralela-invalida.json`, em `Modelagens de Ameaças/R - Repudiation/fase2-callables/`, com cópias sanitizadas dos testes e dos resultados, sem caminhos absolutos. Os hashes das cópias estão no manifesto.

## Parte 5: Referências

MICROSOFT. Threat modeling framework. [S. l.]: Microsoft Learn, 2026. Disponível em: https://learn.microsoft.com/en-us/training/modules/tm-use-a-framework-to-identify-threats-and-find-ways-to-reduce-or-eliminate-risk/1b-threat-modeling-framework. Mesma referência usada nas páginas S e T.

FIREBASE. Build unit tests. [S. l.]: Google, 2026. Disponível em: https://firebase.google.com/docs/rules/unit-tests. Mesma referência usada nas páginas S e T.

BRASIL. Lei nº 13.709, de 14 de agosto de 2018. Lei Geral de Proteção de Dados Pessoais (LGPD), art. 16, inciso I. Referência legal citada na lacuna L2. A versão oficial não foi consultada nesta etapa.

## Parte 6: Glossário

| Termo | O que significa |
|---|---|
| Repudiation (repúdio) | Categoria STRIDE em que alguém nega ter praticado uma ação, e o sistema não tem prova para refutar a negação. |
| Não repúdio | Propriedade que impede a negação de uma ação, por meio de autoria, integridade do registro e carimbo de tempo confiável. |
| Trilha de auditoria | Registro de ações com quem fez, o que fez e quando. No projeto, as coleções `auditLogs` e as subcoleções `events`. |
| Autoria pelo token | Identificação de quem fez a ação, obtida da conta autenticada, e não de um campo enviado pelo cliente. |
| Carimbo de tempo do servidor | Data e hora gravadas pelo servidor, e não pelo aparelho do usuário, para que o cliente não escolha a data. |
| Snapshot de preço | Cópia do preço do anúncio no momento da proposta ou do pedido. Preserva o valor acordado, mesmo se o anúncio mudar depois. |
| Tombstone | Identificador substituto usado depois da exclusão de conta. Preserva registros sem o vínculo direto com a pessoa. |
| Anonimização | Retirada do vínculo entre os dados e a pessoa. No HandMade, feita com o tombstone e com o segredo que o sustenta. |
| Retenção | Prazo durante o qual um dado é mantido antes de ser apagado. |
| Regra de fallback (catch-all) | Regra que nega qualquer caminho sem regra explícita. Em `firestore.rules`, é ela que nega as coleções sem regra própria. |
| Write-once | Padrão em que um registro é criado uma vez e não pode ser alterado nem apagado pelo cliente. |
| Controle positivo | Operação legítima incluída no teste para provar que o teste reconhece quando algo é permitido. |
| Hash SHA-256 | Código de tamanho fixo calculado a partir do conteúdo de um arquivo. Muda se qualquer caractere mudar. |
| Emulador | Programa que roda no próprio computador e imita um serviço da nuvem, para testar sem tocar nos dados reais. |
| example.com | Domínio reservado para testes e exemplos. Não recebe e-mails reais. |