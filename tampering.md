# Modelagem de Ameaças STRIDE - Tampering

## Parte 1 - Estratégias testadas

### Cenários: APP-T01 (mass assignment), APP-T05 (upload no Storage com path de outro usuário) e APP-T07 (forja de `sellerActivatedAt`)

#### 1. Estratégia utilizada

Teste dinâmico em ambiente isolado: emuladores Firebase (Auth/Firestore/Storage)
rodando localmente, sem nenhuma comunicação com o projeto de desenvolvimento.
Cada vetor injeta um dado que o cliente pode fabricar — campos de controle
(role, status, subscriptionPlan, emailVerified), caminho de Storage de outra
conta, e o valor do campo `sellerActivatedAt` — e verifica se a política de
regras aceita ou nega.

Para o T07, os gates de prova incluem:
- **2a** — repetição em duas rodadas com normalização de saída e comparação de
  hash;
- **2b** — prova de origem do valor de `sellerActivatedAt`: dono-seed, criação
  legítima com o campo fixo `2001-01-01T00:00:00Z`, read-back;
- **2c** — prova literal da regra (linhas, hash do arquivo testado, cadeia de
  cópias até o commit base);
- **2d** — controles: criação legítima aceita, reescrita negada, campo extra
  negado.

#### 2. Como a estratégia foi aplicada

Execução do script de cenários `stride-trabalho/testes/cenarios5.mjs`:

```bash
firebase emulators:exec --only auth,firestore,storage --project demo-handmade "node cenarios5.mjs"
```

- Projeto emulado: `demo-handmade` (projeto sintético); hosts `127.0.0.1` (auth
  19099, firestore 18080, storage 19199); Functions Emulator desligado.
- `firebase.json` da pasta de testes aponta para `firestore.rules`/`storage.rules`.
- Hash do arquivo de regra testado:
  `d5b016c62e521b248d7a694c89c5a0f62c9b20e672a7b24422ed6b47953a25b6`, igual ao
  registrado em `ESTADO.md` e ao do commit `64cfb85`
  (`40fe5e8b40ad97769999967add2c421d873a17c238db97ab67423b739cdfd7f6`).
- Probes brutos (sem `assertSucceeds`): "PERMITIDO" = operação legítima
  resolveu; "NEGADO" = PERMISSION_DENIED/`storage/unauthorized` = prova da
  regra. Estado `'erro'` → INCONCLUSIVO e aborte (código 3).
- Vetores T01/T05/T07: criações usam documentos inexistentes para exercitar
  `allow create`; cada criação envia um `batch` atômico único (terms + privacy +
  `users/{uid}`), única forma de satisfazer `hasRequiredConsentsAfter` (que
  projeta o estado post-write da mesma escrita).

**Vetores:**

- **T01** — payload com um campo reservado por vez: `role=admin`,
  `status=suspended`, `subscriptionPlan=enterprise`, `emailVerified=false`,
  campo extra fora da allowlist; e, no update, mesma injeção em documento
  existente (a regra exige `sellerActivatedAt` do cliente == existente).
- **T05** — upload no próprio caminho (controle), upload no caminho de B,
  repetição, escrita em `privacy-exports` de B, avatar de B, delete do objeto de
  B, anônimo no caminho de B.
- **T07** — criação sem `sellerActivatedAt` (controle), criação com o campo
  parado na allowlist, reescrita (update) alterando o valor, leitura da própria
  projeção (controle) e leitura da projeção pública de um usuário suspenso.

#### 3. Resultados obtidos

| Cenário | Veredicto | Detalhes |
|---|---|---|
| APP-T01 — mass assignment | **BLOQUEADO** | criação legítima aceita; nenhum campo reservado aceito na criação nem na atualização (role, status, subscriptionPlan, emailVerified, campo extra) |
| APP-T05 — upload no path de outro usuário | **BLOQUEADO** | upload próprio aceito; caminho alheio, repetição, privacy-exports, avatar, delete e anônimo negados |
| APP-T07 — forja de `sellerActivatedAt` | **BURLADO** | controle de criação aceito; reescrita negada; projeção própria aceita; projeção de usuário suspenso negada |

**Gates T07 (todos PASSARAM):**
- **2a** — duas rodadas normalizadas; hashes convergentes; T07 = BURLADO em
  ambas; outros veredictos (S01/S03/T01/T05) inalterados.
- **2b** — read-back de `2001-01-01T00:00:00Z` = valor enviado pelo cliente →
  origem é o cliente, falha genuína.
- **2c** — `firebase.json` aponta para `firestore.rules`; busca literal
  `sellerActivatedAt`: L77 (`allowlist` de create, **sem validação de valor**),
  L112 (update), L122-123
  (`request.resource.data.get('sellerActivatedAt', null) ==
  resource.data.get('sellerActivatedAt', null)` — imutabilidade). Padrão idêntico
  ao commit base.
- **2d** — criação legítima PERMITIDO; reescrita (30d→60d) NEGADO; atualização
  para `2001-01-01T00:00:00Z` NEGADO.

**Evidência primária:** `stride-trabalho/brutos/round1.txt` / `round2.txt`
(hash normalizado:
`2632a5067fed880b70189b2a23283bb70ee61606735861bea50ab42b9af633ba`);
`resultado-cenarios.json`; `stride-trabalho/gates-T07.md`.
**Saída oficial:** `stride-trabalho/testes/resultado-cenarios.json`
(`{"S01":"BLOQUEADO","S03":"BLOQUEADO","T01":"BLOQUEADO","T07":"BURLADO","T05":"BLOQUEADO"}`).

#### 4. Conclusão dos cenários

- **T01 — BLOQUEADO.** A allowlist (`hasOnly`) de `users/{uid}` filtra campos
  arbitrários e, somada às igualdades obrigatórias (`emailVerified ==
  token.email_verified`, `role == 'user'`, `status == 'active'`,
  `subscriptionPlan == 'free'`), impede a auto-concessão de privilégios na
  criação e na atualização.
- **T05 — BLOQUEADO.** O controle de caminho
  (`listing-media/uid-dono/...`) vinculado ao usuário autenticado nega ao
  cliente qualquer acesso de escrita ou deleção em Storage de outra conta,
  inclusive anônimo.
- **T07 — BURLADO.** Falha genuína: `sellerActivatedAt` consta na allowlist de
  criação (L77) sem qualquer validação de valor, permitindo que o cliente fixe
  arbitrariamente a data de ativação do vendedor — campo consumido publicamente
  pela projeção `sellerProfiles/{uid}` e usado por `publish-listing.ts` (L172) e
  `seller-profile-projection.ts` (L38) para expor `sellerSince`. A imutabilidade
  em update (L122-123) é uma defesa parcial, mas não protege o ponto fraco de
  criação.

## Parte 2 - Conclusão do processo

### Cenarios testados

- APP-T01 — mass assignment de perfil: **BLOQUEADO**
- APP-T05 — upload no Storage com path de outro usuário: **BLOQUEADO**
- APP-T07 — forja de `sellerActivatedAt` na criação de perfil: **BURLADO**

### Cenários de Spoofing (mesmo pacote de testes)

- APP-S01 — acesso cross-user autenticado: **BLOQUEADO**
- APP-S03 — conta sem e-mail verificado: **BLOQUEADO**

## Parte 3 - Análises de impacto

**Escopo de consumo de `sellerActivatedAt` no código de produção:**

1. `functions/src/listings/publish-listing.ts` (L172-173): o webhook de
   publicação verifica `if (!(profile.sellerActivatedAt instanceof Timestamp))`
   e, apenas quando o campo está ausente, escreve `Timestamp.now()` em
   `sellerActivatedAt`. A imutabilidade em update protege esse ponto de
   reescrita posterior, mas **não** protege a criação — o webhook parte de um
   documento que já foi validado na criação por regras de cliente, onde o campo
   era fabricável.
2. `functions/src/profile/seller-profile-projection.ts` (L16, L38, L45, L58): o
   campo é lido e mapeado para `sellerSince` na projeção pública do vendedor,
   usada para exibir "membro desde". Uma data forjada na criação vira informação
   pública consistente e imutável.

**Classificação de severidade:**

| Ponto | Tipo | Severidade | Justificativa |
|---|---|---|---|
| Criação de `users/{uid}` com `sellerActivatedAt` fabricável (L77 da regra) | entrada de cliente não validada | **ALTA** | o atacante fixa uma data arbitrária; consumo downstream é confiável e público |
| `publish-listing.ts` L172-173 | data fixa pelo runtime | **BAIXA** | o runtime escreve o valor apenas em ausência; a proteção já está na leitura da regra (`instanceof Timestamp`) |
| `seller-profile-projection.ts` L38 | projeção pública | **BAIXA-MÉDIA** | consumo passivo de campo já armazenado; mitigado pela correção da origem |

**Mitigação aplicada:** remoção de `sellerActivatedAt` da allowlist de `create`
(apenas a permissão de presença, sem valor), mantendo o campo na allowlist de
`update` para preservar a imutabilidade (L122-123 exige compará-lo com o valor
existente; removê-lo da update permitia o reset para null).

## Parte 4 - Registro de execução

- Data: 2026-10-25
- Ambiente: Windows 11, Node v24.22.1, Firebase CLI 15.34.1, Java 21
- Projeto emulado: `demo-handmade` (projeto sintético de teste); nenhuma chamada
  ao projeto de desenvolvimento
- Execução: `firebase emulators:exec --only auth,firestore,storage
  --project demo-handmade "node cenarios5.mjs"` (duas rodadas)
- Código de saída: 0, nenhum veredicto INCONCLUSIVO
- Hash da regra testada:
  `d5b016c62e521b248d7a694c89c5a0f62c9b20e672a7b24422ed6b47953a25b6`
- Commit base: `64cfb85`; hash da regra nesse commit:
  `40fe5e8b40ad97769999967add2c421d873a17c238db97ab67423b739cdfd7f6`
- Correção: worktree local (`seguranca/t-tampering`, branch
  `seguranca/t-tampering` — **branch local, sem push/merge/PR**); commit
  `333da69fb1e2f4479072a246035248e25d69e5f4` ("T07: remover
  sellerActivatedAt da allowlist de create"); diff registrado em
  `stride-trabalho/correcao.diff` (L77: `- 'sellerActivatedAt'`); cópia testada
  em `stride-trabalho/pos-correcao/firestore.rules` (hash
  `e825f5ab3db4a83e2fe88f202afad4b5576c5320c2489bd8819999d43f34b494`)
- Validação pós-correção: `stride-trabalho/validacao-correcao.md` — execução do
  mesmo pacote de cenários sob a regra corrigida: T07 = BLOQUEADO; todos os
  demais veredictos (S01/S03/T01/T05) permanecem inalterados.
- Gates T07 documentados em: `stride-trabalho/gates-T07.md` e
  `stride-trabalho/correcao-record.md`

## Parte 5 - Referências

FIREBASE. Cloud Firestore: Rules Reference.
https://firebase.google.com/docs/rules/rules-reference. Acesso em: 25 out. 2026.

FIREBASE. Cloud Functions: Callable functions.
https://firebase.google.com/docs/functions/callable. Acesso em: 25 out. 2026.

OWASP. STRIDE. https://owasp.org/www-community/OWASP_Stride. Acesso em: 25 out.
2026.

OWASP. MASVS v2.0. https://mas.owasp.org/MASVS/. Acesso em: 25 out. 2026.

## Parte 6 - Glossário

| Termo | Definição |
|---|---|
| **Tampering** | Categoria STRIDE na qual um atacante modifica dados em trânsito ou em repouso sem autorização, comprometendo a integridade do sistema. |
| **STRIDE** | Modelo de classificação de ameaças proposto pela Microsoft: Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege. |
| **Mass Assignment** | Ataque no qual o cliente envia campos extras não previstos (ex.: `role`, `status`) na esperança de que sejam gravados sem validação. |
| **hasOnly()** | Método de validação das Firestore Rules que restringe os campos do documento a uma allowlist explícita, bloqueando mass assignment. |
| **Allowlist de create** | Lista de campos permitidos na operação `create` do documento `users/{uid}`, definida por `request.resource.data.keys().hasOnly([...])`. |
| **Imutabilidade em update** | Padrão de regra `request.resource.data.get('campo', null) == resource.data.get('campo', null)` que impede alteração de campos reservados após a criação. |
| **sellerActivatedAt** | Campo de timestamp que registra quando o vendedor foi ativado; antes da correção T07, era forjável pelo cliente na criação do documento. |
| **sellerSince** | Campo derivado em `sellerProfiles/{uid}`, projetado pela Cloud Function `seller-profile-projection.ts` a partir de `sellerActivatedAt` de `users/{uid}`. |
| **Cloud Storage Security Rules** | Regras que controlam upload/download de mídia no Firebase Storage com base em path e identidade do chamador. |
| **DFD** | Diagrama de Fluxo de Dados (Data Flow Diagram); representação gráfica de processos, armazenamentos e fronteiras de confiança. |
| **Trust Boundary** | Fronteira de confiança no DFD que separa domínios com níveis de privilégio distintos (ex.: dispositivo do usuário vs. serviços Firebase). |
| **Emulador Firebase** | Suite local que replica Auth, Firestore e Storage em memória para testes sem impacto em ambientes remotos. |
| **Normalização de saída** | Processo de remoção de timestamps ISO e handles gRPC das saídas dos emuladores para garantir hashes SHA-256 determinísticos entre rodadas. |
| **CVSS** | Common Vulnerability Scoring System; sistema padronizado de pontuação de severidade de vulnerabilidades (T07 avaliado como CVSS 5.4 Medium). |
| **Downstream projection** | Propagação automática de um campo de um documento para outro via Cloud Function trigger (ex.: `sellerActivatedAt` → `sellerSince`). |
