# Modelagem de Ameaças STRIDE — Denial of Service

## Parte 1 — Estratégias testadas

### Cenários: APP-D01 a APP-D06

#### 1. Estratégia utilizada

Avaliação dinâmica e estática dos controles de consumo de recursos do HandMade no projeto sintético `demo-handmade`, com dados artificiais, emuladores locais, volumes limitados, controles legítimos e verificação do estado persistido, sem provocar indisponibilidade.

#### 2. Como a estratégia foi aplicada

O arquivo novo `audit-20261114/tests/assessment-de.test.mjs` executou handlers inalterados de `sendMessage` e `createListingDraft` pelo ponto de teste `.run()`, além de solicitações reais aos emuladores pelo SDK de testes de regras. O Admin SDK preparou dados e verificou o estado local; Functions Emulator, gatilhos e integrações externas permaneceram desligados.

Aplicaram-se os vetores da tabela, com chaves distintas para frequência e quota, chave constante para repetição, consultas equivalentes e uploads no próprio avatar. APP-D06 verificou metadados após cada escrita e conteúdo final por SHA-256, confrontando a autorização literal da regra.

#### 3. Resultados obtidos

| Cenário | Veredicto | Resultado efetivamente observado | Capturas |
|---|---|---|---|
| APP-D01 — frequência de mensagens | **BLOQUEADO** | 20 mensagens aceitas em 444 ms; a 21ª retornou `resource-exhausted`. Persistiram 20 mensagens e contador 20 na janela de 60 s. | [1](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/Denial%20of%20Service/20261114-recapture-APP-D01-de-APP-D01-1-p01-1794695069319.png), [2](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/Denial%20of%20Service/20261114-recapture-APP-D01-de-APP-D01-1-p02-1794695069319.png) |
| APP-D02 — amplificação por repetição | **BLOQUEADO** | Dez chamadas com a mesma chave retornaram resultado idêntico; permaneceram uma mensagem, uma operação, uma notificação e contador 1. | [1](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/Denial%20of%20Service/20261114-recapture-APP-D02-de-APP-D02-2-p01-1794695069319.png), [2](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/Denial%20of%20Service/20261114-recapture-APP-D02-de-APP-D02-2-p02-1794695069319.png) |
| APP-D03 — quota de anúncios gratuitos | **BLOQUEADO** | Dez rascunhos criados; a 11ª solicitação retornou `resource-exhausted`. Inventário final: dez documentos `draft`. | [1](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/Denial%20of%20Service/20261114-recapture-APP-D03-de-APP-D03-3-p01-1794695069319.png), [2](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/Denial%20of%20Service/20261114-recapture-APP-D03-de-APP-D03-3-p02-1794695069319.png) |
| APP-D04 — consultas excessivas | **BLOQUEADO** | Consulta pública com limite 50 aceita, retornando o documento preparado; limite 51 e ausência de limite rejeitados com `permission-denied`. | [1](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/Denial%20of%20Service/20261114-recapture-APP-D04-de-APP-D04-4-p01-1794695069319.png), [2](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/Denial%20of%20Service/20261114-recapture-APP-D04-de-APP-D04-4-p02-1794695069319.png) |
| APP-D05 — tamanho e tipo de upload | **BLOQUEADO** | 5.242.881 bytes e `application/octet-stream` rejeitados com `storage/unauthorized`; objeto ausente após os ataques. PNG de 68 bytes aceito e confirmado nos metadados. | [1](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/Denial%20of%20Service/20261114-recapture-APP-D05-de-APP-D05-5-p01-1794695069319.png), [2](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/Denial%20of%20Service/20261114-recapture-APP-D05-de-APP-D05-5-p02-1794695069319.png) |
| APP-D06 — repetição de uploads válidos | **BURLADO** | Doze escritas aceitas em 112 ms, total de 816 bytes enviados a um único caminho. Leitura final HTTP 200 e SHA-256 coincidente; regra sem controle de frequência por conta. | [1](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/Denial%20of%20Service/20261114-recapture-APP-D06-de-APP-D06-6-p01-1794695069319.png), [2](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/Denial%20of%20Service/20261114-recapture-APP-D06-de-APP-D06-6-p02-1794695069319.png), [3](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/Denial%20of%20Service/20261114-recapture-APP-D06-de-APP-D06-6-p03-1794695069319.png) |

#### 4. Conclusão dos cenários

APP-D01 a APP-D05 contiveram os vetores, com controles legítimos aceitos. APP-D06 demonstrou ausência de restrição de frequência para uploads válidos. **BURLADO** refere-se a essa lacuna; o ensaio não demonstrou queda, esgotamento de quota ou DoS em produção, nem avaliou ataques distribuídos ou capacidade global.

## Parte 2 — Conclusão do processo

APP-D01 — **BLOQUEADO**; APP-D02 — **BLOQUEADO**; APP-D03 — **BLOQUEADO**; APP-D04 — **BLOQUEADO**; APP-D05 — **BLOQUEADO**; APP-D06 — **BURLADO**. Distribuição final: cinco bloqueados e um burlado; nenhum **INCONCLUSIVO** ou **NÃO APLICÁVEL** entre os seis cenários executados.

## Parte 3 — Análises de impacto

**Componentes:** chat, anúncios, consultas Firestore e avatar no Storage. Limites, idempotência e validação de uploads mitigaram os vetores testados. O limite de mensagens é por remetente e conversa, sem comprovar proteção global. Solicitações rejeitadas ainda podem consumir avaliações de regras, leituras ou invocações.

**APP-D06 — severidade MÉDIA, de impacto potencial:** substituições repetidas podem elevar operações, tráfego e custos em maior escala. Propriedade, teto de 5 MiB, MIME e metadados permanecem protegidos. O ensaio manteve um objeto final de 68 bytes; não demonstrou crescimento ilimitado de armazenamento ou indisponibilidade.

**Recomendações:** autorização confiável com limites de frequência e orçamento por conta, monitoramento de abuso e alertas de consumo; avaliar App Check e limites implantados. Nenhum código, regra ou configuração foi alterado.

## Parte 4 — Registro de execução

- **Data e horário:** 14/11/2026, 19h24, America/Sao_Paulo; Windows 11 Pro, compilação 26200.
- **Ferramentas:** Node.js 24.22.1; Java 21.0.12.1; Firebase CLI 15.34.1; Vitest 4.1.10; Rules Unit Testing 5.0.1; Firebase JS SDK 12.17.1; Admin SDK 14.2.0; Firebase Functions 7.3.2.
- **Ambiente:** `demo-handmade`; exclusivamente `127.0.0.1`: Auth 19099, Firestore 18080 e Storage 19199. Contextos de autenticação sintéticos; App Check desativado apenas no perfil local. Execução direta `.run()` não testa validação HTTP/JWT, IAM ou quotas de produção.
- **Execução:** seis cenários D/seis casos com asserções satisfeitas: cinco bloqueados e uma lacuna. Suíte D/E: onze casos satisfeitos, saída 0. Registros em `audit-20261114/outputs/de.txt` e `de-vitest.json`, com rastreabilidade SHA-256 no inventário interno.
- **Evidências:** treze capturas reais do navegador Chrome local vinculadas na tabela, em `Modelagens de Ameaças/Denial of Service/`, exibindo registros de fonte, saída e estado efetivos; não são telas do aplicativo ou terminal. Nenhum serviço remoto, usuário real ou quota de produção foi afetado.

## Parte 5 — Referências

FIREBASE. *Connect your app and start prototyping*. https://firebase.google.com/docs/emulator-suite/connect_and_prototype. Acesso em: 14 nov. 2026.

FIREBASE. *Securely query data*. https://firebase.google.com/docs/firestore/security/rules-query. Acesso em: 14 nov. 2026.

FIREBASE. *Use conditions in Firebase Cloud Storage Security Rules*. https://firebase.google.com/docs/storage/security/rules-conditions. Acesso em: 14 nov. 2026.

Fontes primárias: regras atuais `repositorio/firebase/firestore.rules` e `storage.rules`; handlers `send-message.ts` e `create-listing-draft.ts`; resultados e capturas desta execução.

## Parte 6 — Glossário

| Termo | Definição |
|---|---|
| **Denial of Service (DoS)** | Ameaça à disponibilidade decorrente de consumo ou bloqueio de recursos necessários ao serviço. |
| **Idempotência** | Repetição da mesma operação sem multiplicar seu efeito persistido. |
| **Rate limiting** | Restrição da frequência de operações em uma janela temporal. |
| **Quota** | Limite de utilização; neste ensaio, limite aplicativo de dez anúncios do plano gratuito. |
| **MIME / MiB** | Identificador do tipo de conteúdo / unidade de 1.048.576 bytes. |
| **Read-back / SHA-256** | Leitura após escrita / resumo criptográfico usado para verificar identidade do conteúdo. |
| **App Check** | Mecanismo de atestação do cliente cuja configuração implantada não foi avaliada neste ensaio. |