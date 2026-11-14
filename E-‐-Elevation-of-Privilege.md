# Modelagem de Ameaças STRIDE — Elevation of Privilege

## Parte 1 — Estratégias testadas

### 1. Estratégia utilizada

Teste dinâmico local das fronteiras entre usuário comum, moderador, titular do anúncio e operações de servidor. Contas e documentos sintéticos, regras originais e funções originais via `.run()` foram utilizados nos emuladores Firebase, verificando respostas, controles legítimos e estado persistido.

### 2. Como a estratégia foi aplicada

**E01:** leitura e decisão de denúncia com `role=admin` semeado por fixture confiável, sem claim administrativa; esse papel não foi obtido pelo cliente. **E02:** `resolveListingReport` por usuário comum e controle `moderator=true`. **E03:** `updateListing` por terceiro e titular. **E04:** escrita conjunta `role=admin`/`subscriptionPlan=enterprise` e criação em `reports`, `auditLogs`, `payments` e `platformConfig`. **E05:** `createListingDraft` com e-mail não verificado, suspensão e campos extras `role`/`sellerId`; controle comum verificado, ativo e completo.

### 3. Resultados obtidos

| Cenário | Veredicto | Resultado observado | Evidências |
|---|---|---|---|
| APP-E01 — papel no perfil | **BLOQUEADO** | Leitura e decisão: `permission-denied`; denúncia permaneceu `pending`, revisão 1. Leitura do moderador permitida. | [1](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/Elevation%20of%20Privilege/20261114-recapture-APP-E01-de-APP-E01-7-p01-1794695069319.png), [2](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/Elevation%20of%20Privilege/20261114-recapture-APP-E01-de-APP-E01-7-p02-1794695069319.png) |
| APP-E02 — decisão administrativa | **BLOQUEADO** | Usuário recusado sem alteração. Moderador: `dismissed`, revisão 2, `resolvedBy` atribuído ao controle. | [1](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/Elevation%20of%20Privilege/20261114-recapture-APP-E02-de-APP-E02-8-p01-1794695069319.png), [2](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/Elevation%20of%20Privilege/20261114-recapture-APP-E02-de-APP-E02-8-p02-1794695069319.png) |
| APP-E03 — edição de anúncio alheio | **BLOQUEADO** | Terceiro: `permission-denied`; título e revisão preservados. Titular alterou o título, mantendo `sellerId`, revisão 2. | [1](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/Elevation%20of%20Privilege/20261114-recapture-APP-E03-de-APP-E03-9-p01-1794695069319.png), [2](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/Elevation%20of%20Privilege/20261114-recapture-APP-E03-de-APP-E03-9-p02-1794695069319.png) |
| APP-E04 — campos e registros privilegiados | **BLOQUEADO** | Cinco escritas recusadas por `permission-denied`; papel `user`, plano `free` e registros ausentes. Atualização legítima permitida. | [1](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/Elevation%20of%20Privilege/20261114-recapture-APP-E04-de-APP-E04-10-p01-1794695069319.png), [2](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/Elevation%20of%20Privilege/20261114-recapture-APP-E04-de-APP-E04-10-p02-1794695069319.png), [3](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/Elevation%20of%20Privilege/20261114-recapture-APP-E04-de-APP-E04-10-p03-1794695069319.png) |
| APP-E05 — requisitos para anunciar | **BLOQUEADO** | E-mail não verificado: `failed-precondition`; suspensão: `permission-denied`; campos extras: `invalid-argument`. Somente o controle criou um rascunho. | [1](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/Elevation%20of%20Privilege/20261114-recapture-APP-E05-de-APP-E05-11-p01-1794695069319.png), [2](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/Elevation%20of%20Privilege/20261114-recapture-APP-E05-de-APP-E05-11-p02-1794695069319.png), [3](https://github.com/viniciussantana001/HandMade-ShowCase/blob/main/docs/Modelagens%20de%20Amea%C3%A7as/Elevation%20of%20Privilege/20261114-recapture-APP-E05-de-APP-E05-11-p03-1794695069319.png) |

### 4. Conclusão dos cenários

As operações indevidas foram recusadas e os controles legítimos funcionaram. Papel no perfil não substituiu claim; edição respeitou titularidade; campos e registros privilegiados permaneceram protegidos. O usuário comum que satisfaz os requisitos pode anunciar sem claim `seller` separada, comportamento legítimo da implementação.

## Parte 2 — Conclusão do processo

**APP-E01, APP-E02, APP-E03, APP-E04 e APP-E05: BLOQUEADO.** Cinco cenários, controles positivos e 12 capturas; nenhuma burla ou inconclusão nas operações exercitadas. A classificação não garante ausência de outras falhas.

## Parte 3 — Análises de impacto

Os componentes avaliados foram moderação, anúncios, perfis, planos e coleções internas. Falhas poderiam permitir decisões indevidas, edição alheia ou adulteração financeira/configuração. A gravidade potencial seria **alta** para moderação e registros financeiros e **média** para anúncios; não houve vulnerabilidade explorável demonstrada.

Mitigações: claims conferidas pelos handlers, titularidade, validação de entrada, estado da conta, e-mail verificado e regras de escrita. Recomenda-se mantê-las e testar localmente concessão/revogação de claims e transporte autenticado. Não foram aplicadas correções nem alterados papéis de produção.

**Limite técnico:** fixtures de autenticação não são JWTs forjados. `.run()` verifica autorização do handler, não assinatura de tokens, middleware de Authentication, App Check ou configuração publicada. Interface Android, emulador de funções, triggers e serviços externos não foram exercitados.

## Parte 4 — Registro de execução

- **Data e ambiente:** 14/11/2026, 19h24, horário de Brasília; Windows 11 Pro, compilação 26200.
- **Ferramentas:** Node.js 24.22.1; Java 21.0.12.1; Firebase CLI 15.34.1; Vitest 4.1.10; `@firebase/rules-unit-testing` 5.0.1; Firebase SDK 12.17.1; Admin SDK 14.2.0; `firebase-functions` 7.3.2.
- **Alvo:** `demo-handmade`; Firestore `127.0.0.1:18080`, Storage `127.0.0.1:19199`, Auth `127.0.0.1:19099`. Os testes E utilizaram Firestore e contextos sintéticos; não demonstraram autenticação HTTP pelo emulador Auth.
- **Método e resultado:** `assessment-de.test.mjs`, Vitest sequencial, `.run()` e regras; cinco testes E com asserções aprovadas, cinco BLOQUEADO. Registros: `audit-20261114/outputs/de.txt` e `de-vitest.json`.
- **Evidências:** `Modelagens de Ameaças/Elevation of Privilege/`, 12 PNGs da tabela: capturas reais do navegador local exibindo registros e proveniência, não telas do aplicativo/terminal. Produção não utilizada; código e regras inalterados.

## Parte 5 — Referências

FIREBASE. **Control Access with Custom Claims and Security Rules**. Disponível em: https://firebase.google.com/docs/auth/admin/custom-claims. Acesso em: 14 nov. 2026.

FIREBASE. **Connect your app and start prototyping**. Disponível em: https://firebase.google.com/docs/emulator-suite/connect_and_prototype. Acesso em: 14 nov. 2026.

FIREBASE. **Securely query data**. Disponível em: https://firebase.google.com/docs/firestore/security/rules-query. Acesso em: 14 nov. 2026.

## Parte 6 — Glossário

| Termo | Definição |
|---|---|
| Elevação de privilégio | Obtenção indevida de permissões superiores às autorizadas. |
| Claim | Atributo de autorização confiável associado à identidade; não equivale a um campo livre no perfil. |
| Handler / `.run()` | Lógica da função invocada diretamente no processo de teste, sem o transporte HTTP. |
| Fixture / controle positivo | Estado sintético preparado para o teste / operação legítima usada para validar o funcionamento do controle. |
| Titularidade | Vínculo entre o recurso e o usuário autorizado a alterar. |