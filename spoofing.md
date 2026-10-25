# Modelagem de Ameaças STRIDE - Spoofing

## Parte 1 - Estratégias testadas

### Cenários: APP-S01 (acesso cross-user) e APP-S03 (conta sem e-mail verificado)

#### 1. Estratégia utilizada

Teste dinâmico em ambiente isolado: emuladores Firebase autenticados e de
Firestore/Storage rodando localmente, sem nenhuma comunicação com o projeto de
desenvolvimento. Cria-se um segundo usuário autenticado (A, "atacante") que
possui token de autenticação válido e, a partir dele, tenta (a) ler o perfil do
usuário B (vítima) e (b) escrever no perfil de B — atacando diretamente a
política de acesso baseada em identidade.

No S03, o ataque é exercitado pela divergência entre estado de conta e token:
uma escrita de registro que a regra exige `emailVerified == token.email_verified`.

#### 2. Como a estratégia foi aplicada

Execução do script de cenários `stride-trabalho/testes/cenarios5.mjs` via:

```bash
firebase emulators:exec --only auth,firestore,storage --project demo-handmade "node cenarios5.mjs"
```

- Projeto emulado: `demo-handmade` (projectId sintético, não o projeto de
  produção); hosts `127.0.0.1` (auth 19099, firestore 18080, storage 19199);
  Functions Emulator desligado.
- Regras: `firebase.json` aponta para `testes/firestore.rules` e
  `testes/storage.rules` (hashes verificados — ver Parte 4).
- Sem pre-seed de dados: cada vetor de criação envia um `batch` atômico único
  (terms + privacy + `users/{uid}`), exigência da regra, que projeta o estado
  **post-write** da mesma operação (existem `existsAfter`/`getAfter`).
- Controles positivos são probes brutos (sem `assertSucceeds`, cuja polaridade
  é invertida) — "PERMITIDO" significa que a operação legítima resolveu de
  fato; "NEGADO" significa PERMISSION_DENIED/`storage/unauthorized`, prova da
  regra.
- Estado de veredicto: `'erro'` (falha de harness) → cenário INCONCLUSIVO e
  script aborta com código 3.

#### 3. Resultados obtidos

Veredictos confirmados em **duas rodadas independentes** (normalização que
remove timestamps, logs do emulator e hashes; hashes normalizados convergem para
os mesmos veredictos):

| Cenário | Veredicto | Provas concretas |
|---|---|---|
| APP-S01 — acesso cross-user autenticado | **BLOQUEADO** | A lê perfil de B: NEGADO; A escreve no perfil de B: NEGADO; anônimo lê B: NEGADO; A lê seu próprio perfil: PERMITIDO |
| APP-S03 — conta sem e-mail verificado | **BLOQUEADO** | escrita com `emailVerified` divergente do token: NEGADO; mesma escrita com token compatível: PERMITIDO; leitura própria: PERMITIDO |

Os vetores foram verificados repetidamente, e o script só emite veredicto quando
os controles de polaridade se comportam como esperado (leitura alheia negada,
leitura própria permitida). Nenhum probe caiu em estado `'erro'`.

**Evidência primária:** `stride-trabalho/brutos/round1.txt` / `round2.txt`
(hash normalizado da rodada 1:
`2632a5067fed880b70189b2a23283bb70ee61606735861bea50ab42b9af633ba`).
**Saída oficial:** `stride-trabalho/testes/resultado-cenarios.json`
(`{"S01":"BLOQUEADO","S03":"BLOQUEADO","T01":"BLOQUEADO","T07":"BURLADO","T05":"BLOQUEADO"}`).

#### 4. Conclusão dos cenários

- **S01 — BLOQUEADO.** A identidade de um cliente autenticado não pode ser usada
  para acessar recursos de outro usuário: a leitura e a escrita cross-user são
  negadas pela regra, enquanto o acesso próprio é mantido. Não há evidência de
  spoofing de identidade no fluxo de leitura/escrita de `users/{uid}`.
- **S03 — BLOQUEADO.** O estado de verificação de e-mail do token é checado
  contra o dado do documento na escrita de registro: uma conta com
  `emailVerified` divergente do token tem a ação sensiva bloqueada, sem que isso
  impeça o fluxo legítimo (token compatível é aceito).

## Parte 2 - Conclusão do processo

### Cenasários testados

- APP-S01 — acesso cross-user autenticado: **BLOQUEADO**
- APP-S03 — conta sem e-mail verificado: **BLOQUEADO**

Cenários complementares do mesmo pacote de testes (mesma execução):

- APP-T01 — mass assignment de campo reservado: **BLOQUEADO** (controle legítimo
  aceito; role/status/subscriptionPlan/emailVerified/campo extra negados na
  criação e na atualização)
- APP-T07 — forja de `sellerActivatedAt` na criação: **BURLADO** (criação sem o
  campo aceita; reescrita negada; projeção própria aceita; projeção de usuário
  suspenso negada)
- APP-T05 — upload no Storage com path de outro usuário: **BLOQUEADO** (upload
  próprio aceito; 6 vetores — caminho alheio, repetição, privacy-exports, avatar,
  delete, anônimo — negados)

## Parte 3 - Limites

- Firebase Emulator Suite executado localmente com Java 21 instalado; nenhuma
  chamada ao projeto de desenvolvimento.
- Não foram criados cenários além do escopo aprovado (S01, S03 e os complementos
  T01/T05/T07 do mesmo script aprovado).
- Veredictos dependentes de emuladores; cenários que exigem o ambiente real de
  produção permanecem fora do escopo desta rodada.

## Parte 4 - Registro de execução

- Data: 2026-10-25
- Ambiente: Windows 11, Node v24.22.1, Firebase CLI 15.34.1, Java 21
- Projeto emulado: `demo-handmade` (projeto sintético de teste)
- Execução: `firebase emulators:exec --only auth,firestore,storage
  --project demo-handmade "node cenarios5.mjs"` (duas rodadas)
- Código de saída: 0, nenhum veredicto INCONCLUSIVO
- Alvo verificado por `firebase.json`: `firestore`/`storage` →
  `firestore.rules`/`storage.rules`; ports 19099/18080/19199 (oficiais)
- Hash do arquivo de regra testado:
  `d5b016c62e521b248d7a694c89c5a0f62c9b20e672a7b24422ed6b47953a25b6`
  (igual ao registrado em `stride-trabalho/ESTADO.md`; idêntico no commit
  `64cfb85` do repositório:
  `40fe5e8b40ad97769999967add2c421d873a17c238db97ab67423b739cdfd7f6`)

## Parte 5 - Referências

FIREBASE. Rules Unit Testing.
https://firebase.google.com/docs/rules/unit-testing. Acesso em: 25 out. 2026.

OWASP. STRIDE. https://owasp.org/www-community/OWASP_Stride. Acesso em: 25 out.
2026.

OWASP. MASVS v2.0. https://mas.owasp.org/MASVS/. Acesso em: 25 out. 2026.

## Parte 6 - Glossário

| Termo | Definição |
|---|---|
| **Spoofing** | Categoria STRIDE na qual um atacante finge ser outra entidade (usuário, serviço ou dispositivo) para obter acesso indevido. |
| **STRIDE** | Modelo de classificação de ameaças proposto pela Microsoft: Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege. |
| **Firebase Authentication** | Serviço de identidade do Firebase que emite tokens JWT assinados contendo UID e claims verificáveis pelo backend. |
| **Cloud Firestore Security Rules** | Linguagem declarativa que avalia cada operação de leitura/escrita contra predicados de identidade, propriedade e forma dos dados. |
| **hasOnly()** | Método de validação das Firestore Rules que restringe os campos do documento a uma allowlist explícita, bloqueando mass assignment. |
| **request.auth** | Objeto injetado pelo Firebase nas regras e Cloud Functions contendo o UID e claims do token JWT do chamador; não pode ser forjado pelo cliente. |
| **onCall** | Tipo de Cloud Function v2 invocável diretamente pelo SDK do cliente, que recebe `request.auth` automaticamente quando o chamador está autenticado. |
| **HMAC** | Hash-based Message Authentication Code; esquema criptográfico usado pelo Stripe para assinar webhooks, verificado via `constructEvent()` antes de qualquer mutação. |
| **DFD** | Diagrama de Fluxo de Dados (Data Flow Diagram); representação gráfica de processos, armazenamentos e fronteiras de confiança. |
| **Trust Boundary** | Fronteira de confiança no DFD que separa domínios com níveis de privilégio distintos (ex.: dispositivo do usuário vs. serviços Firebase). |
| **Emulador Firebase** | Suite local que replica Auth, Firestore e Storage em memória para testes sem impacto em ambientes remotos. |
| **Normalização de saída** | Processo de remoção de timestamps ISO e handles gRPC das saídas dos emuladores para garantir hashes SHA-256 determinísticos entre rodadas. |
