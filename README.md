# Keycloak do Workspace

Keycloak 26.8.4 do Workspace, reproduzível localmente com Docker, com o realm `workspace` versionado e as
extensões (SPIs) do Workspace:

| Extensão | SPI | O que faz |
|---|---|---|
| `workspace-audit` | Event Listener | Log JSON de auditoria (login, falhas, ações administrativas) **sem dados pessoais** ([ADR-0002](doc/adr/0002-auditoria-eventos-sem-dados-pessoais.md)) |
| `workspace` | Theme (login) | Telas de login em Bootstrap 5, responsivas, com a identidade do Workspace (logo CFO e paleta céu/pervinca/água) e PT-BR por padrão ([ADR-0003](doc/adr/0003-tema-login-bootstrap.md)) |
| `legacy-username-password-form` | Authenticator | Login com migração sob demanda do Legado: usuário que só existe no Legado e acerta a senha é criado no Keycloak com os dados e a senha ([ADR-0006](doc/adr/0006-migracao-sob-demanda-do-legado.md)) |
| `legacy-reset-choose-user` | Authenticator | "Esqueci minha senha" para quem só existe no Legado: cria o usuário sem senha e segue o reset padrão por e-mail (resposta idêntica para qualquer entrada) |
| `legacy-migration-completion` | Event Listener | Avisa o Legado quando a senha é definida por reset ou atualização (`RESET_PASSWORD`, `UPDATE_PASSWORD`, `UPDATE_CREDENTIAL`); a marcação do login migrado é feita pelo próprio fluxo, logo após o commit |

Os logs vão para o **Graylog** com fallback local da auditoria ([ADR-0004](doc/adr/0004-logs-graylog-com-fallback.md)) e o código é
analisado no **SonarQube** (projeto `keycloak`).

Documentação: [resumo da especificação](doc/summary.md) · [ADRs](doc/adr/) · [referência](doc/reference.md).

Sumário: [Requisitos](#requisitos-da-máquina) · [Como usar](#como-usar) · [Migração do Legado](#migração-dos-usuários-do-legado) · [Graylog](#graylog) · [Tema](#tema-de-login) · [Novo SPI](#como-criar-um-novo-spi) · [Pendências](#pendências) · [Grafana](#grafana)

## Destaques técnicos

- [Migração sob demanda](src/main/java/com/workspace/keycloak/legacy/LegacyMigrationService.java): leva os usuários do
  Legado no primeiro login, sem reset em massa nem cópia de hashes. Custo: o Legado fica de pé até a última migração.
- [Auditoria por allowlist](src/main/java/com/workspace/keycloak/audit/AuditEventMapper.java): só os campos de uma lista
  permitida são registrados, e campo novo do Keycloak fica de fora por padrão. Custo: sem IP na investigação.
- [Fallback de log](src/main/java/com/workspace/keycloak/audit/gelf/GraylogAuditSink.java): Graylog lento ou fora do ar
  não atrasa o login, e o registro vai para arquivo. Custo: a fila em memória se perde em queda abrupta.
- [Fluxos de autenticação como código](provisioning/provision.sh): corrige realm já existente e troca o fluxo só depois
  de conferir a estrutura. Custo: o que é reconciliado fica descrito também no JSON do realm.
- [Login com Google](doc/adr/0009-login-social-so-com-google.md): não cria conta nem vincula só pelo e-mail. Custo: conta
  sem senha não vincula.
- [Claim `account_origin`](src/main/java/com/workspace/keycloak/token/AccountOriginProtocolMapper.java): informa a origem
  da conta sem levar ao token o identificador que a comprova.
- [Imagem](Dockerfile) e [compose](docker-compose.yml): imagem otimizada, imagens base fixadas por digest e portas só em
  `127.0.0.1`. Só ambiente local.

## Uso de IA

Este projeto foi desenvolvido com auxílio de IA (**Claude Code**), na implementação e em code review. As decisões de
arquitetura estão registradas nas ADRs, e as mudanças passam por testes automatizados e CI antes de entrar na `master`.

## Requisitos da máquina

Só o **Docker** (Docker Desktop com ≥ 4 GB livres). Não é preciso instalar JDK nem Maven: build e testes rodam
no container `maven:3.9.16-eclipse-temurin-21` ([ADR-0001](doc/adr/0001-extensoes-java-maven-build-em-container.md)).

O JDK 27 instalado na máquina **não** serve para os testes de integração (o Keycloak 26.8 roda em Java 21).
Para depurar na IDE, instale o JDK 21 sem alterar o `JAVA_HOME`:

```bash
winget install EclipseAdoptium.Temurin.21.JDK
# depois rode ./mvnw com JAVA_HOME apontando para o JDK 21 só nesse terminal
```

## Como usar

```bash
./scripts/build.sh                 # compila + testes unitários e de integração + cobertura (JaCoCo ≥ 80%)
./scripts/theme-unit.sh            # testes do JavaScript do tema (Vitest + jsdom, cobertura lcov)
./scripts/generate-env.sh          # cria/completa o .env com segredos aleatórios (idempotente)
./scripts/identity-network.sh      # cria a rede workspace-identity, compartilhada com cadastro e legado (idempotente)
docker compose up -d --build       # PostgreSQL 17 + Keycloak com as extensões + Mailpit + provisioner dos realms
./scripts/smoke-test.sh            # valida saúde, realms, provisioner, providers, tema e auditoria
./scripts/e2e.sh                   # E2E do tema (Playwright em container); lê KC_AUTOMATION_CLIENT_SECRET do .env (sem ele o teste "Atualizar senha" é ignorado)
./scripts/sonar-analysis.sh        # build + testes + análise no SonarQube local (falha se o Quality Gate reprovar)
```

O CI (`.github/workflows/ci.yml`, [ADR-0005](doc/adr/0005-ci-e-cadeia-de-suprimentos.md)) roda tudo isso em cada PR,
mais ShellCheck e Trivy (dependências e imagem).

| Endereço | Uso |
|---|---|
| http://localhost:8180/admin | Admin Console (usuário `bootstrap-admin`, senha no `.env`) |
| http://localhost:8180/realms/workspace/account | Account Console (tela de login do Workspace) |
| http://127.0.0.1:9100/health/ready | Readiness (também `/health/live`, `/health` e `/metrics`) |
| http://127.0.0.1:8025 | Mailpit: caixa dos e-mails enviados pelo Keycloak em desenvolvimento (reset de senha) |

### Realm `workspace` e o Cadastro

O realm entrega ao [`cadastro`](https://github.com/cfo-cassiooliveira/cadastro) o client confidencial `cadastro` (Authorization Code + PKCE S256, redirect
exato `http://localhost:4300/bff/signin-oidc`, sem password grant). A conta de serviço dele tem só `view-users`,
`query-users` e `manage-users` e precisa pedir `scope=kc-admin-api` para falar com a Admin API. Também entrega as roles
`admin` e `user` (`user` é padrão), o reset de senha (e-mails no Mailpit) e o User Profile com os atributos do cadastro
(`provisioning/workspace-user-profile.json`, editáveis só por admin). O segredo `KC_CADASTRO_CLIENT_SECRET` é gerado
pelo `generate-env.sh` e aplicado pelo provisioner; o mesmo valor vai para o `.env` do cadastro.

**Importação em lote** ([spec 002 do rabbitmq](https://github.com/cfo-cassiooliveira/rabbitmq/blob/master/docs/specs/002-uso-pelos-projetos/summary.md), ADR-0006 de lá): o
realm entrega o client confidencial `cadastro-importer`, só com conta de serviço (client credentials; sem Authorization
Code, implícito nem password grant; `fullScopeAllowed=false`, nenhuma realm role no escopo). A conta de serviço tem só
`view-users` e `manage-users` do `realm-management` (nada de `manage-realm` ou `manage-clients`) e precisa pedir
`scope=kc-admin-api`. O consumidor do Cadastro cria o usuário **sem senha**, com a ação `UPDATE_PASSWORD` e o atributo
`importLineId`, e dispara o e-mail de ativação (`PUT /users/{id}/execute-actions-email?lifespan=259200`, `["UPDATE_PASSWORD"]`). O link
vale **72 h** só porque a chamada passa `?lifespan=259200` (o `actionTokenGeneratedByAdminLifespan` do realm fica no padrão, 12 h;
sem o parâmetro o e-mail NÃO vale 72 h) e o SMTP do realm aponta para o Mailpit
(http://127.0.0.1:8025). `importLineId` está no User Profile (`permissions`: ver e editar só `admin`, isto é, Admin API e
conta de serviço; o próprio usuário não vê nem edita). O segredo `KC_CADASTRO_IMPORTER_CLIENT_SECRET` é gerado pelo
`generate-env.sh`, aplicado pelo provisioner e copiado para o `.env` do cadastro; nunca é versionado. A realm role
`user-importer` (nunca padrão; só por atribuição nominal) é do admin que envia o arquivo no Cadastro; o client `cadastro`
a tem no escopo (chega em `realm_access.roles`) e o Cadastro exige `acr=otp` e `auth_time` recente, igual à
`log-investigator` (step-up já existente). Limite conhecido: `manage-users` permite, em tese, mapear roles em usuários;
o Keycloak não tem escopo mais estreito para criar usuários, então o Cadastro só chama a criação e o e-mail de ativação.

**Origem da conta** ([ADR-0008](doc/adr/0008-claim-origem-da-conta.md)): só os tokens do client `cadastro` (ID, access,
userinfo e introspecção) levam o claim `account_origin`: `imported` (conta criada pela importação em lote, atributo
`importLineId`) ou `migrated` (veio do Legado pela migração sob demanda, atributo `legacyUserId`). Conta sem nenhum dos
dois não recebe o claim. Vai apenas a origem, nunca o valor do atributo. Os dois atributos são visíveis e editáveis só
por administrador ou serviço, então o usuário não escolhe a própria origem. Em ambiente já criado, recrie a imagem e
rode o provisioner (`docker compose up -d --build`): o mapper depende da extensão nova. O Keycloak só responde a
introspecção de quem está na audiência do token, e o `cadastro` não está na `aud` dos próprios tokens: hoje ele lê o
claim no ID token, no access token ou no userinfo.

**Investigação em logs** ([spec 001 do graylog](https://github.com/cfo-cassiooliveira/graylog/blob/master/docs/specs/001-pseudonimizacao-logs/summary.md)): a realm role
`log-investigator` libera, no Cadastro (policy `logs:investigate`), a geração de consultas por token no Graylog. Ela
nunca é padrão: atribua só a pessoas nomeadas (Admin Console → realm `workspace` → Users → Role mapping). O login
(fluxo `workspace-browser`) e o reset de senha (fluxo `workspace-reset-credentials`) exigem OTP de quem tem a role (`admin` também exige OTP, RN-12);
quem ainda não tem OTP configura o aplicativo autenticador antes de concluir. Quem não tem a role continua como nos
fluxos padrão (OTP só se já configurou). O client `cadastro` tem a role no escopo, então ela chega no token em
`realm_access.roles`, sem nenhum claim novo.

Contrato com o Cadastro: a pesquisa em logs exige a role, `acr=otp` e `auth_time` de no máximo 5 minutos atrás. A tela
de pesquisa (C04) abre `/bff/login?acr_values=otp&returnUrl=/log-search` e repete o pedido quando o `auth_time` passar
de 5 minutos; o BFF valida `acr` e `auth_time` no callback e a policy `logs:investigate` os confere a cada chamada. O Keycloak só emite `acr=otp` quando o OTP foi digitado nessa autenticação (step-up por
nível de autenticação: `acr.loa.map` do realm = `{"password":1,"otp":2}`), e o `auth_time` passa a ser a hora do
step-up. Login comum, SSO por cookie e refresh de token obtido sem OTP emitem `acr=password` ou `0`. Já o refresh de um
token do step-up **mantém** `acr=otp` (e o `auth_time` do step-up) enquanto durar a sessão do client, até 10 h: por
isso o limite de `auth_time`. O reset de senha também conclui o login com `acr=password`, mesmo pedido com
`acr_values=otp` e com o OTP digitado; a pesquisa nega e o investigador repete o step-up.

**Configure o OTP antes de atribuir a role.** Quem recebe `log-investigator` sem OTP cadastrado configura o próprio
autenticador no primeiro login, só com a senha: quem tiver a senha nesse momento fica com o segundo fator. Peça ao
usuário para configurar o OTP (Conta → Segurança → Autenticador) e só então atribua a role.

**SSO do Grafana** ([ADR-0002 do grafana](https://github.com/cfo-cassiooliveira/workspace-grafana/blob/master/docs/adr/0002-sso-keycloak-grafana.md)): o realm entrega o client
confidencial `grafana` (Authorization Code + PKCE S256, sem Direct Grant, implícito nem conta de serviço; redirect exato
`http://localhost:3000/login/generic_oauth` e post-logout `http://localhost:3000/login`; `fullScopeAllowed=false`).
Roles de realm `grafana-viewer` (Viewer) e `grafana-editor` (Editor); a role `admin` (OTP já obrigatório) vira Admin do
Grafana. O mapper `roles` leva as realm roles ao claim `roles`, filtradas pelo escopo do client (só `grafana-*` e
`admin`; `user` e `log-investigator` não vão). As roles `grafana-*` nunca são padrão: atribua só a pessoas nomeadas
(Users → Role mapping). Quem não tem nenhuma delas (inclusive o usuário final do Cadastro, que vive neste realm) chega
sem role e o Grafana nega o login (`role_attribute_strict`). O client mantém `profile` e `email` nos scopes padrão
porque o Grafana precisa de login e e-mail para criar o usuário. O segredo `KC_GRAFANA_CLIENT_SECRET` é gerado pelo
`generate-env.sh` e aplicado pelo provisioner; o `generate-env.sh` do grafana o copia sem exibi-lo. Só ambiente local.

> **Atenção:** a role `admin` é a mesma do realm compartilhado com o Cadastro, então **todo usuário com a role `admin`
> vira Admin da organização no Grafana** (risco aceito no ADR-0002 do grafana). Conceda `admin` com critério.
> O smoke do keycloak deve rodar **sem** `MSYS_NO_PATHCONV` no Git Bash (os caminhos `/x` dos comandos do
> script não devem ser convertidos pelo shell).

Containers da rede `workspace-identity` (ex.: BFF do cadastro) acessam o Keycloak em `http://keycloak:8080`. Com
`KC_HOSTNAME_BACKCHANNEL_DYNAMIC=true`, token e JWKS respondem nesse endereço e o `issuer` continua
`http://localhost:8180/realms/...`, o mesmo que o navegador vê.

As portas são publicadas só em `127.0.0.1`. O PostgreSQL não tem porta publicada.

### Realm master e administradores

O serviço `provisioner` (`provisioning/provision.sh`, idempotente, roda a cada `up`) deixa o `master` assim:
auditoria pelo `workspace-audit` (o listener padrão grava username e IP), sem eventos gravados no banco, proteção contra
força bruta, `admin-cli` **sem password grant** e o client de serviço `workspace-automation` (client credentials,
segredo `KC_AUTOMATION_CLIENT_SECRET` do `.env`) para scripts e CI. Ele também reconcilia as configurações de auditoria
do realm `workspace` e a política de username (`registrationEmailAsUsername=false`, padrão do Keycloak e coerente com o
padrão `^[a-z0-9._-]+$`; uma mudança manual é desfeita na próxima execução). O `--import-realm` não altera realm já
existente. Para reaplicar: `docker compose run --rm --no-deps provisioner` (o `--no-deps` evita recriar a stack sem o override do Graylog).

O `bootstrap-admin` é **temporário** e só entra pelo Admin Console. Na primeira subida: Admin Console → realm `master` →
crie um administrador nominal com a role `admin`, configure OTP para ele (Required action *Configure OTP*) e apague o
`bootstrap-admin`.

## Login com Google

Só para contas que já existem no realm ([ADR-0009](doc/adr/0009-login-social-so-com-google.md)). Opcional:

1. No Google Cloud, crie um client OAuth do tipo *Web application* com a redirect URI
   `http://localhost:8180/realms/workspace/broker/google/endpoint`.
2. Preencha `GOOGLE_CLIENT_ID` e `GOOGLE_CLIENT_SECRET` no `.env` (nunca em arquivo versionado).
3. `docker compose up -d --build` (o provisioner cria o provedor; o botão **Google** aparece na tela de login).

Teste manual com a conta Google (precisa existir no realm uma conta **com senha** e o mesmo e-mail):

1. Abra `http://localhost:8180/realms/workspace/account/`, clique em **Google** e entre no Google.
2. No primeiro acesso o Keycloak pede a senha da conta do Workspace; informe-a (quem tem OTP ou role privilegiada
   digita ou configura o OTP em seguida).
3. Saia e entre de novo pelo Google: sem senha, mas com OTP quando aplicável.
4. Com uma conta Google sem conta correspondente no realm, o acesso deve ser negado e nenhum usuário criado.

**Reset de senha ou de OTP e resposta a incidente**: trocar a senha ou o OTP não remove o vínculo com o Google (ele é
gravado antes do OTP). Em suspeita de conta comprometida, remova também os vínculos: Admin Console → *Users* → usuário →
*Identity provider links* → *Unlink account* (ou `DELETE /admin/realms/workspace/users/{id}/federated-identity/google`),
encerre as sessões e só então redefina senha e OTP. Vínculos novos aparecem na auditoria como `FEDERATED_IDENTITY_LINK`.

Para desligar o login com Google, desabilite o provedor no Admin Console: o provisioner preserva esse estado. O vínculo
a partir de uma sessão aberta (Account Console) é desligado de propósito.

## Migração dos usuários do Legado

O Keycloak migra os usuários do [`legado`](https://github.com/cfo-cassiooliveira/legado-cadastro-usuarios) **sob demanda** ([ADR-0006](doc/adr/0006-migracao-sob-demanda-do-legado.md),
[ADR-0007](doc/adr/0007-identificador-mascarado-nos-eventos-de-migracao.md)): no login, se o usuário não existe (ou é
uma conta "casca" sem senha), o Legado decide se a senha confere e só então o usuário é criado no Keycloak, com os dados
e a senha. O Keycloak chama o Legado só por `https://legado-api:8443/api/v1/internal/...`, confiando **somente na CA do
Legado** (TLS 1.3), com requisição assinada por HMAC-SHA256, timeout de 2 s e sem retry. O Legado não depende do Keycloak.

Fluxos do realm `workspace`: `workspace-browser` (login) e `workspace-reset-credentials` (reset), ambos com OTP obrigatório
para `admin` e `log-investigator`. No reset, quem só existe no Legado é criado sem senha e recebe o link por e-mail
(Mailpit em http://127.0.0.1:8025); a resposta ao usuário é a mesma para qualquer entrada.

### Ordem para subir tudo (rede `workspace-identity`)

```bash
# 1) Rede compartilhada (o mesmo script existe nos 3 projetos; idempotente)
./scripts/identity-network.sh

# 2) Graylog (opcional, mas se estiver no ar use sempre o override nos demais projetos)
( cd ../graylog && ./scripts/generate-env.sh && docker compose up -d --build )

# 3) Legado com a API interna: gera CA, certificado e chaves HMAC (idempotente) e sobe com o override de identidade
cd ../legado-cadastro-usuarios && cp -n .env.example .env   # preencha o .env uma vez (README do legado)
./scripts/identity-network.sh && ./scripts/internal-credentials.sh
docker compose -f docker-compose.yml -f docker-compose.identity.yml [-f docker-compose.graylog.yml] up -d --build

# 4) Keycloak: segredos próprios e a chave do Legado (copiada sem exibir o valor)
cd ../keycloak && ./scripts/generate-env.sh
grep -q '^KC_LEGADO_SIGNING_KEY=.' .env || echo "KC_LEGADO_SIGNING_KEY=$(grep -m1 '^LEGADO_INTERNAL_KEYCLOAK_KEY=' ../legado-cadastro-usuarios/.env | cut -d= -f2- | tr -d '\r')" >> .env
docker compose -f docker-compose.yml -f docker-compose.graylog.yml up -d --build   # sem o Graylog: só docker-compose.yml

# 5) Cadastro (README do cadastro): ./scripts/generate-env.sh e docker compose up -d --build  ->  http://localhost:4300
```

- `KC_LEGADO_SIGNING_KEY` é a chave HMAC que o **Legado emitiu** (`LEGADO_INTERNAL_KEYCLOAK_KEY` do `.env` dele): o
  `generate-env.sh` não a gera. O `docker-compose.yml` a repassa às três configurações de provider
  (`KC_SPI_AUTHENTICATOR__LEGACY_USERNAME_PASSWORD_FORM__*`, `KC_SPI_AUTHENTICATOR__LEGACY_RESET_CHOOSE_USER__*` e
  `KC_SPI_EVENTS_LISTENER__LEGACY_MIGRATION_COMPLETION__*`, cada uma com `BASE_URL`, `TIMEOUT_MS`, `KEY_ID`,
  `SIGNING_KEY` e `CA_FILE`). Sem a chave, o formulário de login age como o padrão e ninguém é migrado.
- A CA pública do Legado (`../legado-cadastro-usuarios/secrets/internal/ca.crt`) é montada em `/opt/keycloak/conf/legado-ca.pem`: rode o
  `internal-credentials.sh` do Legado **antes** de subir o Keycloak (sem o arquivo, o Docker cria um diretório no lugar).
- Troque o `.env` ou a CA? Recrie o container (`up -d`), pois as variáveis só são lidas na subida.
- **Nunca rode dois provisioners ou smokes ao mesmo tempo** (nem `docker compose run provisioner` durante o `up`):
  com execuções concorrentes houve falha intermitente (`Parent flow doesn't exist` ou JSON inválido) ao reconstruir
  os fluxos. A causa não foi comprovada; espere o `provisioner` do `up` terminar.

### Eventos de migração (auditoria)

Tipos: `LEGACY_USER_MIGRATED`, `LEGACY_USER_PREPARED_FOR_RESET`, `LEGACY_MIGRATION_MARKED`, `LEGACY_MIGRATION_MARK_FAILED`
e, com o campo `masked_login` (única exceção ao "sem dado pessoal", ADR-0007), só `LEGACY_USER_NOT_FOUND`,
`LEGACY_PASSWORD_MISMATCH`, `LEGACY_ACCOUNT_LOCKED`, `LEGACY_ALREADY_MIGRATED`, `RESET_UNKNOWN_USER` e
`LEGACY_UNAVAILABLE`. O `masked_login` (ex.: `ana***@gmail`) vai como campo GELF próprio, sem `_token`, e leva também
`client_id`; o stream do Graylog é `Identidade - Migração`. Riscos aceitos (enumeração por tempo e ausência de rate
limit no Keycloak para contas só do Legado): ADR-0006.

### Testes de ponta a ponta da migração

Ficam no [`cadastro`](https://github.com/cfo-cassiooliveira/cadastro) (`./scripts/e2e.sh`, com a stack acima de pé; veja o `e2e/README.md` dele). No Keycloak,
os cenários da migração são cobertos por `LegacyLoginIT`, `LegacyResetIT`, `LegacyMigrationCompletionIT` e
`LegacyMigrationEdgeCasesIT` (Legado simulado) dentro do `./scripts/build.sh`.

## Acesso pelo DBX (opcional, só local)

O `docker-compose.dbx.yml` publica o PostgreSQL em `127.0.0.1:5432` para o cliente de banco DBX. Sem ele a porta fica
fechada. Some o arquivo aos outros `-f` sempre que recriar o PostgreSQL:

```bash
docker compose -f docker-compose.yml -f docker-compose.dbx.yml up -d postgres
```

## Graylog

```bash
# Graylog (../graylog) de pé antes; depois:
docker compose -f docker-compose.yml -f docker-compose.graylog.yml up -d --build
./scripts/smoke-graylog.sh         # Graylog ok, master sem dado pessoal, Graylog fora (fallback), volta (alerta), reenvio
./scripts/replay-fallback.sh       # reenvia ao Graylog o que ficou no fallback
```

Com o Graylog no ar, suba (ou recrie) o Keycloak **sempre** com o override. Um `docker compose up` só com o
`docker-compose.yml` recria o container sem o destino GELF: a auditoria (inclusive as ações administrativas) passa a ir
só para o console e não entra no fallback, então não há como reenviá-la depois.

- **Auditoria**: GELF HTTP para `graylog:12202/gelf` com confirmação (202), stream `Keycloak - Auditoria`. Campos:
  tipo/operação, erro, `user_id` / `target_user_id` / `actor_user_id` (ids técnicos), client, realm, `event_id`,
  versões, ambiente, host e `trace_id` quando há tracing. Sem username, e-mail, IP ou sessão (exceção: `masked_login` mascarado nos eventos de migração, ADR-0007).
- **Graylog fora do ar**: a mensagem vai para `/opt/keycloak/data/log/audit-fallback.log` (volume
  `keycloak-audit-fallback`) e o container loga `Could not save audit log to Graylog ...; fallback performed ...`
  (primeira falha na hora, depois um resumo por minuto). Na volta, o evento `AUDIT_FALLBACK_USED` gera alerta.
- **Reenviar o fallback**: `./scripts/replay-fallback.sh` renomeia o arquivo de forma atômica (sem corrida com o
  Keycloak), reenvia linha a linha exigindo 202, devolve ao fallback só o que falhar e descarta o que passou de
  `RETENTION_DAYS` (30 dias, a retenção do Graylog). Interrompido, retoma o lote na próxima execução.
- **Servidor e PostgreSQL**: Docker GELF driver (tags `keycloak-server`, `keycloak-db`), stream `Keycloak - Servidor`.
  O listener padrão `jboss-logging` (username e IP) fica em nível `trace` e o Graylog descarta o logger
  `org.keycloak.events`: nenhum username chega ao Graylog.
- Opções do listener: `KC_SPI_EVENTS_LISTENER__WORKSPACE_AUDIT__GRAYLOG_URL`, `..._GRAYLOG_TIMEOUT_MS` (2000),
  `..._GRAYLOG_QUEUE_CAPACITY` (10000), `..._FALLBACK_FILE`, `..._ENVIRONMENT` (local).

### Logs de auditoria sem Graylog

```bash
docker compose logs keycloak | grep '"loggerName":"workspace.audit"'
```

Cada evento é uma linha JSON com `audit_schema`, `kind`, `type`/`operation`, `realm_id`, `client_id`, `user_id`
(id técnico), `error` e `occurred_at` (UTC). Sucesso sai em INFO, falha esperada em WARN e erro do listener em ERROR.

## Tema de login

- Herda os templates do tema `base` e mapeia as classes `kc*` para Bootstrap no `theme.properties`; `template.ftl` (layout)
  e `login.ftl` são próprios. As demais telas (troca de senha, OTP, erro...) usam o layout e as classes mapeadas.
- Bootstrap 5.3.8 vem do WebJar no `pom.xml` (extraído no build); a fonte Manrope (OFL) fica em `resources/fonts`.
- Testes em `theme-tests/`: `unit/` (Vitest + jsdom, 100% do `workspace.js`) e `e2e/` (Playwright).
- **Mudou CSS, JS ou imagem do tema? Incremente a versão do `pom.xml`.** O Keycloak serve recursos com cache de 30 dias;
  a versão entra como `?v=` nos links e força o navegador a buscar a versão nova.

## Como criar um novo SPI

1. Crie o pacote em `src/main/java/com/workspace/keycloak/<feature>/` com a `*ProviderFactory` e o `*Provider`
   (dependências do Keycloak são `provided`; não embuta bibliotecas no JAR).
2. Registre a factory em `src/main/resources/META-INF/services/<interface da factory>`.
3. Escreva testes unitários da regra e um `*IT` com `@KeycloakIntegrationTest(config = WorkspaceServerConfig.class)`.
4. `./scripts/build.sh` e depois `docker compose up -d --build && ./scripts/smoke-test.sh`.

SPIs do Keycloak são internos e podem mudar entre versões: upgrade do Keycloak é sempre um PR próprio, com a mesma
versão no `pom.xml` e no `Dockerfile`, e backup do volume `keycloak-db-data` antes (o schema migra sem volta).

## Pendências

- Produção: input GELF com mTLS e rede dedicada (ADR-0004), tracing com backend de traces (R6).
- Enumeração por tempo e ausência de rate limit do Keycloak para contas só do Legado: riscos aceitos (ADR-0006); mitigação
  futura com rate limit/atraso uniforme.
- E2E da migração não cobre o Legado fora do ar nem o admin migrado configurando OTP no navegador (cobertos por
  `LegacyLoginIT`); E2E no CI depende de um Keycloak compartilhado (hoje roda local).

## Grafana

O `../workspace-grafana` usa o client `grafana` deste realm para o login único; detalhes, ordem de subida e testes em [workspace-grafana](https://github.com/cfo-cassiooliveira/workspace-grafana/blob/master/README.md). Não rode este stack junto do Graylog nos smokes.
