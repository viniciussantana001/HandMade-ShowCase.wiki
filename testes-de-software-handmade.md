# Testes de Software - HandMade

## 1. Identificação

| Campo | Valor |
| --- | --- |
| Projeto | HandMade - marketplace mobile para economia circular |
| Responsáveis pelos testes | Yago Smith da Silva; Vinicius Santana dos Santos; Nathan Costa Batista; Thomaz de Moraes Teixeira |
| Data de execução | 23/08/2026 |
| Versão avaliada | HandMade 1.0.0 (Development, build 1) |
| Artefato | `app-development-debug.apk` |
| Ambiente | Firebase `handmade-development` |
| Dispositivo | BlueStacks, Android 11, serial `127.0.0.1:5555`, resolução efetiva `1080x1920`, orientação portrait, densidade 234 |
| Escopo | Fluxos funcionais, interface, navegação e integração Auth/Firestore |

## 2. Objetivo

Verificar, em um dispositivo Android, se os principais fluxos disponíveis do HandMade carregam corretamente, permitem navegação compreensível e apresentam estados vazios ou de configuração de forma honesta. Foram incluídos somente cenários que puderam ser observados no aplicativo Development atual.

## 3. Ambiente de Teste

- APK confirmado no dispositivo `127.0.0.1:5555`, com captura em resolução efetiva `1080x1920` portrait.
- SHA-256 do APK: `37F2893B001F6BBB527026CB9CD4F81897FB35CB983F2C3D2044525AFBCDD3AD`.
- Pacote Android: `br.com.handmade.marketplace`.
- Sistema operacional do dispositivo: Android 11.
- Versão Android do aplicativo: `1.0.0`, código `1`.
- Projeto Firebase: `handmade-development`.
- A base Development estava sem anúncios públicos, portanto os casos de catálogo avaliam os estados vazios reais, sem dados fictícios.
- As imagens abaixo foram capturadas no BlueStacks e estão publicadas na pasta `images/` desta Wiki.

## 4. Resumo dos Resultados

| Código | Teste | Responsável | Tela/Módulo | Tipo | Prioridade | Status |
| --- | --- | --- | --- | --- | --- | --- |
| CT-001 | Inicialização e marca | Yago Smith da Silva | Inicialização/Home | UI | Alta | Aprovado |
| CT-002 | Hero e ações principais | Yago Smith da Silva | Home | Funcional/UI | Alta | Aprovado |
| CT-003 | Categorias e atalhos | Yago Smith da Silva | Home | Funcional/UI | Média | Aprovado |
| CT-004 | Estado vazio de Recentes | Yago Smith da Silva | Home | Funcional | Alta | Aprovado |
| CT-005 | Barra inferior e Vender | Yago Smith da Silva | Navegação | UI | Alta | Aprovado |
| CT-006 | Abertura de Buscar | Yago Smith da Silva | Buscar | Funcional | Alta | Aprovado |
| CT-007 | Filtro por categoria | Yago Smith da Silva | Buscar | Funcional | Alta | Aprovado |
| CT-008 | Busca por texto | Vinicius Santana dos Santos | Buscar | Funcional | Alta | Aprovado |
| CT-009 | Abertura do login | Vinicius Santana dos Santos | Autenticação | Funcional/UI | Alta | Aprovado |
| CT-010 | Entrada do cadastro | Vinicius Santana dos Santos | Cadastro | Funcional | Alta | Aprovado |
| CT-011 | Etapa 1 do cadastro | Vinicius Santana dos Santos | Cadastro | Funcional/UI | Alta | Aprovado |
| CT-012 | Validação de CPF e data | Vinicius Santana dos Santos | Cadastro | Validação | Alta | Aprovado |
| CT-013 | Seletor de estado | Vinicius Santana dos Santos | Cadastro | UI | Média | Aprovado |
| CT-014 | Etapa de contato | Nathan Costa Batista | Cadastro | Funcional/UI | Alta | Aprovado |
| CT-015 | Senha e consentimentos | Nathan Costa Batista | Cadastro | Segurança/Funcional | Alta | Aprovado |
| CT-016 | Perfil autenticado | Nathan Costa Batista | Eu | Integração | Alta | Aprovado |
| CT-017 | Acesso aos atalhos da conta | Nathan Costa Batista | Eu | Navegação | Média | Aprovado |
| CT-018 | Favoritos sem dados | Nathan Costa Batista | Favoritos | Funcional | Média | Aprovado |
| CT-019 | Central de ajuda | Nathan Costa Batista | Ajuda | Funcional/UI | Média | Aprovado |
| CT-020 | Expansão de FAQ | Thomaz de Moraes Teixeira | Ajuda | Funcional | Média | Aprovado |
| CT-021 | Como Funciona | Thomaz de Moraes Teixeira | Informativo | Funcional/UI | Média | Aprovado |
| CT-022 | Termos de Uso | Thomaz de Moraes Teixeira | Legal | Conteúdo/UI | Média | Aprovado |
| CT-023 | Política de Privacidade | Thomaz de Moraes Teixeira | Legal | Conteúdo/UI | Alta | Aprovado |
| CT-024 | Tema escuro | Thomaz de Moraes Teixeira | Perfil/Tema | UI | Média | Aprovado |
| CT-025 | Plano de negócio | Thomaz de Moraes Teixeira | Ferramentas do vendedor | Funcional/UI | Média | Aprovado |

## 5. Casos de Teste

### CT-001 - Inicialização e identidade visual

| Campo | Valor |
| --- | --- |
| Código do Teste | CT-001 |
| Nome do Teste | Inicialização do aplicativo e exibição da marca |
| Responsável | Yago Smith da Silva |
| Data do Teste | 23/08/2026 |
| Versão do Sistema | HandMade 1.0.0 (Development, build 1) |
| Módulo/Tela | Inicialização e Home |
| Tipo de Teste | Interface e smoke test |
| Prioridade | Alta |
| Objetivo do Teste | Confirmar que o APK inicia e apresenta a identidade visual HandMade sem tela branca ou desfoque global. |
| Explicação da Tela | A Home apresenta o logotipo, o nome HandMade, a proposta de economia circular e os primeiros atalhos do marketplace. |
| Pré-condições | APK instalado no BlueStacks; aplicativo encerrado antes do início. |
| Dados de Entrada | Nenhum. |
| Resultado Esperado | O aplicativo deve iniciar na Home, mostrar a marca com nitidez e permitir a leitura do conteúdo principal. |
| Resultado Obtido | A Home abriu corretamente, com logotipo, tipografia, hero e controles nítidos. |
| Status | Aprovado |
| Evidências | Imagem apresentada logo abaixo do caso de teste. |
| Observações | O APK instalado foi conferido por hash antes da captura. |

**Passos para Execução**

1. Encerrar o HandMade no dispositivo.
2. Abrir o aplicativo pelo launcher.
3. Aguardar a inicialização.
4. Conferir o logotipo, o título HandMade e o bloco principal da Home.

**Evidência**

![Home nítida](images/testes/home-sharp-final.png)

### CT-002 - Hero e ações principais da Home

| Campo | Valor |
| --- | --- |
| Código do Teste | CT-002 |
| Nome do Teste | Exibição do hero e das ações Explorar, Anunciar e Como funciona |
| Responsável | Yago Smith da Silva |
| Data do Teste | 23/08/2026 |
| Versão do Sistema | HandMade 1.0.0 (Development, build 1) |
| Módulo/Tela | Home - hero |
| Tipo de Teste | Funcional e interface |
| Prioridade | Alta |
| Objetivo do Teste | Verificar se a proposta de valor e os atalhos primários estão legíveis e posicionados para uso. |
| Explicação da Tela | O hero apresenta a etiqueta Economia Circular, a mensagem principal e os botões de exploração do marketplace e de publicação. |
| Pré-condições | Aplicativo aberto na Home. |
| Dados de Entrada | Toques em Explorar, Anunciar ou Como funciona. |
| Resultado Esperado | Os controles devem ser claramente identificáveis, ter área de toque adequada e encaminhar para seus respectivos fluxos. |
| Resultado Obtido | Os três atalhos foram exibidos com texto legível; Como funciona abriu a tela informativa correspondente. |
| Status | Aprovado |
| Evidências | Imagem apresentada logo abaixo do caso de teste. |
| Observações | A publicação efetiva de anúncios não foi considerada neste caso, pois o Storage Development não está inicializado. |

**Passos para Execução**

1. Abrir a Home.
2. Localizar a etiqueta Economia Circular e a mensagem principal.
3. Conferir os botões Explorar e Anunciar.
4. Acionar Como funciona.
5. Verificar a abertura da tela informativa.

**Evidência**

![Hero da Home](images/testes/home-sharp-final.png)

### CT-003 - Categorias e atalhos de intenção

| Campo | Valor |
| --- | --- |
| Código do Teste | CT-003 |
| Nome do Teste | Exibição das categorias e dos atalhos de intenção |
| Responsável | Yago Smith da Silva |
| Data do Teste | 23/08/2026 |
| Versão do Sistema | HandMade 1.0.0 (Development, build 1) |
| Módulo/Tela | Home - Categorias e O que você quer fazer hoje? |
| Tipo de Teste | Interface e navegação |
| Prioridade | Média |
| Objetivo do Teste | Verificar se as categorias e os atalhos de compra, venda e orientação aparecem sem sobreposição. |
| Explicação da Tela | A Home organiza Madeira, Pedras, Metais, Elétrico, Plástico, Vidro, Eletrônico, Construção e Outros em uma grade visual. |
| Pré-condições | Home carregada. |
| Dados de Entrada | Rolagem vertical e toque em uma categoria ou atalho. |
| Resultado Esperado | A grade deve manter espaçamento, rótulos e ícones legíveis em uma tela de celular. |
| Resultado Obtido | As categorias e os três cards de intenção foram exibidos em grade organizada, sem corte lateral. |
| Status | Aprovado |
| Evidências | Imagem apresentada logo abaixo do caso de teste. |
| Observações | Como não havia anúncios no ambiente, o caso concentra-se na estrutura visual e nos atalhos. |

**Passos para Execução**

1. Na Home, rolar até a seção Categorias.
2. Conferir os oito primeiros ícones e seus rótulos.
3. Rolar até O que você quer fazer hoje?.
4. Conferir os cards Quero vender meu material, Quero comprar material e Quero entender como funciona.

**Evidência**

![Categorias e cards](images/testes/activity-home-recentes-current.png)

### CT-004 - Estado vazio de Recentes

| Campo | Valor |
| --- | --- |
| Código do Teste | CT-004 |
| Nome do Teste | Exibição honesta do estado vazio de anúncios recentes |
| Responsável | Yago Smith da Silva |
| Data do Teste | 23/08/2026 |
| Versão do Sistema | HandMade 1.0.0 (Development, build 1) |
| Módulo/Tela | Home - Recentes |
| Tipo de Teste | Funcional e integração Firestore |
| Prioridade | Alta |
| Objetivo do Teste | Confirmar que a ausência de dados Development resulta em um estado vazio compreensível, e não em erro de permissão. |
| Explicação da Tela | A seção Recentes mostra os anúncios mais novos quando existem e uma mensagem orientativa quando a coleção está vazia. |
| Pré-condições | Projeto `handmade-development` sem anúncios públicos ativos. |
| Dados de Entrada | Rolagem até Recentes. |
| Resultado Esperado | A tela deve informar que ainda não há anúncio recente, sem mensagem de sessão expirada ou permissão negada. |
| Resultado Obtido | Foi exibido Nenhum anúncio recente com texto explicativo e sem erro de autorização. |
| Status | Aprovado |
| Evidências | Imagem apresentada logo abaixo do caso de teste. |
| Observações | O estado vazio corresponde aos dados reais do projeto Development. Nenhum anúncio fictício foi criado. |

**Passos para Execução**

1. Abrir a Home.
2. Rolar até a seção Recentes.
3. Conferir a mensagem e o ícone exibidos.
4. Verificar que não aparece erro de permissão.

**Evidência**

![Recentes - estado vazio](images/testes/activity-home-recentes-current.png)

### CT-005 - Barra inferior e controle Vender

| Campo | Valor |
| --- | --- |
| Código do Teste | CT-005 |
| Nome do Teste | Navegação inferior e posicionamento do controle Vender |
| Responsável | Yago Smith da Silva |
| Data do Teste | 23/08/2026 |
| Versão do Sistema | HandMade 1.0.0 (Development, build 1) |
| Módulo/Tela | Barra de navegação inferior |
| Tipo de Teste | Interface e acessibilidade |
| Prioridade | Alta |
| Objetivo do Teste | Confirmar que os cinco destinos estão alinhados e que o botão elevado Vender está inteiro, centralizado e utilizável. |
| Explicação da Tela | A barra inferior possui Início, Buscar, Vender, Mensagens e Eu; Vender recebe tratamento visual elevado. |
| Pré-condições | Home aberta em dispositivo Android. |
| Dados de Entrada | Toques nos cinco destinos. |
| Resultado Esperado | Todos os destinos devem ter rótulo, área de toque e alinhamento; o círculo Vender não deve ser cortado. |
| Resultado Obtido | Os cinco destinos foram exibidos; Vender permaneceu centralizado, elevado, completo e alinhado aos demais rótulos. |
| Status | Aprovado |
| Evidências | Imagem apresentada logo abaixo do caso de teste. |
| Observações | A execução acadêmica foi renovada integralmente em 1080x1920 portrait; as verificações anteriores em tamanhos menores permanecem apenas como contexto responsivo. |

**Passos para Execução**

1. Abrir a Home.
2. Conferir os cinco itens da barra inferior.
3. Verificar o círculo verde de Vender em relação ao centro da tela.
4. Tocar em Buscar e em Eu para confirmar que os destinos respondem.

**Evidência**

![Home com navegação inferior](images/testes/activity-home-current.png)

### CT-006 - Abertura de Buscar

| Campo | Valor |
| --- | --- |
| Código do Teste | CT-006 |
| Nome do Teste | Abertura pública da tela Buscar |
| Responsável | Yago Smith da Silva |
| Data do Teste | 23/08/2026 |
| Versão do Sistema | HandMade 1.0.0 (Development, build 1) |
| Módulo/Tela | Buscar |
| Tipo de Teste | Funcional e integração |
| Prioridade | Alta |
| Objetivo do Teste | Confirmar que um usuário anônimo consegue abrir o catálogo público no ambiente Development. |
| Explicação da Tela | Buscar apresenta campo de texto, filtros de categoria, contador e estado de resultados. |
| Pré-condições | Aplicativo aberto; nenhuma sessão obrigatória para consulta pública. |
| Dados de Entrada | Toque em Buscar na barra inferior. |
| Resultado Esperado | A tela deve carregar o campo de busca, filtros e um estado vazio normal quando não houver anúncios. |
| Resultado Obtido | Buscar abriu com 0 carregados, filtros visíveis e mensagem Nenhum anúncio por aqui. |
| Status | Aprovado |
| Evidências | Imagem apresentada logo abaixo do caso de teste. |
| Observações | A consulta pública Firestore retornou HTTP 200 no Development. |

**Passos para Execução**

1. Abrir o aplicativo.
2. Tocar em Buscar.
3. Aguardar o carregamento.
4. Conferir o campo, os filtros e o estado vazio.

**Evidência**

![Buscar - estado inicial](images/testes/activity-search-current.png)

### CT-007 - Filtro por categoria

| Campo | Valor |
| --- | --- |
| Código do Teste | CT-007 |
| Nome do Teste | Aplicação do filtro Madeira |
| Responsável | Yago Smith da Silva |
| Data do Teste | 23/08/2026 |
| Versão do Sistema | HandMade 1.0.0 (Development, build 1) |
| Módulo/Tela | Buscar - filtros |
| Tipo de Teste | Funcional |
| Prioridade | Alta |
| Objetivo do Teste | Verificar que a seleção de categoria altera o estado de busca sem gerar falha de permissão. |
| Explicação da Tela | Os filtros são apresentados como chips horizontais, com destaque visual para o filtro ativo. |
| Pré-condições | Tela Buscar aberta. |
| Dados de Entrada | Toque no chip Madeira. |
| Resultado Esperado | Madeira deve ficar selecionado e a consulta deve retornar resultados ou um estado vazio específico para o filtro. |
| Resultado Obtido | Madeira ficou destacado, o contador permaneceu em 0 e a tela exibiu Nenhum resultado, sem erro técnico. |
| Status | Aprovado |
| Evidências | Imagem apresentada logo abaixo do caso de teste. |
| Observações | O resultado vazio é esperado porque o catálogo Development ainda não possui registros. |

**Passos para Execução**

1. Abrir Buscar.
2. Tocar no filtro Madeira.
3. Conferir o destaque do chip.
4. Verificar o contador e a mensagem exibida.

**Evidência**

![Buscar - filtro Madeira](images/testes/activity-search-category-current.png)

### CT-008 - Busca por texto

| Campo | Valor |
| --- | --- |
| Código do Teste | CT-008 |
| Nome do Teste | Busca textual por madeira |
| Responsável | Vinicius Santana dos Santos |
| Data do Teste | 23/08/2026 |
| Versão do Sistema | HandMade 1.0.0 (Development, build 1) |
| Módulo/Tela | Buscar - campo textual |
| Tipo de Teste | Funcional e integração |
| Prioridade | Alta |
| Objetivo do Teste | Confirmar que o texto digitado é refletido na consulta e que o vazio é diferenciado de falha de infraestrutura. |
| Explicação da Tela | O campo permite procurar material, cidade ou palavra-chave e apresenta sugestões quando não há resultado. |
| Pré-condições | Buscar aberta; filtro Madeira selecionado. |
| Dados de Entrada | Texto `madeira`. |
| Resultado Esperado | O campo deve mostrar o termo e a tela deve informar que não há resultado para a consulta, caso a base esteja vazia. |
| Resultado Obtido | O termo madeira apareceu no campo, o contador mostrou 0 resultados e a mensagem sugeriu novas buscas. |
| Status | Aprovado |
| Evidências | Imagem apresentada logo abaixo do caso de teste. |
| Observações | O teste valida o comportamento da consulta Firestore bounded fallback, sem uso de chave Algolia no cliente. |

**Passos para Execução**

1. Tocar no campo de busca.
2. Digitar `madeira`.
3. Confirmar a consulta pelo teclado.
4. Conferir o termo, o contador e o estado de resultado.

**Evidência**

![Buscar - consulta textual](images/testes/activity-search-query-current.png)

### CT-009 - Abertura do login

| Campo | Valor |
| --- | --- |
| Código do Teste | CT-009 |
| Nome do Teste | Exibição da tela Entrar |
| Responsável | Vinicius Santana dos Santos |
| Data do Teste | 23/08/2026 |
| Versão do Sistema | HandMade 1.0.0 (Development, build 1) |
| Módulo/Tela | Autenticação - Entrar |
| Tipo de Teste | Funcional e interface |
| Prioridade | Alta |
| Objetivo do Teste | Confirmar que a tela de autenticação apresenta Google, e-mail, senha, recuperação e criação de conta. |
| Explicação da Tela | A tela Entrar concentra os provedores de autenticação e informa que a senha é gerenciada pelo Firebase Authentication. |
| Pré-condições | Rota de autenticação acessível pelo aplicativo. |
| Dados de Entrada | Nenhum; apenas abertura da tela. |
| Resultado Esperado | O formulário deve ser legível, conter os controles principais e não exibir credenciais ou dados de outro usuário. |
| Resultado Obtido | A tela abriu com Continuar com Google, campos de e-mail/senha, Esqueci minha senha e Criar conta grátis. |
| Status | Aprovado |
| Evidências | Imagem apresentada logo abaixo do caso de teste. |
| Observações | O fluxo Google completo não foi aprovado nesta atividade porque o Play Services do BlueStacks exige atualização. |

**Passos para Execução**

1. Acessar Entrar pelo fluxo protegido.
2. Conferir o título e o logotipo.
3. Conferir Google, e-mail, senha e recuperação.
4. Conferir a opção Criar conta grátis.

**Evidência**

![Tela de login](images/testes/device-final-login-bottom.png)

### CT-010 - Entrada do cadastro

| Campo | Valor |
| --- | --- |
| Código do Teste | CT-010 |
| Nome do Teste | Seleção do tipo de conta no cadastro |
| Responsável | Vinicius Santana dos Santos |
| Data do Teste | 23/08/2026 |
| Versão do Sistema | HandMade 1.0.0 (Development, build 1) |
| Módulo/Tela | Cadastro - escolha de perfil |
| Tipo de Teste | Funcional/UI |
| Prioridade | Alta |
| Objetivo do Teste | Confirmar que novos cadastros não são desabilitados apenas porque Functions e Storage estão indisponíveis. |
| Explicação da Tela | A primeira tela oferece Pessoa Física e Empresa, com descrições e exemplos de uso. |
| Pré-condições | Tela Entrar aberta. |
| Dados de Entrada | Toque em Criar conta grátis e depois em Pessoa Física. |
| Resultado Esperado | O cadastro deve abrir normalmente e permitir iniciar as etapas obrigatórias. |
| Resultado Obtido | A tela Criar Conta foi exibida com as duas modalidades; Pessoa Física abriu a Etapa 1 de 3. |
| Status | Aprovado |
| Evidências | Imagem apresentada logo abaixo do caso de teste. |
| Observações | Nenhuma tela de cadastro temporariamente indisponível foi apresentada. |

**Passos para Execução**

1. Na tela Entrar, tocar em Criar conta grátis.
2. Conferir as opções Pessoa Física e Empresa.
3. Selecionar Pessoa Física.
4. Verificar a abertura da primeira etapa.

**Evidência**

![Entrada do cadastro](images/testes/device-final-register-entry.png)

### CT-011 - Etapa 1 do cadastro

| Campo | Valor |
| --- | --- |
| Código do Teste | CT-011 |
| Nome do Teste | Preenchimento dos dados de identidade |
| Responsável | Vinicius Santana dos Santos |
| Data do Teste | 23/08/2026 |
| Versão do Sistema | HandMade 1.0.0 (Development, build 1) |
| Módulo/Tela | Cadastro - Etapa 1 de 3 |
| Tipo de Teste | Funcional e interface |
| Prioridade | Alta |
| Objetivo do Teste | Verificar a exibição dos campos de nome, CPF e data de nascimento, incluindo máscaras e indicador de validação. |
| Explicação da Tela | A primeira etapa coleta a identidade mínima da pessoa física e informa a exigência de maioridade. |
| Pré-condições | Tipo Pessoa Física selecionado. |
| Dados de Entrada | Nome sintético de Development, CPF de teste válido e data 01/01/1990. |
| Resultado Esperado | Campos devem aceitar os formatos esperados, mostrar feedback visual e liberar Continuar quando válidos. |
| Resultado Obtido | Nome, CPF mascarado e data mascarada foram exibidos com indicadores verdes de validação. |
| Status | Aprovado |
| Evidências | Imagem apresentada logo abaixo do caso de teste. |
| Observações | Os dados apresentados na evidência são sintéticos e não devem ser reutilizados em ambiente real. |

**Passos para Execução**

1. Selecionar Pessoa Física.
2. Informar nome sintético de Development.
3. Informar CPF de teste.
4. Informar data de nascimento válida.
5. Conferir máscaras, validações e o botão Continuar.

**Evidência**

![Cadastro - Etapa 1](images/testes/device-final-register-step1.png)

### CT-012 - Validação de CPF e data

| Campo | Valor |
| --- | --- |
| Código do Teste | CT-012 |
| Nome do Teste | Bloqueio de CPF e data de nascimento inválidos |
| Responsável | Vinicius Santana dos Santos |
| Data do Teste | 23/08/2026 |
| Versão do Sistema | HandMade 1.0.0 (Development, build 1) |
| Módulo/Tela | Cadastro - validação da Etapa 1 |
| Tipo de Teste | Validação |
| Prioridade | Alta |
| Objetivo do Teste | Confirmar que o formulário não aceita CPF inválido nem data impossível. |
| Explicação da Tela | O formulário apresenta mensagem contextual abaixo do campo que não atende a regra. |
| Pré-condições | Etapa 1 aberta. |
| Dados de Entrada | CPF incompleto/inválido e data com mês fora do intervalo. |
| Resultado Esperado | O sistema deve marcar os campos em vermelho, explicar o erro e impedir o avanço. |
| Resultado Obtido | Foram exibidas as mensagens CPF inválido. Verifique os números. e O mês deve estar entre 01 e 12. |
| Status | Aprovado |
| Evidências | Imagem apresentada logo abaixo do caso de teste. |
| Observações | O caso aprova a rejeição controlada da entrada inválida, não o envio de um cadastro inválido. |

**Passos para Execução**

1. Abrir a Etapa 1.
2. Informar um CPF incompleto.
3. Informar uma data com mês inválido.
4. Tocar fora dos campos ou tentar continuar.
5. Conferir as mensagens e a borda vermelha.

**Evidência**

![Erros de validação do cadastro](images/testes/device-final-register-step2.png)

### CT-013 - Seletor de estado

| Campo | Valor |
| --- | --- |
| Código do Teste | CT-013 |
| Nome do Teste | Abertura e seleção do estado brasileiro |
| Responsável | Vinicius Santana dos Santos |
| Data do Teste | 23/08/2026 |
| Versão do Sistema | HandMade 1.0.0 (Development, build 1) |
| Módulo/Tela | Cadastro - seletor de Estado |
| Tipo de Teste | Interface e navegação |
| Prioridade | Média |
| Objetivo do Teste | Verificar que o campo Estado abre uma seleção clara e rolável. |
| Explicação da Tela | O seletor aparece como uma folha inferior com lista de siglas dos estados. |
| Pré-condições | Etapa de contato do cadastro aberta. |
| Dados de Entrada | Toque no campo Estado. |
| Resultado Esperado | A folha deve abrir sobre a tela, mostrar estados brasileiros e permitir escolher uma opção. |
| Resultado Obtido | A folha Selecione seu estado abriu e apresentou a lista AC, AL, AP, AM, BA e demais opções. |
| Status | Aprovado |
| Evidências | Imagem apresentada logo abaixo do caso de teste. |
| Observações | A captura mostra o componente aberto, antes da seleção final. |

**Passos para Execução**

1. Avançar até a etapa Como entrar em contato?.
2. Tocar no campo Estado.
3. Conferir o título da folha inferior.
4. Rolar a lista e selecionar um estado.

**Evidência**

![Seletor de estado](images/testes/device-final-register-step2-valid.png)

### CT-014 - Etapa de contato

| Campo | Valor |
| --- | --- |
| Código do Teste | CT-014 |
| Nome do Teste | Preenchimento de telefone, cidade e estado |
| Responsável | Nathan Costa Batista |
| Data do Teste | 23/08/2026 |
| Versão do Sistema | HandMade 1.0.0 (Development, build 1) |
| Módulo/Tela | Cadastro - Etapa 2 de 3 |
| Tipo de Teste | Funcional e interface |
| Prioridade | Alta |
| Objetivo do Teste | Confirmar que os dados de contato possuem rótulo, máscara e feedback de preenchimento. |
| Explicação da Tela | A segunda etapa coleta telefone com DDD, cidade e UF para o perfil HandMade. |
| Pré-condições | Etapa 1 preenchida com dados válidos. |
| Dados de Entrada | Telefone sintético `(11) 98888-0000`, cidade Campo Grande e estado MS. |
| Resultado Esperado | Os campos devem aceitar os valores, aplicar máscara no telefone e liberar a próxima etapa. |
| Resultado Obtido | Telefone, cidade e estado apareceram preenchidos, com máscara e indicadores verdes. |
| Status | Aprovado |
| Evidências | Imagem apresentada logo abaixo do caso de teste. |
| Observações | Dados usados apenas para demonstração Development. |

**Passos para Execução**

1. Na Etapa 2, informar telefone com DDD.
2. Informar a cidade.
3. Abrir o seletor e escolher MS.
4. Conferir os indicadores de validação.

**Evidência**

![Cadastro - contato](images/testes/device-final-register-submit.png)

### CT-015 - Senha e consentimentos

| Campo | Valor |
| --- | --- |
| Código do Teste | CT-015 |
| Nome do Teste | Exibição das regras de senha e dos consentimentos obrigatórios |
| Responsável | Nathan Costa Batista |
| Data do Teste | 23/08/2026 |
| Versão do Sistema | HandMade 1.0.0 (Development, build 1) |
| Módulo/Tela | Cadastro - senha e consentimentos |
| Tipo de Teste | Segurança e funcional |
| Prioridade | Alta |
| Objetivo do Teste | Verificar que a etapa final separa senha, confirmação, Termos, Privacidade e marketing. |
| Explicação da Tela | A tela informa os requisitos da senha e apresenta caixas independentes para os consentimentos. |
| Pré-condições | Etapas anteriores preenchidas. |
| Dados de Entrada | Senha de Development, confirmação igual e marcação dos consentimentos obrigatórios. |
| Resultado Esperado | A senha deve permanecer protegida e os consentimentos obrigatórios devem ser distinguíveis do marketing opcional. |
| Resultado Obtido | Senha e confirmação permaneceram mascaradas; a força Muito forte, as quatro regras atendidas e as três caixas independentes foram exibidas com clareza. |
| Status | Aprovado |
| Evidências | Imagem apresentada logo abaixo do caso de teste. |
| Observações | O teste não registra nem publica a senha usada. |

**Passos para Execução**

1. Avançar para a terceira etapa.
2. Conferir os indicadores de força e regras da senha.
3. Conferir o campo Confirmar senha.
4. Conferir as caixas de Termos de Uso, Política de Privacidade e novidades por e-mail.

**Evidência**

![Cadastro - consentimentos](images/testes/device-final-register-consents.png)

### CT-016 - Perfil autenticado

| Campo | Valor |
| --- | --- |
| Código do Teste | CT-016 |
| Nome do Teste | Abertura da área Eu com sessão válida |
| Responsável | Nathan Costa Batista |
| Data do Teste | 23/08/2026 |
| Versão do Sistema | HandMade 1.0.0 (Development, build 1) |
| Módulo/Tela | Eu - Meu perfil |
| Tipo de Teste | Integração Auth/Firestore |
| Prioridade | Alta |
| Objetivo do Teste | Confirmar que uma sessão Firebase válida abre o perfil HandMade em vez de mostrar sessão expirada. |
| Explicação da Tela | Meu perfil concentra identidade, verificação do e-mail, dados da conta e ações do usuário. |
| Pré-condições | Usuário Development autenticado e com perfil completo. |
| Dados de Entrada | Toque em Eu. |
| Resultado Esperado | A tela deve carregar o perfil e os atalhos da conta. |
| Resultado Obtido | Meu perfil abriu com os atalhos Meus anúncios, Compras e vendas, Minhas conversas, Meus favoritos e Notificações. |
| Status | Aprovado |
| Evidências | Imagem apresentada logo abaixo do caso de teste. |
| Observações | A área superior do perfil foi redigida na evidência para ocultar identificadores pessoais, preservando os atalhos necessários para comprovar o caso. |

**Passos para Execução**

1. Abrir o aplicativo com a sessão Development ativa.
2. Tocar em Eu.
3. Conferir o título Meu perfil.
4. Conferir os dados e atalhos apresentados.

**Evidência**

![Perfil e atalhos da conta](images/testes/activity-profile-account-links-current.png)

### CT-017 - Atalhos da conta

| Campo | Valor |
| --- | --- |
| Código do Teste | CT-017 |
| Nome do Teste | Navegação pelos atalhos do perfil |
| Responsável | Nathan Costa Batista |
| Data do Teste | 23/08/2026 |
| Versão do Sistema | HandMade 1.0.0 (Development, build 1) |
| Módulo/Tela | Eu - Minha conta |
| Tipo de Teste | Navegação |
| Prioridade | Média |
| Objetivo do Teste | Verificar que os atalhos de conta ficam organizados e podem ser acionados individualmente. |
| Explicação da Tela | A seção Minha conta lista recursos de anúncios, compras, conversas, favoritos e notificações. |
| Pré-condições | Perfil autenticado aberto. |
| Dados de Entrada | Toques nos atalhos visíveis. |
| Resultado Esperado | Cada item deve possuir rótulo, ícone e indicação de navegação. |
| Resultado Obtido | Os itens foram exibidos com ícones, rótulos e setas, sem sobreposição ou corte. |
| Status | Aprovado |
| Evidências | Imagem apresentada logo abaixo do caso de teste. |
| Observações | Recursos dependentes de dados ou serviços adicionais não foram classificados como aprovados apenas por aparecerem na lista. |

**Passos para Execução**

1. Abrir Eu.
2. Rolar até Minha conta.
3. Conferir os cinco atalhos.
4. Tocar em Favoritos para validar a abertura da tela correspondente.

**Evidência**

![Atalhos de conta](images/testes/activity-profile-account-links-current.png)

### CT-018 - Favoritos sem dados

| Campo | Valor |
| --- | --- |
| Código do Teste | CT-018 |
| Nome do Teste | Estado vazio de Favoritos |
| Responsável | Nathan Costa Batista |
| Data do Teste | 23/08/2026 |
| Versão do Sistema | HandMade 1.0.0 (Development, build 1) |
| Módulo/Tela | Favoritos |
| Tipo de Teste | Funcional/UI |
| Prioridade | Média |
| Objetivo do Teste | Confirmar que uma conta sem favoritos recebe orientação para explorar anúncios. |
| Explicação da Tela | A tela usa ícone de coração, mensagem de vazio e o botão Explorar anúncios. |
| Pré-condições | Usuário autenticado; nenhum favorito salvo. |
| Dados de Entrada | Acesso a Favoritos pelo perfil. |
| Resultado Esperado | Deve aparecer um estado vazio compreensível e um caminho de retorno ao catálogo. |
| Resultado Obtido | Foi exibido Nenhum favorito e o botão Explorar anúncios. |
| Status | Aprovado |
| Evidências | Imagem apresentada logo abaixo do caso de teste. |
| Observações | Nenhum favorito artificial foi criado para produzir a evidência. |

**Passos para Execução**

1. Abrir Eu.
2. Tocar em Meus favoritos.
3. Conferir a mensagem de vazio.
4. Conferir o botão Explorar anúncios.

**Evidência**

![Favoritos - estado vazio](images/testes/activity-favorites-current.png)

### CT-019 - Central de ajuda

| Campo | Valor |
| --- | --- |
| Código do Teste | CT-019 |
| Nome do Teste | Abertura da Central de Ajuda |
| Responsável | Nathan Costa Batista |
| Data do Teste | 23/08/2026 |
| Versão do Sistema | HandMade 1.0.0 (Development, build 1) |
| Módulo/Tela | Central de Ajuda |
| Tipo de Teste | Funcional/UI |
| Prioridade | Média |
| Objetivo do Teste | Confirmar que a ajuda apresenta busca e perguntas frequentes em uma lista rolável. |
| Explicação da Tela | A Central de Ajuda possui campo O que você precisa saber? e perguntas sobre anúncios, compras, pagamentos, chat e entrega. |
| Pré-condições | Usuário autenticado ou acesso pelo fluxo disponível. |
| Dados de Entrada | Toque em Central de ajuda. |
| Resultado Esperado | A tela deve abrir com título, campo de busca e FAQ legível. |
| Resultado Obtido | A Central de Ajuda abriu com campo de busca e seis perguntas visíveis. |
| Status | Aprovado |
| Evidências | Imagem apresentada logo abaixo do caso de teste. |
| Observações | O teste avalia a navegação e a apresentação do conteúdo, sem presumir entrega de suporte externo. |

**Passos para Execução**

1. Abrir Eu.
2. Acessar Central de ajuda.
3. Conferir o campo de busca.
4. Conferir as perguntas frequentes.

**Evidência**

![Central de Ajuda](images/testes/activity-help-current.png)

### CT-020 - Expansão de FAQ

| Campo | Valor |
| --- | --- |
| Código do Teste | CT-020 |
| Nome do Teste | Expansão de uma pergunta frequente |
| Responsável | Thomaz de Moraes Teixeira |
| Data do Teste | 23/08/2026 |
| Versão do Sistema | HandMade 1.0.0 (Development, build 1) |
| Módulo/Tela | Central de Ajuda - FAQ |
| Tipo de Teste | Interação/UI |
| Prioridade | Média |
| Objetivo do Teste | Verificar que uma pergunta pode ser expandida e recolhida sem perder o contexto da lista. |
| Explicação da Tela | Cada pergunta possui uma seta que alterna a resposta inline. |
| Pré-condições | Central de Ajuda aberta. |
| Dados de Entrada | Toque em Como publicar um anúncio?. |
| Resultado Esperado | A resposta deve aparecer abaixo da pergunta e a seta deve mudar de estado. |
| Resultado Obtido | A resposta foi expandida com instruções sobre Vender, fotos e preenchimento das informações. |
| Status | Aprovado |
| Evidências | Imagem apresentada logo abaixo do caso de teste. |
| Observações | A resposta orienta corretamente sem simular uma publicação indisponível. |

**Passos para Execução**

1. Abrir a Central de Ajuda.
2. Tocar em Como publicar um anúncio?.
3. Ler a resposta aberta.
4. Tocar novamente para recolher a resposta.

**Evidência**

![FAQ expandida](images/testes/activity-help-expanded-current.png)

### CT-021 - Como Funciona

| Campo | Valor |
| --- | --- |
| Código do Teste | CT-021 |
| Nome do Teste | Abertura da explicação de funcionamento do marketplace |
| Responsável | Thomaz de Moraes Teixeira |
| Data do Teste | 23/08/2026 |
| Versão do Sistema | HandMade 1.0.0 (Development, build 1) |
| Módulo/Tela | Como Funciona |
| Tipo de Teste | Funcional/UI |
| Prioridade | Média |
| Objetivo do Teste | Confirmar que a tela explica proteção, venda e acompanhamento da compra. |
| Explicação da Tela | A tela apresenta o bloco Pagamento pelo Aplicativo e as etapas para quem vende. |
| Pré-condições | Home aberta ou atalho Como funciona disponível. |
| Dados de Entrada | Toque em Como funciona. |
| Resultado Esperado | A tela deve carregar título, explicação de pagamento e etapas numeradas. |
| Resultado Obtido | A tela abriu com Pagamento pelo Aplicativo, Para quem Vende e as etapas numeradas com ícones. |
| Status | Aprovado |
| Evidências | Imagem apresentada logo abaixo do caso de teste. |
| Observações | O conteúdo deixa claro o papel do provedor de pagamento sem executar uma transação real. |

**Passos para Execução**

1. Na Home, tocar em Como funciona.
2. Conferir o título da tela.
3. Conferir o bloco Pagamento pelo Aplicativo.
4. Rolar até Para quem Vende e conferir as etapas.

**Evidência**

![Como Funciona](images/testes/activity-how-it-works-current.png)

### CT-022 - Termos de Uso

| Campo | Valor |
| --- | --- |
| Código do Teste | CT-022 |
| Nome do Teste | Abertura e leitura inicial dos Termos de Uso |
| Responsável | Thomaz de Moraes Teixeira |
| Data do Teste | 23/08/2026 |
| Versão do Sistema | HandMade 1.0.0 (Development, build 1) |
| Módulo/Tela | Termos de Uso |
| Tipo de Teste | Conteúdo e interface |
| Prioridade | Média |
| Objetivo do Teste | Confirmar que os termos estão acessíveis e identificados com versão e data de atualização. |
| Explicação da Tela | O documento possui cabeçalho, sumário e seções numeradas para navegação. |
| Pré-condições | Perfil aberto ou link de Termos disponível. |
| Dados de Entrada | Toque em Termos de Uso. |
| Resultado Esperado | A tela deve mostrar o título, a versão do documento e o sumário. |
| Resultado Obtido | Termos de Uso da HandMade, versão 2.0, foi exibido com sumário numerado. |
| Status | Aprovado |
| Evidências | Imagem apresentada logo abaixo do caso de teste. |
| Observações | O caso valida acessibilidade do documento, não substitui revisão jurídica. |

**Passos para Execução**

1. Abrir o perfil.
2. Acessar Termos de Uso.
3. Conferir o título e a versão.
4. Rolar o sumário e verificar as seções.

**Evidência**

![Termos de Uso](images/testes/activity-terms-current.png)

### CT-023 - Política de Privacidade

| Campo | Valor |
| --- | --- |
| Código do Teste | CT-023 |
| Nome do Teste | Abertura da Política de Privacidade |
| Responsável | Thomaz de Moraes Teixeira |
| Data do Teste | 23/08/2026 |
| Versão do Sistema | HandMade 1.0.0 (Development, build 1) |
| Módulo/Tela | Política de Privacidade |
| Tipo de Teste | Conteúdo e interface |
| Prioridade | Alta |
| Objetivo do Teste | Confirmar que o usuário consegue consultar informações sobre tratamento de dados e direitos LGPD. |
| Explicação da Tela | O documento apresenta versão, data e sumário com tratamento, bases legais, compartilhamento e direitos. |
| Pré-condições | Perfil aberto ou link de política disponível. |
| Dados de Entrada | Toque em Política de Privacidade. |
| Resultado Esperado | O documento deve abrir sem erro e apresentar o sumário. |
| Resultado Obtido | Política de Privacidade da HandMade, versão 2.0, foi carregada com seções de dados e direitos. |
| Status | Aprovado |
| Evidências | Imagem apresentada logo abaixo do caso de teste. |
| Observações | A tela não exibe dados privados de outros usuários. |

**Passos para Execução**

1. Abrir o perfil.
2. Acessar Política de Privacidade.
3. Conferir título, versão e data.
4. Conferir seções sobre direitos do titular.

**Evidência**

![Política de Privacidade](images/testes/activity-privacy-current.png)

### CT-024 - Tema escuro

| Campo | Valor |
| --- | --- |
| Código do Teste | CT-024 |
| Nome do Teste | Renderização do tema escuro e persistência visual |
| Responsável | Thomaz de Moraes Teixeira |
| Data do Teste | 23/08/2026 |
| Versão do Sistema | HandMade 1.0.0 (Development, build 1) |
| Módulo/Tela | Eu - Aparência |
| Tipo de Teste | Interface e usabilidade |
| Prioridade | Média |
| Objetivo do Teste | Verificar que o modo escuro pode ser usado sem perda de contraste nos controles principais. |
| Explicação da Tela | O perfil possui a opção Modo escuro e a interface aplica a paleta escura ao header, cards e navegação. |
| Pré-condições | Perfil autenticado aberto. |
| Dados de Entrada | Opção Modo escuro habilitada. |
| Resultado Esperado | A chave deve indicar o estado ativo e textos, ícones e separadores devem permanecer legíveis. |
| Resultado Obtido | Modo escuro apareceu ativo; perfil, atalhos e barra inferior permaneceram legíveis e alinhados. |
| Status | Aprovado |
| Evidências | Imagem apresentada logo abaixo do caso de teste. |
| Observações | A evidência e as telas principais desta execução foram conferidas no tema escuro, sem perda de contraste. |

**Passos para Execução**

1. Abrir Eu.
2. Rolar até Aparência.
3. Ativar ou confirmar Modo escuro.
4. Conferir contraste, textos e barra inferior.

**Evidência**

![Perfil em tema escuro](images/testes/activity-profile-links-current.png)

### CT-025 - Plano de negócio

| Campo | Valor |
| --- | --- |
| Código do Teste | CT-025 |
| Nome do Teste | Abertura da ferramenta de planejamento do vendedor |
| Responsável | Thomaz de Moraes Teixeira |
| Data do Teste | 23/08/2026 |
| Versão do Sistema | HandMade 1.0.0 (Development, build 1) |
| Módulo/Tela | Plano de negócio |
| Tipo de Teste | Funcional/UI |
| Prioridade | Média |
| Objetivo do Teste | Confirmar que a ferramenta informativa abre e apresenta campos para simulação local sem prometer lucro ou pagamento. |
| Explicação da Tela | A tela apresenta vendas esperadas, preço médio e aviso de que os números são orientativos. |
| Pré-condições | Usuário autenticado; perfil com acesso aos atalhos de vendedor. |
| Dados de Entrada | Toque em Plano de negócio. |
| Resultado Esperado | A tela deve abrir com explicação, aviso de limitação e campos numéricos. |
| Resultado Obtido | Planejamento do negócio abriu com os blocos Veja o mês antes de vender, aviso de limitação e campo Vendas esperadas no mês. |
| Status | Aprovado |
| Evidências | Imagem apresentada logo abaixo do caso de teste. |
| Observações | Nenhuma previsão de lucro, pagamento ou resultado comercial foi considerada como garantia. |

**Passos para Execução**

1. Abrir Eu.
2. Rolar até Vender na HandMade.
3. Tocar em Plano de negócio.
4. Conferir a explicação, o aviso e os primeiros campos.

**Evidência**

![Plano de negócio](images/testes/activity-tax-guidance-current.png)


## 6. Conclusão

Foram executados **25 casos de teste**, com **25 Aprovados** e **0 Reprovados** dentro do escopo demonstrável no Development atual. Os resultados confirmam que a inicialização, a Home, a busca pública com estado vazio, as etapas disponíveis do cadastro, a sessão autenticada, o perfil, a ajuda, os documentos legais, o tema e a navegação apresentam comportamento coerente no BlueStacks em `1080x1920` portrait.

Isso não significa que o produto esteja sem pendências. Publicação real de anúncios e fotos depende da ativação do Storage e do backend de publicação; a busca server-side depende da futura ativação de Functions/Blaze; Google Sign-In completo depende de um dispositivo com Play Services compatível; notificações, conversas, pedidos e pagamentos não foram classificados como aprovados quando o ambiente não forneceu seus serviços reais. Esses fluxos foram deliberadamente excluídos para que a atividade permanecesse fiel ao comportamento observado.
