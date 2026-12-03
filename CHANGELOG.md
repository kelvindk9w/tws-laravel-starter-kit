# Changelog

Todas as mudanças relevantes deste kit. O formato segue
[Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e a numeração
segue [Semantic Versioning](https://semver.org/lang/pt-BR/).

## [Não publicado]

## [2.7.0] — 2026-12-03

Versão menor, sem quebra: o modo autorização nos webhooks de entrada
(`twstec/kit-webhooks`), para o provedor que pergunta e espera a resposta —
depois das mesmas recusas da fonte comum, o handler responde na própria
requisição, sem fila, e o código HTTP e o corpo JSON dele vão ao provedor —,
e as correções de segurança publicadas entre 2026-11-21 e 2026-12-03 nos
locks dos dois starters (Filament 5.12.4, `laravel/framework` 13.45.0,
componentes do Symfony 8.1, `league/csv` 9.29.1 e `ws` 8.23.1). Nada muda
para a fonte que não declara `mode`. Sem migration e nenhum arquivo de
starter para aplicar à mão em projeto já criado; as correções de segurança
chegam ao projeto pelo comando de "Segurança", abaixo (o `composer audit` e o
`npm audit` apontam). Atualize todos os pacotes `twstec/*` juntos.

### Adicionado

- **Modo autorização nos webhooks de entrada (`twstec/kit-webhooks`).** Para
  o provedor que pergunta e espera a resposta (pede autorização antes de
  seguir com uma operação), a fonte ganha `'mode' => 'authorization'` em
  `webhooks.inbound_sources` (pelo código, `mode:
  InboundMode::Authorization` no `new InboundSource(...)`). Antes do
  handler, o kit faz exatamente o que faz na fonte comum, com as mesmas
  recusas e o mesmo log redigido: fonte desconhecida (`404`) ou mal
  configurada (`503`), allowlist de IP (`403`), tamanho do corpo (`413`),
  limite por minuto (`429`), verificação sobre o corpo cru com rotação de
  segredo e janela de tempo (`401`) e leitura do evento (`400`). Depois, no
  lugar da deduplicação e da fila, o handler novo
  (`Inbound\Contracts\InboundAuthorizationHandler::authorize`, que recebe o
  mesmo `InboundEvent`) roda **na própria requisição**, e o código HTTP
  (2xx, 4xx ou 5xx) e o corpo JSON que ele devolve
  (`Inbound\AuthorizationResponse`) vão ao provedor sem interpretação.
  - **Sem fila.** Exceção do handler — e resposta que o kit não consegue
    enviar (código 1xx/3xx, corpo que não vira JSON) — vira `500` sem corpo
    (nem mensagem nem classe, nem com `APP_DEBUG`); o log
    (`webhooks.inbound.authorization_failed`) e o registro levam só a classe.
  - **Deduplicar e devolver a mesma resposta para a mesma chamada é com o
    handler**: o kit não guarda a resposta, e a chamada repetida chega de
    novo ao handler, com o mesmo `id` e `attempt` maior. O
    `examples/authorization-handler.php` mostra como (decisão gravada com
    INSERT de conflito ignorado e devolvida a cada repetição, também sob
    corrida).
  - **Registro do recebimento sem o corpo** (`webhook_inbound_events`, nem
    com `store_payload`): `processed` quando o handler respondeu, `failed`
    com a classe da exceção; `attempts` conta as chamadas.
  - **Orçamento de tempo:** o tempo do handler vai para o log
    (`webhooks.inbound.authorized`, com `duration_ms` e `budget_ms`) e,
    acima do orçamento, aviso (`webhooks.inbound.authorization_over_budget`);
    nada é interrompido. `budget_ms` na fonte ou
    `WEBHOOKS_INBOUND_AUTHORIZATION_BUDGET_MS` (padrão 2000).
  - **Erro de configuração (`503`):** `mode` desconhecido, handler que não
    implementa o contrato do modo, opção de fila (`tries`, `backoff`,
    `queue`, `connection`, `store_payload: true`) numa fonte de autorização
    e `budget_ms` numa fonte comum. O job da fila nunca chama um handler de
    autorização.
  - O limite por minuto e o limite de borda continuam no armazenamento do
    limitador (`cache.limiter`), como na fonte comum: para tirar o Redis
    também desse caminho, aponte-o para outro armazenamento. O boot ainda lê
    as configurações editáveis do `/admin` no cache padrão: a leitura tolera
    falha (a requisição segue com os valores do `.env`), mas toca o Redis se
    o cache padrão estiver nele.
  - Sem quebra: a fonte comum não muda (202/200, fila, deduplicação), e
    nada muda para quem não declara `mode`. A propriedade
    `InboundSource::$handler` passa a aceitar também um
    `InboundAuthorizationHandler` (só no modo novo) e o construtor ganha
    `mode` e `budgetMs` no fim, opcionais. Sem migration e nenhum arquivo
    de starter para aplicar à mão. Ver
    [webhooks de entrada](docs/webhooks-entrada.md#modo-autorização).

### Segurança

- **Correções de segurança publicadas entre 2026-11-21 e 2026-12-03** nos
  `composer.lock` e `package-lock.json` dos dois starters, cada pacote na
  versão corrigida da mesma linha. Os requisitos diretos dos projetos não
  mudam.
  - **Filament 5.12.4:** autorização de ação montada, atributos de pivô
    ocultos, XSS e anexos do RichEditor, proteção contra injeção de fórmula
    na exportação, entre outros. O Livewire vai a 4.4.11 porque o
    Filament 5.12 pede.
  - **`laravel/framework` 13.45.0:** CVE-2026-142611, validação contornada
    com chave de array vazia.
  - **`symfony/http-kernel` 8.1.13** (com o `symfony/http-foundation`
    8.1.13, que ele passa a exigir): CVE-2026-133743. Enquanto um fragmento
    inline era renderizado (`render()` do Twig, ou ESI sem cache de
    gateway), a requisição principal vinda de `127.0.0.1` (proxy, terminador
    TLS ou cache na mesma máquina, sem `trusted_proxies`) passava a confiar
    nos cabeçalhos `X-Forwarded-*` e `Forwarded` do cliente, e `asset()` e
    `absolute_url()` podiam gerar URLs para um host escolhido pelo atacante.
    Correção incompleta anterior: CVE-2026-123339.
  - **`symfony/html-sanitizer` 8.1.13:** CVE-2026-133756. A URL de um
    `<meta http-equiv="refresh">` com o tempo precedido de tabulação vertical
    ou de espaço Unicode escapava da conferência de hosts e esquemas
    permitidos, e navegadores baseados no Chromium seguiam o
    redirecionamento. Afeta quem permite `meta` com `http-equiv` e `content`
    e sanitiza com `sanitizeFor('head', ...)`. Correção incompleta anterior:
    CVE-2026-121373.
  - **`symfony/routing` 8.1.12:** CVE-2026-133746 e CVE-2026-133754, URLs
    geradas para outro host.
  - **`symfony/mailer` 8.1.12:** CVE-2026-133751 (`require_tls` contornável
    por um intermediário) e CVE-2026-133755 (resposta injetada por um
    intermediário logo depois do STARTTLS).
  - **`league/csv` 9.29.1:** GHSA-m9j4-54gj-jvf8, negação de serviço no
    `CharsetConverter`.
  - **`ws` 8.23.1** (dependência do `@laravel/multiplex` e, no React, também
    do Vitest): GHSA-37g9-w4hg-h9qr, memória esgotada por respostas de pong
    sem limite.

  Nada nos starters renderiza fragmentos do Symfony nem sanitiza para o
  `<head>` (o Filament usa `sanitize()`). As duas correções entram porque o
  `composer audit` reprova e porque um projeto pode passar a usar esses
  caminhos.

  **Projeto criado** (o `composer audit` e o `npm audit` apontam): a mesma
  atualização, com a restrição temporária de versão do próprio `composer
  update` (não muda o `composer.json`):

  ```bash
  composer update 'filament/*' livewire/livewire laravel/framework 'symfony/http-kernel:8.1.*' 'symfony/http-foundation:8.1.*' 'symfony/html-sanitizer:8.1.*' 'symfony/routing:8.1.*' 'symfony/mailer:8.1.*' 'league/csv:9.29.*'
  npm update ws
  ```

  Sem `--with-dependencies`: ele não sobe o Livewire quando ele é requisito
  direto do projeto (e o Filament 5.12 pede o Livewire 4.4.9 ou mais, então
  o `composer update` falha), e arrasta outros pacotes para linhas novas
  (Symfony 8.2, `league/csv` 9.30).

## [2.6.0] — 2026-11-16

Versão menor com **uma exceção de segurança declarada**, do tipo que a
promessa de versão do README admite (uma recusa nova a uma operação perigosa,
com forma documentada de desligar): com `APP_ENV=production`, o
`twstec/kit-foundation` passa a recusar `db:wipe`,
`migrate:fresh`, `migrate:refresh`, `migrate:reset` e `migrate:rollback`,
**mesmo com `--force`**. Quem depende de algum deles em produção desliga a
recusa com `DB_ALLOW_DESTRUCTIVE_COMMANDS_IN_PRODUCTION=true` (só `true`
liga), passado só no comando que precisa (ver "Alterado"). O resto da versão
é o banco de produção que não some mais sem aviso: o
`docker-compose.prod.yml` dos dois starters passa a ter nome de projeto fixo e
o volume do banco externo, com nome fixo; o PostgreSQL 18 usa o layout da
imagem (no desenvolvimento também), recusa um segundo servidor no mesmo volume
e ganha desligamento limpo, `/dev/shm` maior e proteção contra o OOM killer; e
os serviços PHP de produção ganham um teto de memória opcional. Sem migration.
**Há arquivos de starter para aplicar à mão** em projeto já criado (a lista
está em "Aplicar à mão em projeto já criado", abaixo) e, para a instalação de
produção que já roda, o passo a passo de `docs/producao.md`, "Migrar uma
instalação que já roda" — num servidor que já roda, **não crie volume**. As
limitações conhecidas da migração estão na
[issue #134](https://github.com/kelvindk9w/tws-laravel-starter-kit/issues/134).
Atualize todos os pacotes `twstec/*` juntos.

### Adicionado

- **Um servidor PostgreSQL por volume (starters, produção).** O serviço
  `postgres` começa por uma trava (`flock`) num arquivo do volume, segura pelo
  PostgreSQL enquanto ele roda: `docker compose run postgres` sem comando,
  `--scale postgres=2` ou outra stack no mesmo volume saem com erro, em vez de
  subir um segundo postmaster sobre os mesmos arquivos. Comando que não é o
  servidor (`psql`, `pg_dump`) passa direto; a trava some com o processo.
- **Ajustes do `postgres` de produção, por variável (starters).**
  `stop_grace_period` de 2 min (`PROD_POSTGRES_STOP_GRACE_PERIOD`; o padrão do
  Docker, 10 s, matava o fast shutdown no meio do checkpoint), `shm_size` de
  256 MB (`PROD_POSTGRES_SHM_SIZE`; o padrão de 64 MB falha nas consultas
  paralelas) e o processo principal fora do OOM killer (`oom_score_adj`
  `-1000`, `PROD_POSTGRES_OOM_SCORE_ADJ`, com `PG_OOM_ADJUST_FILE`/
  `PG_OOM_ADJUST_VALUE` devolvendo as conexões ao normal, como indica a
  documentação do PostgreSQL). Os processos do `docker compose exec` no
  `postgres` (healthcheck, `psql`, `pg_dump`) herdam o `-1000`; o Docker
  rootless ignora o valor e usa o do daemon (o `up` não quebra).
- **Teto de memória dos serviços PHP de produção (starters).**
  `PROD_APP_MEMORY_LIMIT`, `PROD_WORKER_MEMORY_LIMIT` (`horizon` ou `queue`) e
  `PROD_SCHEDULER_MEMORY_LIMIT` viram o `mem_limit` de cada container. Padrão
  `0`, sem teto (o kit não sabe o tamanho do servidor); como escolher o valor
  em `docs/producao.md`, "Memória dos serviços PHP".

### Alterado

- **Comandos que apagam o banco agora são recusados em produção
  (`twstec/kit-foundation`) — muda o comportamento de quem os roda.** Com
  `APP_ENV=production`, `db:wipe`, `migrate:fresh`, `migrate:refresh`,
  `migrate:reset` e `migrate:rollback` saem com código 1 e `This command is
  prohibited from running in this environment.`, **mesmo com `--force`**, sem
  tocar no banco (`Twstec\Kit\Foundation\Database\DestructiveCommands`, com o
  `DB::prohibitDestructiveCommands()` do Laravel). A saída diz como liberar e
  a tentativa grava aviso no log. O `migrate` comum continua; fora de produção
  nada muda; desligar as guardas de produção não libera. Chega pelo Composer:
  **quem roda esses comandos em produção passa a ter falha** — o reset da demo
  hospedada (`migrate:fresh`), um script de deploy que desfaz migration, uma
  automação de limpeza. Para liberar, `DB_ALLOW_DESTRUCTIVE_COMMANDS_IN_PRODUCTION=true`
  só no comando que precisa (`docker compose -f docker-compose.prod.yml run
  --rm -e DB_ALLOW_DESTRUCTIVE_COMMANDS_IN_PRODUCTION=true migrate php artisan
  migrate:rollback --step=1 --force`, com backup antes), ou de vez na
  instalação descartável que recria o banco de propósito (ver `docs/demo.md`,
  demo hospedada). Só `true` liga (`1`, `yes` ou um valor torto, não), cada
  comando que roda com ele grava aviso no log, e com a configuração em cache
  vale o valor do cache. Ver `docs/producao.md`, "Comandos que apagam o banco".

### Corrigido

- **O banco de produção não some por nome de pasta nem por volume errado
  (starters, `twstec/kit-installer`).** O nome do projeto vinha da pasta:
  subir de outra pasta (clone novo, pasta renomeada) criava outra stack e um
  volume novo, e o PostgreSQL subia um banco vazio, sem erro. Agora o
  `docker-compose.prod.yml` tem `name: ${PROD_COMPOSE_PROJECT_NAME:-<projeto>}`
  e o volume do banco é **externo**, com `name:
  ${PROD_POSTGRES_VOLUME:-<projeto>_postgres_data}`: o Compose não o cria nem
  o apaga (nem no `down -v`), e sem ele o `up` falha com `external volume
  "<nome>" not found`. O instalador grava os dois padrões com o nome do
  projeto criado. Servidor novo: `docker volume create <nome>` uma vez, antes
  do primeiro `up`. **Servidor que já rodava o arquivo anterior: NÃO crie
  volume** — o banco já está no volume de hoje (lá, o `external volume ... not
  found` quer dizer nome errado); ache o nome pelo passo 1 de "Migrar uma
  instalação que já roda" (`docs/producao.md`) e defina
  `PROD_COMPOSE_PROJECT_NAME`/`PROD_POSTGRES_VOLUME`. Criar o volume ali sobe
  uma segunda stack, com um banco vazio; quem já criou e subiu volta ao
  estado normal por "Desfazer uma troca errada", no mesmo documento. O volume
  do Redis continua do projeto (agora de nome fixo).
- **PostgreSQL 18 no layout da imagem (starters, desenvolvimento e
  produção; o ambiente de desenvolvimento do monorepo).** O volume passa a ser
  montado em `/var/lib/postgresql` (o `VOLUME` da imagem 18) com
  `PGDATA=/var/lib/postgresql/pgdata`: os dados ficam em `<volume>/pgdata`, o
  **mesmo diretório** do layout anterior (montagem em `/var/lib/postgresql/data`
  com `PGDATA=/var/lib/postgresql/data/pgdata`), e o container não ganha mais
  um volume anônimo a cada recriação. O volume que já existe sobe sem mover
  nada, e o arquivo anterior continua lendo o mesmo volume (voltar atrás
  funciona).

### Aplicar à mão em projeto já criado (arquivos de starter não chegam pelo Composer)

Atualize todos os pacotes `twstec/*` juntos (`composer update 'twstec/*'`).
Nenhuma migration. Os arquivos (de `starters/livewire/` ou `starters/react/`):

- **`docker-compose.prod.yml`:** o `name:` do topo; no `volumes:`, o
  `postgres_data` com `name:` e `external: true`; no serviço `postgres`, o
  `entrypoint` com a trava, o `command: [postgres]`, o `stop_grace_period`, o
  `shm_size`, o `oom_score_adj`, o `PG_OOM_ADJUST_FILE`/`PG_OOM_ADJUST_VALUE`,
  o `PGDATA: /var/lib/postgresql/pgdata` e a montagem
  `postgres_data:/var/lib/postgresql`; o `mem_limit` no `app`, no `horizon`
  (ou `queue`) e no `scheduler`. Troque `tws-starter`/`tws-starter-react` nos
  padrões pelos valores do passo 1 (o projeto e o volume que a produção usa
  hoje) — ou defina as variáveis, como no passo a passo abaixo. **Não crie
  volume** num servidor que já roda.
- **`.env.prod.example`:** os blocos novos (comandos que apagam o banco, "O
  BANCO NÃO SOME" e "O SERVIÇO POSTGRES E A MEMÓRIA DOS SERVIÇOS PHP").
- **`compose.yaml`** (o `docker/dev/compose.yaml` do starter): no serviço
  `postgres`, a montagem `postgres_data:/var/lib/postgresql` **e** o
  `PGDATA: /var/lib/postgresql/pgdata`, juntos. `docker compose up -d` e o
  banco de desenvolvimento sobe com os dados.
- **Testes:** `tests/Feature/Architecture/ProductionDockerFilesTest.php` e
  `tests/Feature/Architecture/DevelopmentEnvironmentFilesTest.php` (os dois
  starters), que travam o que está acima.
- **`README.md`** do starter (opcional): a linha de produção separa o
  servidor novo (cria o volume do banco uma vez, antes do primeiro `up`) do
  servidor que já rodava o arquivo anterior (não cria volume; acha o de hoje
  pelo passo 1 abaixo e o informa nas variáveis).

**Instalação de produção que já roda — passo a passo** (detalhes e comandos
em `docs/producao.md`, "Migrar uma instalação que já roda"):

**Quatro regras valem em toda a migração e no "Desfazer".** O banco é o
volume, não a pasta: um container de outra pasta ou de outro projeto pode
montar o mesmo volume. Antes de subir qualquer PostgreSQL, nenhum container no
ar pode usar o volume (o `postgres` do arquivo anterior não tem a trava, e
dois servidores no mesmo volume corrompem o banco): na migração e no
"Desfazer", todo comando que sobe ou religa o `postgres` vem com essa
conferência na frente, que imprime `PARE` e não sobe nada. Ficam fora, com
razão, o "Servidor novo" (volume novo, sem outro servidor), o desenvolvimento
local e "Acessar o banco" (`psql` e `pg_dump` não são servidor; o
`postgres` do arquivo novo tem a trava, que recusa o segundo). E antes de
parar ou remover um `postgres`, guarde o que cada um sabe: todo outro
`postgres` que monta ou montou o volume de hoje (de `run`, de outro projeto,
de outra pasta, de um `docker run` avulso; no ar, parado ou reiniciando) pode
ter sido um segundo servidor. O PostgreSQL reconfere o `postmaster.pid` a
cada minuto; quando um de dois servidores no mesmo volume para e apaga esse
arquivo, o outro se derruba (`lock file is invalid`) na reconferência
seguinte, que pode vir a qualquer instante, e volta pelo checkpoint do
primeiro, descartando as próprias escritas já confirmadas — ou não volta
(`PANIC`). Por isso, antes
de parar ou remover qualquer `postgres`, o documento tira um backup de cada
`postgres` no ar no volume e guarda o log de cada container que o monta (o
`docker rm`, e o `up` que recria o container, apagam o log); se houve dois
servidores, manda conferir os dados contra os backups. Ele nunca garante que
o banco esteja inteiro: o dano de dois servidores ao mesmo tempo pode ter
acontecido antes de qualquer passo, e reconciliar e restaurar ficam fora (a
seção "O que a migração não resolve" lista os limites, e a issue #134 o que
falta para resolvê-los). Por fim, com mais de um PostgreSQL no ar no mesmo
volume, nenhum para limpo (`stop`, `down`, `restart`, `rm -s`, SIGTERM,
SIGINT): a parada limpa apaga o `postmaster.pid`, e o que continua no ar se
derruba na reconferência seguinte. Os errados saem por `docker kill`, depois
do backup e do log: o SIGKILL não grava checkpoint nem apaga o
`postmaster.pid`, e o Docker não religa um container morto assim. A parada
normal só vale para o último servidor no volume; o que o morto gravou fica no
backup dele, se estiver lá (o backup de um servidor pode não ter todas as
escritas dele).

**Antes do passo 1, a conferência do documento** (quatro comandos só de
leitura: o volume e o projeto de hoje, pelo rótulo do Compose; todo container
que monta esse volume, de qualquer pasta e em qualquer estado; quem está com
as portas do site; e qual arquivo está na pasta, pela montagem do banco no
`config`) confirma o estado normal: só o `postgres` da stack de hoje monta o
volume, no ar, o `nginx` dela com as portas e o arquivo anterior na pasta. Um
`run` que não foi servidor (`psql`, `pg_dump`) pode ser removido. Se ela
falhar (outro projeto, um container sem projeto ou um `run` que foi servidor
no volume; outra stack com as portas; o arquivo novo na pasta), não siga:
"Desfazer uma troca errada", no documento, guarda um backup de cada
`postgres` no ar no volume (com as escritas congeladas, se há mais de um) e o
log de cada um que o monta, mostra numa linha do tempo se houve dois
servidores, mata por `docker kill` os `postgres` errados até restar um só
servidor no volume, para o resto (o `postgres` de hoje por último), sobe a
stack de hoje sem pôr dois PostgreSQL no volume e sem
apagar dado — e para se uma stack errada serviu o site gravando noutro volume
(dados dos dois lados). Com dois servidores, ele manda conferir os dados
contra os backups: escritas podem ter sumido mesmo sem erro no log. Com dois
volumes do projeto com o rótulo (pasta renomeada, clone), o documento mostra
o que cada um tem; se a stack de hoje está no mais novo, ou na dúvida, pare.
Volume de hoje sem rótulo (restaurado ou criado à mão no passado): a
conferência não o reconhece; pare e confira à mão.

1. Anote o projeto de hoje e o volume de hoje, da conferência. É esse o
   volume: **não crie outro**. O projeto vale nos passos 2 e 3, no `-p` dos
   comandos com o arquivo antigo (que não tem `name:`; sem o `-p`, uma pasta
   com outro nome faz o `stop` sair sem erro e sem parar nada), e no passo 5;
   com o arquivo novo, nunca `-p`.
2. Faça um backup (obrigatório: é o da terceira regra), por `pg_dumpall` pelo
   `exec` no `postgres` que está no ar, com o `-p` do passo 1, com
   `umask 077` (o arquivo tem todos os dados, inclusive pessoais).
3. Pare o `postgres` antigo, ainda com o arquivo antigo:
   `docker compose -p <projeto do passo 1> -f docker-compose.prod.yml stop -t 120 postgres`
   (sem `-v` e sem `down`), e guarde o log dele num arquivo privado (o passo 7
   recria o container), procurando nele `not properly shut down`,
   `lock file is invalid`, `PANIC`, `invalid (record|checkpoint|page|magic number)`
   e `corrupt` (`not properly shut down`, em geral uma queda antiga, é também
   o que um segundo servidor registra ao subir num volume em uso). O container antigo
   só tem 10 s para desligar; parado, ele não fica no ar ao lado do novo se o
   nome do projeto sair errado.
4. Traga os arquivos acima.
5. No `.env` ao lado do `docker-compose.prod.yml`, defina
   `PROD_COMPOSE_PROJECT_NAME` e `PROD_POSTGRES_VOLUME` com os valores do
   passo 1 (e tire um `COMPOSE_PROJECT_NAME`, se houver). **O nome do projeto
   tem que ser o de hoje:** assim o Compose recria os containers no lugar, em
   vez de subir uma segunda stack.
6. Confira com `docker compose -f docker-compose.prod.yml config` o `name:` e
   o `postgres_data` (`external: true`).
7. Com a conferência na frente (nenhum container no ar no volume do passo
   1), `docker compose -f docker-compose.prod.yml up -d --build`.
8. Nos logs do `postgres`, tem que aparecer `Skipping initialization` e
   **nunca** `init process complete`, `lock file is invalid`, `PANIC`,
   `invalid (record|checkpoint|page|magic number)` ou `corrupt`. Com `init process complete`, pare na hora (com um
   backup antes: o site pode ter gravado no banco novo) — o banco de verdade
   continua intacto no volume do passo 1; corrija e suba de novo pelo comando
   do passo 7.

Nenhum passo deixa o banco para trás: os dados não se movem, o volume é o
mesmo e o diretório também. Voltar atrás é conferir que só o `postgres` de
hoje está no ar no volume (mais de um: não pare nada, vá para o "Desfazer"),
tirar um backup e guardar o log (terceira regra), parar o `postgres` com o arquivo novo
(`docker compose -f docker-compose.prod.yml stop postgres`), pôr o arquivo
anterior de volta, na mesma pasta, e subir com `-p <projeto do passo 1>`,
com a conferência na frente.

- **Atenção ao editar à mão — mude a montagem e o `PGDATA` juntos.** Só um
  dos dois cria um banco **novo e vazio**, sem erro (o log mostra `init
  process complete`): a montagem nova (`/var/lib/postgresql`) com o `PGDATA`
  antigo (`/var/lib/postgresql/data/pgdata`) inicializa em
  `<volume>/data/pgdata`; a montagem nova sem `PGDATA` inicializa no padrão
  da imagem 18, `<volume>/18/docker`. Nos dois casos o banco de verdade fica
  intacto em `<volume>/pgdata`: corrija e suba de novo.
- **No servidor, com o arquivo novo, nada de `-p` nem `COMPOSE_PROJECT_NAME`**:
  os dois passam por cima do `name:` do arquivo. Nunca mude o
  `PROD_POSTGRES_VOLUME` depois do primeiro deploy (outro nome é outro banco).

## [2.5.0] — 2026-11-14

Versão menor, sem quebra de assinatura: a regra pública "a conta opera"
(`Account::isOperational()`, em `twstec/kit-accounts`), que o `ResolveTenant`
passa a usar no lugar da expressão própria (mesmo comportamento, mesma
recusa muda), e a correção da CVE-2026-128083 no lock do starter React
(`laravel/framework` 13.40.0). Sem migration e nenhum arquivo de starter
obrigatório para aplicar à mão em projeto já criado: o caso novo do
`ResolveTenantTest` (Livewire) é opcional; o lock do starter React só importa
a quem quiser alinhar o `composer.lock` do projeto (`composer update
laravel/framework`). Atualize todos os pacotes `twstec/*` juntos.

### Adicionado

- **Regra pública "a conta opera" (`twstec/kit-accounts`).**
  `Account::isOperational()` responde se a conta pode operar: a conta
  responde pelo dono, e o dono precisa existir, ser uma pessoa do kit
  (`AuthUser`), estar ativo e não ter a confirmação de e-mail pendente
  (respeitando `auth.email_verification.required`). É a regra que a API já
  aplicava dentro do `ResolveTenant`, agora única e pública: o middleware a
  usa, com o mesmo comportamento e a mesma recusa muda, e o aplicativo que
  precisar saber se a conta opera chama o método em vez de repetir a
  expressão. Sem quebra, sem migration e nenhum arquivo de starter obrigatório; o
  caso novo do `ResolveTenantTest` (Livewire) é opcional.
  Ver [Tenancy](docs/tenancy.md#a-conta-opera).

## [2.4.0] — 2026-11-13

Versão menor, sem quebra de assinatura: limites da API por conta (cota por
janela, rajada, concorrência e limite opcional por rota, com `RateLimit-*` e
códigos próprios; o `/admin` muda por conta e o dono só baixa — desligados
por padrão), cabeçalhos de contexto na impressão da idempotência, regras que
impedem a exclusão de um projeto (e o 409 no lugar do 500 quando um registro
ainda aponta para ele), o código público do projeto no corpo do webhook, a
suíte de testes sem gravar em `storage/logs` e a mitigação da
CVE-2026-115560 no PHP das imagens. Uma migration nova (accounts) e arquivos
de starter (controllers/componentes de projetos e da conta, rotas, testes,
`phpunit*.xml`, `.ini` do PHP, `.env.example`) para aplicar à mão em projeto
já criado — ver a lista no fim desta seção. Atualize todos os pacotes
`twstec/*` juntos.

### Adicionado

- **Cabeçalhos de contexto na impressão da idempotência
  (`twstec/kit-foundation`).** Uma lista de cabeçalhos entra no hash da
  requisição: a mesma `Idempotency-Key` com o mesmo corpo e outro valor num
  deles (ou o cabeçalho ausente) é recusada com o mesmo `422`
  `idempotency_key_reused` do corpo diferente, sem executar. Global por
  `IDEMPOTENCY_FINGERPRINT_HEADERS` (`idempotency.fingerprint_headers`, ex.:
  `X-Project`) e por rota com `headers=X-Project|X-Outro` ou
  `HandleIdempotencyKey::using(headers: [...])`, que se soma à global. Nome
  inválido é erro de montagem. Sem lista (o padrão), a forma canônica é
  exatamente a de antes. `RouteIdempotency::of()` expõe `headers` e
  `fingerprintHeaders()`; `RequestFingerprint::hash()`/`canonical()` aceitam
  a lista como segundo parâmetro (opcional).
- **Regras que impedem a exclusão de um projeto (`twstec/kit-accounts`).** O
  aplicativo registra regras (`Tenancy\Contracts\ProjectDeletionCheck`, que
  devolvem `Deletion\DeletionImpediment` com código e motivo traduzido) em
  `accounts.projects.deletion_checks` ou em código
  (`Tenancy\Deletion\ProjectDeletionImpediments::register()`: instância,
  classe ou Closure). O `ProjectService::delete()` pergunta a todas antes de
  o projeto sair; havendo impedimento, nada sai e sobe
  `Tenancy\Exceptions\ProjectDeletionRefusedException` (409): na API v1,
  `409 project_deletion_refused` com o motivo; nas telas dos dois starters,
  o motivo no lugar do aviso de sucesso e `project.deleted` `denied` na
  trilha (`AccountResourceGuard::projectDeletionRefused()`).
- **Código público do projeto no corpo do webhook (`twstec/kit-webhooks`).**
  O topo do corpo ganha `project_codigo_publico` (`PRJ-…`) ao lado de
  `project` (o uuid, que continua). Sem projeto, os dois saem `null`.

- **Limites da API por conta (`twstec/kit-accounts`, `twstec/kit-admin`).**
  Desligados por padrão (`API_LIMITS_ENABLED`). Ligados, cada conta (todas
  as chaves somam) tem **cota por janela** (25.000 a cada 12 h, janela
  aberta na primeira requisição), **rajada** (1.000/min) e
  **concorrência** (50 em andamento; a vaga volta no fim, também na falha,
  e vence sozinha em `API_LIMITS_CONCURRENCY_LEASE_SECONDS`), contadas no
  Redis com operação atômica. O replay de uma `Idempotency-Key` conta. Toda
  resposta autenticada leva `RateLimit-Limit`/`-Remaining`/`-Reset`; as
  recusas saem no envelope com `Retry-After` e código próprio:
  `429 api_quota_exceeded`, `api_burst_exceeded`,
  `api_concurrency_exceeded`; Redis fora do ar, `503
  api_limits_unavailable` (falha fechada, como os demais limites). Limite
  opcional por rota, por conta: `api.route-limit:<máx>,<seg>` →
  `429 api_route_limit_exceeded`. Valores por conta: o `/admin` sobe ou
  baixa (ação "Limites da API" no detalhe da conta, permissão
  `accounts.set_api_limits`, trilha `account.api_limits_changed`); o dono
  da conta só baixa, na página da conta dos dois painéis
  (`Account\Actions\ChangeApiLimits`, habilidade
  `accounts.api-limits.reduce`). Vale o menor. Regra em
  `Tenancy\Limits\ApiLimits`; docs em `docs/api.md` ("Limites por conta").

### Corrigido

- **Exclusão de projeto ainda referenciado não dá mais 500
  (`twstec/kit-accounts`).** Registro do aplicativo com chave estrangeira
  para o projeto, que nenhuma regra declarou: a exclusão roda num ponto de
  salvamento e a recusa do banco vira `409 conflict` com a mensagem
  `api_keys.projects.deletion_referenced` (nas telas, a mesma mensagem), sem
  deixar abortada a transação de quem chamou; o log ganha
  `accounts.projects.deletion.undeclared_reference`.
- **A suíte de testes não grava mais em `storage/logs`
  (`twstec/kit-foundation`, starters).** Nos starters, o `laravel.log` e o
  `request-AAAA-MM-DD.log` cresciam a cada rodada (dezenas de MB por dia na
  máquina de quem desenvolve). O canal `request_log` ganha o descarte
  (`REQUEST_LOG_DISCARD=true`, que só vale com `APP_ENV=testing` — fora dos
  testes a variável é ignorada e o canal grava como sempre) e o
  `phpunit.xml`/`phpunit.pgsql.xml` dos starters liga o descarte e manda o
  canal padrão para `null`. Os eventos de log continuam saindo
  (`Log::spy`, `Log::listen`). `RequestLogChannel::fileDefinition()` dá o
  canal de arquivo a quem precisa testá-lo; `discardDefinition()` e
  `discards()` dizem o que vale nos testes.

### Segurança

- **PHP das imagens sem o progresso de upload da sessão (CVE-2026-115560).**
  Os `.ini` de desenvolvimento e de produção dos dois starters
  (`docker/php/php-dev.ini`, `docker/php/php-prod.ini`) ganham
  `session.upload_progress.enabled = 0` — a mitigação oficial de uma RCE do
  PHP ainda sem correção (o 8.4.27 não corrige;
  https://seclists.org/oss-sec/2026/q4/359). Nenhum efeito no Laravel, que
  não usa a sessão nativa do PHP. Conferido nas quatro imagens construídas
  (`ini_get` devolve `"0"`; a imagem oficial do PHP, sem o `.ini`, devolve
  `"1"`) e travado em `tests/Feature/Architecture/ProductionDockerFilesTest.php`.

### Aplicar à mão em projeto já criado (arquivos de starter não chegam pelo Composer)

Atualize todos os pacotes `twstec/*` juntos (`composer update 'twstec/*'`)
e rode `php artisan migrate`: **há uma migration nova** (`twstec/kit-accounts`,
`2026_11_15_000001_add_api_limits_to_accounts_table` — seis colunas nulas
em `accounts`; nada muda para as contas existentes). As telas de projetos
(views do foundation) já mostram a recusa; para a recusa chegar a elas:

- **Starter React:** `app/Http/Controllers/Panel/ProjectsController.php` —
  o `destroy()` captura `ProjectDeletionRefusedException`, grava a recusa
  (`$this->guard->projectDeletionRefused(...)`) e volta para
  `panel.projects` com `withErrors(['project' => motivo])`. Teste:
  `tests/Feature/Panel/ProjectsTest.php`.
- **Starter Livewire:** `app/Livewire/Projects/Index.php` — o
  `removeProject()` captura a mesma exceção, grava a recusa, fecha a
  confirmação e faz `addError('project', motivo)`. Testes:
  `tests/Feature/Panel/ProjectsTest.php` e
  `tests/Feature/Tenancy/ProjectsTest.php`.
- Sem esses dois arquivos, a exclusão recusada sai como a página de erro
  `409` em vez do motivo na tela — e nada é apagado.
- **`.env.example` dos dois starters:** `IDEMPOTENCY_FINGERPRINT_HEADERS`
  (vazia; o arquivo só documenta).
- **Quem publicou o `config/idempotency.php`:** acrescente
  `fingerprint_headers` (sem ele, a lista é vazia). **Quem tem
  `config/accounts.php`:** a chave nova `projects` vem do pacote; só
  acrescente se for declarar regras ali.
- **Atenção a quem consome os webhooks:** o corpo ganha um campo no topo.
  Receptor que valida o esquema recusando campo desconhecido precisa aceitá-lo.
- **Limites da API — página da conta.** As views do foundation já têm a
  seção (só aparece quando a tela manda os dados). Para ela aparecer:
  - **Starter React:** `app/Http/Controllers/Panel/AccountController.php`
    — o `show()` passa `'apiLimits' => ApiLimitsPanel::for($account)` e o
    método novo `apiLimits()` valida e chama `ChangeApiLimits`; a rota
    `PATCH account/api-limits` (`panel.account.api-limits`) em
    `routes/web.php` e o nome dela em `app/Support/FrontRoutes.php`. Teste:
    `tests/Feature/Accounts/AccountPageTest.php`.
  - **Starter Livewire:** `app/Livewire/Account/Show.php` — a propriedade
    `apiLimitValues`, o `fillApiLimits()` no `mount()`, o método
    `saveApiLimits()` e `'apiLimits' => ApiLimitsPanel::for($account)` no
    `render()`. Teste: `tests/Feature/Accounts/AccountPageTest.php`.
  - Sem esses arquivos, os limites valem do mesmo jeito (API e `/admin`);
    só o dono não tem onde baixá-los.
- **`.env.example` dos dois starters:** o bloco `API_LIMITS_*`.
- **CVE-2026-115560 — `docker/php/php-dev.ini` e `docker/php/php-prod.ini`:**
  acrescente `session.upload_progress.enabled = 0` (com o comentário do
  starter) e **reconstrua as imagens** (`docker compose build` no
  desenvolvimento; a de produção na próxima publicação) — o container que já
  está de pé segue com o `.ini` antigo. O teste do starter que trava a
  diretiva está em `tests/Feature/Architecture/ProductionDockerFilesTest.php`.
- **Testes sem log em arquivo — `phpunit.xml` e `phpunit.pgsql.xml`:**
  acrescente, junto das outras variáveis forçadas, `LOG_CHANNEL=null` e
  `REQUEST_LOG_DISCARD=true` (cada uma como `<env … force="true"/>` e
  `<server … force="true"/>`, como no starter). Sem elas, a suíte continua
  gravando em `storage/logs`. Teste que conferia o arquivo do `request_log`
  mudando só o `path` do canal passa a declarar o canal inteiro:
  `[...RequestLogChannel::fileDefinition(), 'path' => $temporario]` (no
  starter Livewire, `tests/Feature/Security/CardNumberRedactionTest.php`).
  A prova nova: `tests/Feature/Logging/TestRunWritesNoLogFilesTest.php` (os
  dois starters).
- **Quem publicou o `config/api_keys.php`:** a chave nova `limits` vem do
  pacote; só copie se for mudá-la ali (prefira as variáveis do `.env`).
- **Quem publicou o `config/admin.php`:** a permissão nova
  `accounts.set_api_limits` já está no papel dono (`*`); dê a outro papel
  se ele também deve mudar limites.
- **Atenção ao ligar `API_LIMITS_ENABLED`:** o Redis passa a ser
  dependência de toda requisição autenticada da API (fora do ar → 503), e
  quem integra recebe `RateLimit-*` e os 429 novos; o `throttle:api` por
  chave (`RATE_LIMIT_API`, 60/min) continua valendo à parte — suba-o se a
  rajada por conta deve ser o teto que vale.
- **Atenção ao ligar `IDEMPOTENCY_FINGERPRINT_HEADERS` numa rota em uso:** a
  repetição de uma chave criada antes da mudança recebe `422` (nunca um
  replay errado); as chaves vencem em `IDEMPOTENCY_TTL_HOURS`.

## [2.3.0] — 2026-11-13

Versão menor, sem quebra de assinatura: chaves de API presas à sessão web
(revogadas na hora em qualquer fim de sessão, que vira o evento
`SessionsEnded`), validade escolhida e confirmação da criação por ambiente
nas telas de chaves, todo evento de webhook gravado com ou sem endpoint (e
`{}` que continua `{}`), código próprio em respostas 5xx da API e
Referrer-Policy mais restrita por rota. Uma migration nova (accounts) e
arquivos de starter (controller/componente de chaves, testes, `.env.example`,
`prod.conf` do nginx) para aplicar à mão em projeto já criado — ver a lista
no fim desta seção. Atualize todos os pacotes `twstec/*` juntos.

### Adicionado

- **Fim de sessão por qualquer caminho vira um evento (`twstec/kit-auth`).**
  `Events\SessionsEnded` sai na hora no logout, em "sair dos outros
  aparelhos", na troca de senha ou do segundo fator (na própria sessão:
  todas menos a de quem trocou; por redefinição, `/admin` ou comando: todas),
  na conta que deixa de estar ativa (bloqueio do `/admin`) e na sessão
  derrubada pelo `EnsureSessionIsCurrent`, com o motivo
  (`Enums\SessionEndReason`: `logout`, `other_devices`,
  `credentials_changed`, `account_deactivated`, `administrative`,
  `expired`). `Sessions\SessionBinding` dá a cada sessão uma referência
  estável (SHA-256 de um valor aleatório guardado nela; não é o id e não abre
  nada). Encerramento próprio do aplicativo dispara o mesmo evento
  (`SessionsEnded::allExcept($user, null, SessionEndReason::Administrative)`).
  Ver `docs/autenticacao.md`, "Fim de sessão".
- **Confirmação só por código (`twstec/kit-auth`).** Caso novo
  `VerificationPurpose::CodeConfirmation`: família de códigos à parte, com o
  e-mail da confirmação de segurança, que nunca vira token de ação sensível.
- **Chaves de API de sessão (`twstec/kit-accounts`).**
  `ApiKeyService::createForSession($user, $session, $dados, $prova)` cria a
  chave presa à sessão web de quem cria: fora da lista do painel, do `/admin`,
  das métricas e do `GET /api/v1/api-keys` (escopo global
  `Scopes\SessionKeyScope`; `ApiKey::withSessionKeys()`/`onlySessionKeys()`
  para vê-las), com escopos, projetos, validade e trilha como qualquer
  chave. É revogada **na hora** quando a sessão termina (`SessionsEnded`),
  recusada quando a sessão vence por inatividade (`SESSION_LIFETIME`; a
  sessão é marcada como vista no grupo `web` pelo `TouchSessionApiKeys`) e
  apagada pela rotina `api-keys:prune-session-keys`, agendada pelo pacote. Cada
  revogação gera o evento `ApiKeys\Events\SessionApiKeysRevoked`
  (`userId`, `reason`, `apiKeyUuids`) e a linha `api_keys.session_keys.revoked`
  no `request_log`. Chave criada pela API com uma chave de sessão nasce
  presa à mesma sessão. Migration nova (`session_binding`, `session_seen_at`
  em `api_keys`); o recurso da API ganha `session_bound`. Configuração
  `api_keys.session_keys` (`API_KEYS_SESSION_TOUCH_SECONDS`,
  `API_KEYS_SESSION_KEYS_PRUNE_SCHEDULE`).
- **Confirmação da criação de chave por ambiente (`twstec/kit-accounts`).**
  `ApiKeys\Confirmation\ApiKeyCreationConfirmation` (`sendCode()`,
  `confirm()` → prova de uso único `ApiKeyCreationConfirmed`) segue
  `api_keys.creation_confirmation`: em `live`, senha de transação + código,
  **sempre** (outro valor impede a inicialização); em `test`, por padrão só o
  código por e-mail (`API_KEYS_TEST_CREATION_CONFIRMATION`, que aceita
  voltar a `transaction_password_and_code`). Rotação e as rotas da API v1 com
  `sensitive.token` continuam com a ação sensível completa.
- **Validade escolhida na criação (`twstec/kit-accounts`, telas dos dois
  starters).** Sem validade, N horas ou N dias, com as regras e o cálculo de
  `ApiKeys\Support\ApiKeyExpiry` e os tetos `API_KEYS_EXPIRY_MAX_HOURS`
  (720) e `API_KEYS_EXPIRY_MAX_DAYS` (3650). A API v1 continua recebendo
  `expires_at`.

- **Código próprio em respostas 5xx da API (`twstec/kit-foundation`).** A
  exceção que implementa `Http\Exceptions\Contracts\ProvidesServerErrorCode`
  (por exemplo, uma `HttpException(503)` com o código
  `provider_not_configured`) leva o código dela no envelope de erro, com a
  mensagem `api.errors.<code>` do aplicativo ou a genérica — nunca a
  mensagem da exceção; código fora de `^[a-z][a-z0-9_]{0,63}$` vira o
  genérico. Exceção não tratada continua `server_error`/`service_unavailable`.
- **Referrer-Policy mais restrita por rota (`twstec/kit-foundation`).**
  Middleware `referrer.policy:<política>` (ou o cabeçalho na própria
  resposta): o `SecurityHeaders` mantém a política da rota só se ela não for
  mais frouxa que a padrão em nenhum caso (`Security\ReferrerPolicy`); mais
  frouxa, não comparável ou desconhecida, vale a padrão. Política
  desconhecida no middleware é erro de programação.
- **Retenção dos eventos de webhook sem entrega (`twstec/kit-webhooks`).**
  `WEBHOOKS_PRUNE_DAYS_WITHOUT_DELIVERIES` (vazio = `WEBHOOKS_PRUNE_DAYS`),
  `--days-without-deliveries` no `webhooks:prune` e o lote do expurgo
  `WEBHOOKS_PRUNE_BATCH` (500).

### Alterado

- **Todo evento de webhook é gravado (`twstec/kit-webhooks`).** Sem endpoint
  que o assine, `Webhooks::dispatch()` grava o evento do mesmo jeito, sem
  entrega nem fila, para consulta; com endpoint, nada muda (entrega, tentativas
  com requisição e resposta). O retorno passa a ser sempre o evento
  (`WebhookEvent`, antes `?WebhookEvent` — `null` quando ninguém assinava); o
  `uuid` dele é o id do `X-Webhook-Id`.

- **Telas de chaves (`twstec/kit-foundation`, controller React e componente
  Livewire dos starters).** O formulário de criação troca a data de validade
  pela escolha "sem validade / horas / dias"; a criação segue a política do
  ambiente — em `test`, o modal da confirmação vem só com o envio do código
  ("enviar outro código" manda outro na hora). As telas do foundation
  continuam funcionando com o controller/componente anterior (sem
  `expiryOptions`, voltam à data e à senha + código): atualizar o pacote sem
  aplicar os arquivos de starter não quebra a tela.
- **Testes dos starters que criam chave pelo painel** passam a dizer o
  ambiente (`api_keys.environment`) e a mandar `expiry_unit`.

### Corrigido

- **Objeto vazio no corpo do webhook (`twstec/kit-webhooks`).** `{}` (um
  `stdClass`, inclusive aninhado) chegava ao receptor como `[]`; agora o corpo
  é lido no envio com os objetos preservados
  (`WebhookEvent::payloadForDelivery()`), e o corpo inteiro vazio sai
  `"data": {}`. Listas seguem listas.
- **Nginx de produção dos starters repassa a Referrer-Policy da resposta.**
  O `add_header` fixo da borda somava um segundo cabeçalho e o navegador
  ficava com ele, desfazendo a política mais restrita da rota.

### Aplicar à mão em projeto já criado (arquivos de starter não chegam pelo Composer)

Atualize todos os pacotes `twstec/*` juntos (`composer update 'twstec/*'`)
e rode `php artisan migrate` (migration nova do accounts). Depois, para ter a
escolha da validade e a confirmação por ambiente nas telas:

- **Starter React:** `app/Http/Controllers/Panel/ApiKeysController.php`
  (manda `expiryOptions` e `creationRequiresTransactionPassword`; `code()` e
  `store()` pela `ApiKeyCreationConfirmation`; valida `expiry_unit`/
  `expiry_amount` pela `ApiKeyExpiry`). Testes:
  `tests/Feature/Panel/ApiKeysTest.php`,
  `tests/Feature/Panel/ResourceDeniedTrailTest.php` e
  `tests/Feature/Inertia/SharedPropsTest.php` (mandam `expiry_unit`) e o
  E2E `tests/e2e/support/flows.ts` (confirmação sem o campo da senha).
- **Starter Livewire:** `app/Livewire/ApiKeys/Index.php` (propriedades
  `expiryUnit`/`expiryAmount` no lugar de `expiresAt`; a criação confirmada
  pela `ApiKeyCreationConfirmation`, a rotação segue no trait
  `ConfirmsSensitiveAction`, que **não muda**). Testes:
  `tests/Feature/Panel/ApiKeysTest.php`, a trava
  `tests/Unit/Architecture/AccountIsolationTest.php` (o modo sistema
  revisado de `SessionApiKeys` e a exceção `withoutGlobalScope(SessionKeyScope::class)`
  — **sem ela a trava reprova o aplicativo** depois do `composer update`) e o
  E2E `tests/e2e/api-key-scopes.spec.js`.
- **`.env.example` dos dois starters:** `API_KEYS_TEST_CREATION_CONFIRMATION`
  (comentada), `API_KEYS_EXPIRY_MAX_HOURS`, `API_KEYS_EXPIRY_MAX_DAYS`,
  `API_KEYS_SESSION_TOUCH_SECONDS`, `API_KEYS_SESSION_KEYS_PRUNE_SCHEDULE`,
  `WEBHOOKS_PRUNE_DAYS_WITHOUT_DELIVERIES` (comentada) e
  `WEBHOOKS_PRUNE_BATCH` (todas têm padrão no config; o arquivo só
  documenta).
- **`docker/nginx/prod.conf` dos dois starters:** o `map
  $upstream_http_referrer_policy $kit_referrer_policy` no topo, `add_header
  Referrer-Policy $kit_referrer_policy always;` no lugar do valor fixo e
  `fastcgi_hide_header Referrer-Policy;` no `location` do PHP — sem isso, a
  política mais restrita de uma rota não chega ao navegador em produção.
  Reconstrua a imagem do nginx. Teste: `tests/Feature/Architecture/ProductionDockerFilesTest.php`.
- **Quem publicou o `config/webhooks.php`:** acrescente
  `prune.days_without_deliveries` e `prune.batch` (sem eles, valem os padrões
  do pacote).
- **Atenção ao volume de webhooks:** depois do `composer update`, todo evento
  disparado é gravado — com ou sem endpoint. Ajuste
  `WEBHOOKS_PRUNE_DAYS_WITHOUT_DELIVERIES` se o aplicativo dispara muito sem
  endpoints. Código que conferia `Webhooks::dispatch(...) === null` para saber
  se havia endpoint passa a nunca entrar nesse ramo (consulte
  `$evento->deliveries()->exists()`).
- **Quem publicou o `config/api_keys.php`** (`--tag=accounts-config`):
  acrescente os blocos `expiry`, `creation_confirmation` e `session_keys`
  (ou publique de novo); sem eles valem os padrões do pacote — em `test`, o
  `code`.
- **Atenção ao ambiente `test`:** com o `.env` em `API_KEYS_ENVIRONMENT=test`,
  criar chave pelo painel passa a pedir só o código. Teste do aplicativo que
  confere o fluxo com a senha de transação precisa fixar
  `api_keys.environment=live` (ou `API_KEYS_TEST_CREATION_CONFIRMATION=transaction_password_and_code`).

## [2.2.0] — 2026-11-12

Versão de segurança e auditoria, sem quebra: PHP 8.4.27 nas imagens,
máscara dos logs estendida pelo aplicativo, quem fez e por onde em cada
linha da trilha de requisições, e webhooks recebidos que não se perdem com
a fila fora do ar. Duas migrations novas (foundation e webhooks) e
arquivos de starter (Dockerfile, `.env.example`) para aplicar à mão em
projeto já criado. Atualize todos os pacotes `twstec/*` juntos.

### Adicionado

- **Máscara do aplicativo nos logs (`twstec/kit-foundation`, #122).** O
  aplicativo acrescenta, em `security.redaction`, os nomes de campo
  (`SECURITY_REDACTION_KEYS`), sufixos (`SECURITY_REDACTION_SUFFIXES`) e
  expressões (`patterns`, só no arquivo) do domínio dele; a instância do
  contêiner (`Redactor::fromConfig()`) vale na trilha de requisições, nas
  chamadas de saída, na auditoria, nos webhooks e nos logs de arquivo. O que
  o kit mascara nunca sai da lista. Expressão inválida ou nome vazio derruba
  o boot. Por padrão passam a ser mascarados também telefone, nascimento,
  nome da mãe, conta bancária e chave Pix (por nome de campo). Nome de campo
  em camelCase, como vem das APIs de provedor (`mobilePhone`, `apiKey`),
  vale como o snake_case.
- **Quem, por onde e com quais cabeçalhos na trilha (`twstec/kit-foundation`,
  `twstec/kit-accounts`, #121).** `request_logs` ganha `actor_type`
  (pessoa, chave de API, sistema, anônimo), `actor_uuid` (nunca o id
  interno), `api_key_uuid`, `session_ref` (HMAC do id da sessão, nunca o
  id), `route_name`, `ip_chain` (item forjado vira `[invalid]`),
  `forwarded_trusted` e `headers` — lista fechada (`REQUEST_LOG_HEADERS`),
  redigida, sem credencial mesmo listada. Migration nova no foundation; o
  middleware de chave de API do accounts informa a chave usada. **Atualize
  os pacotes `twstec/*` juntos** (`composer update 'twstec/*'`).
- **Webhooks recebidos esperam a fila voltar (`twstec/kit-webhooks`, #120).**
  Comando `webhooks:requeue-inbound`, agendado a cada minuto
  (`WEBHOOKS_INBOUND_REQUEUE_SCHEDULE`, `_AFTER`, `_BATCH`), e coluna
  `queued_at` (migration nova; os registros existentes contam como já
  postos na fila).

### Alterado

- **Aviso autêntico gravado é sempre `202` (#120).** Com a fila fora do ar,
  o registro não é mais apagado nem a resposta é `503` (o provedor
  interrompia a fila do endereço depois de falhas seguidas): fica `received`
  esperando a fila, com o corpo cifrado quando a fonte não o guarda (apagado
  ao processar), e a rodada agendada — ou um reenvio do provedor — o põe na
  fila uma vez. Com fila `sync`, falha do handler responde `202` e leva o
  registro a `failed`, como na fila assíncrona.

### Segurança

- **Segredos de provedor em texto livre não chegam aos logs (#114).** Chaves
  de API do próprio kit (com o prefixo do produto), chaves do Asaas, da
  Stripe (inclusive `whsec_`), tokens do GitHub, chaves da AWS,
  JWT, `Bearer`/`Basic` e blocos PEM são mascarados em qualquer texto
  (mensagem de exceção, corpo de resposta), e o log de arquivo mascara o
  contexto por nome de campo, não só o cartão.

- **Imagem base do PHP 8.4.27 (#123).** O PHP 8.4.27 (21/10/2026) corrige
  execução remota de código sem autenticação no tratamento de `multipart`
  (CVE-2026-109618), alcançável a partir de qualquer rota. Os Dockerfiles dos
  starters (`php:8.4.27-fpm-alpine`) e do instalador (`php:8.4.27-cli`), a
  plataforma do Composer (`config.platform.php`) dos pacotes e dos starters e
  o `content-hash` dos `composer.lock` passam a 8.4.27. **Arquivo de starter:
  não chega pelo Composer** — em projeto já criado, troque à mão o `FROM` do
  `docker/php/Dockerfile` e o `config.platform.php` do `composer.json`, rode
  `composer update --lock` e reconstrua as imagens (`docker compose build
  --pull`; recriado o `app`, reinicie o `nginx`, que guarda o endereço do
  container antigo).

## [2.1.0] — 2026-11-07

Primeira versão menor da 2.x: chegam os **webhooks de entrada** no
`twstec/kit-webhooks`, para receber avisos de provedores (pagamento,
mensageria) com verificação de assinatura, janela de tempo, deduplicação
no banco e fila. Nada muda para quem não declara fontes.

### Adicionado

- **Webhooks de entrada (`twstec/kit-webhooks`, #75).** O aplicativo declara
  uma **fonte** por provedor — nome, verificador, handler — em
  `webhooks.inbound_sources` (ou pelo código, `InboundWebhooks::register`) e
  recebe em `POST /webhooks/inbound/<fonte>` (prefixo em
  `WEBHOOKS_INBOUND_PATH`), fora do grupo `web` (sem sessão, cookie nem
  CSRF), com limite por fonte e IP. Cada requisição passa por: fonte
  conhecida (senão 404) → allowlist de IP da fonte, IPv4 e IPv6, sobre o
  `ip()` com os proxies confiáveis do kit (403) → tamanho do corpo (413) →
  **verificação sobre o corpo cru**, antes de qualquer decodificação (401,
  sem dizer o motivo — ele vai só para o log interno) → leitura do evento
  (400) → **deduplicação no banco** por (fonte, id do evento), com `UNIQUE`
  e `INSERT … ON CONFLICT DO NOTHING` (200 `duplicate` na repetição, sem
  reprocessar) → fila (202; com a fila fora do ar, 503 e o registro
  desfeito, para o provedor reenviar).
  - **Verificadores plugáveis** (`Inbound\Contracts\Verifier`), sem nome de
    provedor no núcleo: `header_token` (segredo fixo em cabeçalho, com
    prefixo opcional), `hmac` (algoritmo, cabeçalho, prefixo, hex ou
    base64, formatos `plain`, `keyed` — `t=…,v1=…` — e `versioned`, conteúdo
    assinado configurável com `{id}`, `{timestamp}` e `{body}`, carimbo em
    segundos ou milissegundos), `standard_webhooks` e `public_key` (RSA ou
    EC por `openssl_verify`, PEM no texto ou `file://`). Todos comparam em
    tempo constante, aceitam mais de um segredo/chave vigente (rotação),
    recusam sem segredo configurado e, com carimbo, recusam fora da janela
    (`WEBHOOKS_INBOUND_TOLERANCE_SECONDS`, padrão 5 min, velho e futuro).
    Classe própria do aplicativo entra pelo nome em `verifier.driver`.
  - **O handler** (`Inbound\Contracts\InboundWebhookHandler`) recebe na fila
    só o evento verificado e não duplicado, como objeto de valor
    (`Inbound\InboundEvent`: fonte, id, tipo, ocorrido em, payload
    decodificado, recebido em, uuid do registro, tentativa). O id, o tipo e
    a data saem do corpo JSON pelos caminhos de `event` (ou de cabeçalho);
    sem id, vale o id assinado pelo esquema ou o hash do corpo. Outro
    formato de corpo: um `EventParser` próprio.
  - **Fila:** o job `ProcessInboundWebhook` vai cifrado (`ShouldBeEncrypted`)
    e é idempotente — reserva o registro com troca condicional antes de
    chamar o handler, tenta de novo com `tries`/`backoff` da fonte (padrão 5
    tentativas: 10 s, 1 min, 5 min, 30 min) e marca `failed` no fim; um
    reenvio do provedor com o mesmo id põe um evento `failed` na fila de
    novo, uma vez.
  - **Corpo fora de log e trilha:** o prefixo da rota entra sozinho nos
    caminhos de corpo assinado do filtro de ataques
    (`security.validation.signed_body_paths`), mesmo com a chave
    `validation` escrita pelo aplicativo; o log do pacote leva só fonte,
    motivo, IP e ids, passado pelo `Redactor`; a falha do handler grava só a
    classe da exceção. O corpo não fica no banco por padrão (viaja só no
    job); com `store_payload`, fica cifrado e o `webhooks:prune-inbound`
    (agendado, `35 4 * * *`) o apaga em 7 dias e o registro de deduplicação
    em 30 (`WEBHOOKS_INBOUND_PAYLOAD_RETENTION_DAYS`,
    `WEBHOOKS_INBOUND_RETENTION_DAYS`).
  - Tabela nova `webhook_inbound_events` (migration do pacote; sem
    `account_id` — o registro é do recebimento, quem liga o evento à conta é
    o handler). O pacote passa a declarar `ext-openssl`.
  - Testes: cada verificador (válido, inválido, sem cabeçalho, carimbo
    velho e futuro, rotação), a rota inteira, a corrida entre a verificação
    e o INSERT, a fila cifrada, que o corpo e o token não aparecem em log nem
    na trilha, a retenção; e, no starter Livewire contra o PostgreSQL, o
    mesmo evento quatro vezes ao mesmo tempo em processos separados,
    processado uma vez. Documentação em
    [webhooks de entrada](docs/webhooks-entrada.md).

## [2.0.0] — 2026-11-06

Primeira versão estável da 2.x. O kit deixa de ser código copiado para o
projeto e vira pacotes `twstec/kit-*` versionados: o projeto guarda só o que
personaliza (`kit:overrides`), confere o que mudou entre versões
(`tws:upgrade --check`) e escolhe interface (React ou Livewire), módulos,
banco (PostgreSQL ou SQLite) e Redis na criação. Validado criando projetos do
zero no Linux, no Windows e no macOS e num projeto real feito sobre o kit.
De uma 1.x para a 2.0: [Atualização](docs/atualizacao.md). As mudanças de
cada beta estão nas seções abaixo; o que ficou para depois, no
[roteiro](docs/roadmap.md). A partir daqui a 2.x segue o SemVer.

### Documentação

- **Linguagem e comandos da versão estável:** README, CONTRIBUTING, `docs/`,
  READMEs dos pacotes e dos starters passam a usar `~2.0` (sem `@beta`) em
  `composer create-project`, `laravel new --using` e `composer require`, e
  perdem o aviso de beta público e as notas "durante o beta" (inclusive a de
  requerer o `twstec/kit-foundation` com `@beta` junto do instalador). O
  README diz que a 2.x segue o SemVer, e o [roteiro](docs/roadmap.md) passa
  a descrever o escopo que entrou na 2.0.0 e o que ficou para depois. As
  restrições publicadas não mudam de lugar: o `composer.json` do monorepo
  segue em `2.x-dev`, e o `prepare-composer.php` grava `^2.0` quando a tag é
  estável (e `^2.0@beta` só numa pré-release).

### Corrigido

- **UUIDs corrompidos na auditoria e no log:** a máscara de número de
  cartão do `Redactor` (foundation) pegava os grupos só de dígitos de um
  UUID emendados pelos hífens (`…-9492-611262858b78` → `…-****-*****2858b78`)
  quando eles passavam no Luhn, e a auditoria gravava o identificador
  corrompido (achado num teste do pacote de webhooks que falhava ao acaso).
  Trechos com forma de UUID passam intactos; cartão em texto livre, mesmo
  ao lado de um UUID, continua mascarado.
- **Teste do modo sistema no `/admin` do starter Livewire falhava ao
  acaso:** a busca das chaves de API também procura no e-mail de quem é dono
  e de quem criou a chave, e o e-mail aleatório da Faker em pt-BR (o locale
  do `.env` do projeto criado) às vezes contém "bruno" — a "Chave da Ana"
  aparecia legitimamente na busca por "Bruno". O teste passa a criar as duas
  pessoas com e-mails fixos; a busca continua provando o filtro e o modo
  sistema pelo endpoint do Livewire. Os `composer.lock` dos dois starters
  passam do Filament 5.8.4 para o 5.11.1, a versão que um projeto novo
  recebe.

### CI

- **Simulação da instalação publicada na versão estável:** o padrão do
  `simulate-install.sh` passa de `2.0.0-beta.1` para `2.0.0`, e a
  conferência da restrição do projeto criado segue a versão simulada (`^2.0`
  na estável; `^2.0@beta`, `@RC`… numa pré-release). O workflow manual de
  Windows e macOS usa `~2.0` e monta os ZIPs da branch como `2.999.999`.

## [2.0.0-beta.23] — 2026-11-06

Correções achadas usando o kit num projeto novo e criando projetos no
Windows e no macOS: `scripts/verificar` verde no projeto recém-criado e
depois da primeira tela personalizada, README próprio no projeto criado
(#104), suíte do projeto verde no Windows (#101), pasta `kit-setup/` que
sobrava no Windows, coluna "Código" do `/admin` e modo sistema nos testes do
`/admin` do React; comandos com `~2.0@beta` (o PowerShell perde o `^`) e
workflow manual que cria projetos no Windows e no macOS.

### Documentação

- **Lacunas achadas criando um projeto novo** (React, pelo caminho só com o
  Docker): o instalador troca tudo o que há na pasta, inclusive o `.git` de
  um `git clone` do `twstec/kit` — o projeto nasce sem git (`git init`
  depois); como pôr a tela própria no menu do starter React (`Navigation`,
  `FrontRoutes`, `FrontTranslations` e os ícones que o `nav-icon.tsx` do kit
  conhece); e como mostrar o upload de uma conta numa página pública, sem
  login (modo sistema para achar o registro, URL assinada na conta dele). O
  comentário do `lang/pt_BR/mail.php` do React deixa de mandar para uma pasta
  de e-mails que o projeto não tem.

- **Windows: `~2.0@beta` em vez de `^2.0@beta` nos comandos**
  ([Instalação](docs/instalacao.md#criar-um-projeto-o-comando-único)): no
  PowerShell, `composer create-project "twstec/kit:^2.0@beta"` falhava
  ("Could not find package twstec/kit with version 2.0@beta") — o PowerShell
  tira as aspas ao chamar o `composer.bat`, e o `cmd` come o `^`. Os
  comandos da documentação e dos READMEs passam a usar `~`, que aceita as
  mesmas versões da 2.x. Também: o `create-project` e o `laravel new` no
  `cmd`, o `sodium` desligado no `php.ini` do Windows (uploads
  confidenciais), o que roda sem o Docker no Windows e no macOS e o que foi
  provado em cada sistema.

### Corrigido

- **Comando único no Windows:** a pasta `kit-setup/` do instalador sobrava
  vazia no projeto criado ("Não foi possível apagar … (arquivo em uso?)") —
  o PHP do Windows segura o arquivo do script principal até o fim do
  processo. O `post-create-project-cmd` do `twstec/kit` passa a incluí-lo por
  `php -r "require 'kit-setup/create.php';"`, e a pasta sai. Visto no
  workflow manual de criação de projeto no Windows e no macOS.
- **O projeto criado recebe um README próprio**, não o do starter (que se
  apresentava como espelho só-leitura do monorepo e ensinava comandos que
  falham no projeto: `scripts/preparar-dev`, `react-app`, porta 8181…). O
  instalador grava, na criação, o README do projeto (modelo
  `stubs/project-readme.md` do `twstec/kit-installer`): o nome, o endereço e
  o Mailpit do `.env`, `docker compose up -d`, `scripts/verificar`,
  `scripts/e2e`, `user:make-admin` (com o `/admin`), `kit:overrides`,
  `tws:upgrade --check`, onde personalizar e os links para a documentação do
  kit da versão instalada — de acordo com a interface, o banco e o Redis
  escolhidos. A simulação da instalação publicada passa a reprovar citação do
  monorepo também no README do projeto. O README do starter continua servindo
  ao espelho e ao Packagist (#104).
- **`scripts/verificar` vermelho no projeto criado, em uso normal:** o teste
  das telas do kit no pacote (`KitScreensTest`) reprovava o projeto em dois
  casos. (1) React: esperava o build no documento, mas com o Vite de
  desenvolvimento no ar (o serviço `vite` do `compose.yaml`, que grava o
  `public/hot`) a página aponta para ele — já no projeto recém-criado. (2)
  React e Livewire: exigia que `resources/js` (ou `resources/views`) tivesse
  exatamente os arquivos do starter, então a primeira tela nova ou cópia
  personalizada (o caminho de `docs/personalizacao.md`) derrubava a suíte.
  O teste passa a ignorar o `public/hot`, e a lista exata dos arquivos do
  starter vira um teste só do repositório do kit (`StarterOwnFilesTest`,
  fora do pacote publicado). Projeto que já existe: copie o
  `tests/Feature/Customization/KitScreensTest.php` do starter.
- **`/admin`: a coluna do código público mostrava a chave crua
  `admin.common.code`** em todas as listagens (usuários, contas, projetos,
  chaves, uploads e as telas novas do aplicativo que usam
  `AdminColumns::publicCode()`), e no detalhe da conta e do usuário. A chave
  passa a existir nos três idiomas ("Código" / "Code" / "Código"); a
  exceção que o teste de traduções do pacote abria para ela sai.
- **Starter React: tela do `/admin` testada com `Livewire::test` só via a
  conta de quem estava logado.** O `tests/Pest.php` do React não declarava o
  modo sistema para `tests/Feature/Admin` (o do Livewire declara, e a
  documentação ensina o teste da tela nova ali): a listagem de um resource
  do aplicativo saía vazia no teste. O React passa a declarar, com um teste
  que prova a listagem de todas as contas. Projeto React que já existe:
  copie o bloco `pest()->in('Feature/Admin')` do `tests/Pest.php` do starter.
- **Suíte do projeto criado no Windows** (#101): 11 testes do Livewire e 7
  do React reprovavam por defeito do teste, não do produto — caminho
  comparado com `/` contra o `\` do Windows (extensões do Larastan, telas
  do kit, isolamento por conta), `import()` do Node com o caminho `D:\…`
  (passa a ir por URL `file://`) e o cache de config do teste do backup com
  caminho absoluto `C:\…` no `APP_CONFIG_CACHE`, que o Laravel só toma por
  absoluto começando com `/` ou `\` (passa relativo à raiz do projeto, em
  `storage/framework/testing`). A conferência do bit de execução dos
  `scripts/*` vira um teste próprio, pulado só no Windows (que não tem o
  bit); no Linux e no macOS tudo continua conferido. Projeto que já existe:
  copie do starter os testes `DevelopmentEnvironmentFilesTest`,
  `E2eIsolationTest`, `BackupScheduleConfigCacheTest`, `KitScreensTest` e
  (Livewire) `AccountIsolationTest`.

### CI

- **Criação de projeto no Windows e no macOS** (workflow manual
  `instalacao-sistemas.yml`): nas máquinas do GitHub (`windows-latest` com
  PowerShell e `cmd`, `macos-latest` com bash), cria projetos com o pacote
  publicado pelo comando único e pelo `laravel new --using`, React e
  Livewire, SQLite e sem Redis, e confere os arquivos, o `.env`, `about`,
  `migrate`, o build e a suíte do projeto. Ver
  [Instalação](docs/instalacao.md).
  A suíte reprova por qualquer falha (sem a lista de exceções do Windows), e
  a entrada `fonte=branch` cria os projetos com o código da branch (ZIPs
  montados como na simulação da instalação publicada, repositório
  `artifact` na configuração global do Composer), antes de publicar.

## [2.0.0-beta.22] — 2026-11-05

Revisão antes da 2.0.0: guia de atualização da 1.x para a 2.0 e documentação
conferida contra o código; `laravel new --using` testado e documentado com as
opções que funcionam; atualizações pendentes do Dependabot aplicadas, com o
Pest 5 aceito nos pacotes.

### Documentação

- **Guia de atualização** ([Atualização](docs/atualizacao.md)): de um projeto
  da 1.x para a 2.0 (pacotes no lugar do código copiado, só o que o projeto
  sobrescreve, variáveis novas do `.env`, banco e papéis) e entre versões da
  2.0 (`kit:overrides`, `tws:upgrade --check/--diff/--record`); READMEs dos
  pacotes e dos starters e os `docs/` conferidos contra o código atual.
- **`laravel new --using` com as opções que funcionam**
  ([Instalação](docs/instalacao.md#com-o-instalador-do-laravel-laravel-new)):
  o comando simples estragava o projeto (branch de desenvolvimento,
  `DB_CONNECTION` trocado para SQLite, Pest reinstalado quebrando os testes
  do kit). Com a versão no `--using`, `--database` igual ao do kit,
  `--phpunit` e `--no-boost`, testado na 2.0.0-beta.21 com o
  `laravel/installer` 5.32.

### Dependências

- **Atualizações pendentes do Dependabot aplicadas:** pacotes e comando
  único aceitam o Pest 5 (`^4.7 || ^5.0`; suítes verdes no Pest 5.3.5 com o
  PHPUnit 13); no starter Livewire, `laravel/framework` 13.39,
  `laravel/horizon` 5.50.1, Larastan 3.14 (PHPStan 2.3) e o grupo de
  frontend (`@playwright/test` 1.64.1, `chart.js` 4.6.1, `lenis` 1.3.27,
  `three` 0.187.0, `@laravel/multiplex` 0.4.5); no CI,
  `docker/setup-buildx-action` v4, `docker/build-push-action` v7 e
  `shivammathur/setup-php` 2.40.0; no split,
  `symplify/monorepo-split-github-action` v2.4.5 — que passa a reprovar em
  erro de git, por isso a republicação de uma tag pula o espelho que já a
  tem.

## [2.0.0-beta.21] — 2026-11-05

Fecha a lista do que entra na 2.0.0: o instalador pergunta o banco
(PostgreSQL ou SQLite) e se usa Redis (#73); em produção as podas rodam com
um papel de manutenção, sem a senha do dono do banco no agendador (#65); o
projeto criado procura segredos no histórico e antes de cada commit (#33);
configurações do `/admin` com liga/desliga, opções e texto, e prefixo das
chaves de API configurável (#27); trava do E2E com endereço explícito e
Mailpit identificado pelo projeto (#39); ajudante de teste e nota de impasse
da idempotência (#40); E2E do projeto criado provado no Actions (#34).

### Atenção ao atualizar

- **Trava do E2E (#39), projeto com o Docker de desenvolvimento:** sem o
  rótulo, o E2E passa a recusar rodar. Copie do starter o `environment:
  MP_LABEL: '${COMPOSE_PROJECT_NAME}'` do serviço `mailpit` (para o
  `compose.yaml`; recrie o container com `docker compose up -d`) e
  `tests/e2e/support/project-env`, `tests/e2e/global-setup` e
  `tests/e2e/global-teardown` — o `php artisan tws:upgrade --check` aponta os
  quatro.

- **Papel de manutenção (#65), produção:** sem mudar nada, tudo continua
  como antes (as podas com o papel de migração). Para tirar a senha do dono
  do scheduler: no `docker-compose.prod.yml`, copie do starter o
  `x-maintenance-env` e o `environment` do `migrate`
  (`[*app-env, *migration-env, *maintenance-env]`) e do `scheduler`
  (`[*app-env, *maintenance-env]`); no `.env.prod.example`, a seção "BANCO —
  TRÊS PAPÉIS"; defina `PROD_DB_MAINTENANCE_PASSWORD` e faça o deploy (o
  `migrate` cria o `tws_maintenance`). Banco gerenciado: crie o papel antes,
  com o SQL de `docs/producao.md`. O `php artisan tws:upgrade --check` aponta
  os dois arquivos. Os testes `tests/Feature/Database/DatabaseRolesTest.php`
  dos starters ganharam os casos do papel de manutenção.
- Arquivos de starter que mudaram (o `php artisan tws:upgrade --check`
  lista): `tests/Pest.php`, os testes de arquitetura do Docker
  (`ProductionDockerFilesTest`, `DevelopmentEnvironmentFilesTest`),
  `scripts/verificar`, `.github/workflows/ci.yml` e, no Livewire, os testes
  que usam o Horizon. Num projeto com PostgreSQL e Redis, só ganham os
  desvios para projeto sem Redis ou com SQLite: atualizar é opcional.
- **Varredura de segredos (#33), opcional.** Arquivos de starter novos ou
  mudados (o `php artisan tws:upgrade --check` lista): `.gitleaks.toml`,
  `scripts/segredos`, `scripts/hooks/pre-commit`, `scripts/instalar-hooks`,
  `scripts/verificar`, `.github/workflows/ci.yml` e o
  `DevelopmentEnvironmentFilesTest`. Copie-os do starter (os scripts com
  permissão de execução) e rode `scripts/segredos` antes de qualquer outra
  coisa: um achado num commit antigo é um segredo que já vazou — rotacione-o
  no serviço; valor fictício de teste do próprio projeto entra no
  `.gitleaks.toml` pelo valor exato. Quem já usa os hooks roda
  `scripts/instalar-hooks` de novo para ligar o `pre-commit`.
- **Configurações com tipo e prefixo das chaves (#27).** Nada muda sem
  configurar: as chaves continuam `pk_…`/`sk_…` e as configurações `int`
  continuam como estavam. Quem grava configuração por código
  (`SettingsManager::set()`) passa a receber exceção para valor fora do
  tipo ou dos limites declarados — antes um `int` fora de `min`/`max` era gravado. E um
  valor já gravado fora dos limites atuais passa a ser ignorado (vale o
  .env): confira em `/admin/settings` se algum campo voltou ao padrão depois
  de atualizar. O `.env.example` dos starters ganhou a linha
  `API_KEY_PREFIX=` (o `php artisan tws:upgrade --check` lista); copiar é
  opcional.

### Segurança

- **O scheduler sem a senha do dono do banco (#65).** Papel novo,
  opcional, de MANUTENÇÃO (`DB_MAINTENANCE_USERNAME`/`DB_MAINTENANCE_PASSWORD`):
  com ele definido, as podas (`audit:prune`, `outbound-http:prune`) rodam com
  ele em vez do papel de migração. Todo `migrate` o cria (se o dono puder) e
  acerta os privilégios dele de forma exata — `SELECT` e `DELETE` só nas
  trilhas com poda, `INSERT` em `audit_events` para o rastro da poda, nada em
  nenhuma outra tabela (nem nas do domínio, nem em `request_logs`), sem
  `UPDATE`, `TRUNCATE`, `TRIGGER`, posse ou `CREATE`. O `db:check-roles`
  confere também esse papel, pelo nome, e reprova privilégio a mais, a menos
  ou papel que falta. No `docker-compose.prod.yml` dos dois starters, só o
  `migrate` recebe a senha do dono; o `scheduler` recebe a de manutenção
  (`PROD_DB_MAINTENANCE_PASSWORD`, obrigatória, sem padrão). Podas do projeto:
  `database_roles.maintenance_commands` e `database_roles.maintenance_tables`.
  Só PostgreSQL; com SQLite nada muda. Ver "Papéis do PostgreSQL" em
  `docs/producao.md`.

- **Trava de isolamento do E2E também com endereço explícito, e o Mailpit
  conferido pelo rótulo (#39).** Com `E2E_BASE_URL`/`E2E_MAILPIT_URL`, a
  conferência era pulada; e o Mailpit era reconhecido só pela porta — com
  vários projetos na máquina, o E2E podia apagar mensagens da caixa de outro.
  Agora o site é sempre conferido pelo cookie de sessão, e o Mailpit pelo
  rótulo (`MP_LABEL` = `COMPOSE_PROJECT_NAME`, no `compose.yaml`), antes de
  criar ou apagar qualquer coisa; Mailpit fora do ar ou sem rótulo é recusa
  ([testes](docs/testes.md)).

### Adicionado

- **Banco de dados e Redis na criação do projeto (#73).** O comando único,
  o instalador em container e o `tws:install` (na criação) perguntam o banco
  — PostgreSQL (o padrão, recomendado) ou SQLite ("modo protótipo") — e se o
  projeto usa Redis (o padrão) ou não. Sem perguntas: `--database=sqlite`,
  `--no-redis`, ou `TWS_KIT_DATABASE=sqlite` e `TWS_KIT_REDIS=0`.
  - **SQLite:** `DB_CONNECTION=sqlite` no `.env` e no `.env.example`, o
    arquivo `database/database.sqlite` criado, o Docker de desenvolvimento
    sem os serviços do PostgreSQL e o `scripts/verificar` com a suíte no
    SQLite. O instalador avisa que as travas por privilégio do banco (papéis
    separados, tabelas só-acréscimo garantidas pelo banco) não existem nele,
    e que a produção pelo `docker-compose.prod.yml` continua no PostgreSQL.
  - **Sem Redis:** sessão, cache e fila no banco; o `laravel/horizon` sai do
    `composer.json` (com o provider, a configuração e o teste do dashboard), o
    serviço `redis` sai dos dois composes, e o `horizon` de produção vira o
    worker `queue` (`queue:work`). Nenhuma variável `REDIS_*` nem `HORIZON_*`.
  - Num projeto que já existe, a escolha é ignorada, com aviso; o manifesto
    do `tws:upgrade` é gravado depois das adaptações. MySQL e hospedagem
    compartilhada continuam fora. Ver "Banco de dados e Redis" em
    `docs/instalacao.md`.
- **Varredura de segredos no projeto criado (#33).** O `scripts/segredos`
  roda o gitleaks em container (imagem oficial fixada por digest) no
  histórico do git inteiro e no que ainda não foi commitado; é o primeiro
  passo do `scripts/verificar` e do CI base (o checkout passa a trazer todos
  os commits). O `scripts/instalar-hooks` liga também um `pre-commit` que
  recusa commit com possível segredo no staged. O `.gitleaks.toml` libera os
  valores fictícios dos testes do kit (senhas, chaves de idempotência,
  credenciais de mentira) pelo valor exato, com o motivo — nunca por pasta
  ou regra —, e um teste recusa liberação que não seja valor exato. A
  simulação da instalação publicada confere zero achados no projeto criado
  e que uma chave falsa no estilo AWS é recusada pelo `pre-commit`, pelo
  `scripts/segredos` e pelo `scripts/verificar`. Ver "Segredos no
  repositório" em `docs/seguranca.md`: segredo commitado é segredo vazado —
  rotacione.
- **Configurações do `/admin` com tipo (#27).** Além de `int`, a whitelist
  `settings.overrides` aceita `bool` (escolha Ligado/Desligado, com vazio =
  vale o .env), `enum` (uma das `options`) e `string` (texto curto até
  `max_length`, padrão 255, sem caractere de controle, com `pattern`
  opcional). A tela monta o campo de cada tipo e valida; o
  `SettingsManager::set()` recusa também por código o valor fora do tipo —
  inclusive o `int` fora de `min`/`max`, que antes só a tela barrava —, sem
  gravar nem registrar. Valor gravado que a declaração deixou de aceitar é
  ignorado na leitura (vale o .env); gravação antiga de `int` como texto
  numérico continua lida. Ver "Configurações" em `docs/admin-e-dashboards.md`.
- **Prefixo do produto nas chaves de API (#27).** `API_KEY_PREFIX=acme` faz
  as chaves novas nascerem `acme_pk_live_…`/`acme_sk_live_…`. Só minúsculas
  e números, até 16 caracteres; fora disso o aplicativo não sobe, com a
  mensagem do que corrigir. Vazio (o padrão) mantém o formato de sempre, e as
  chaves já emitidas continuam valendo depois de uma troca. Ver `docs/api.md`.

- **Trava de arquitetura do modo de idempotência das rotas (#40).**
  `RouteIdempotency::missing('api/v1/pagamentos', transactional: true)` lista
  as rotas de escrita sob o prefixo que não declaram o modo pedido, com o que
  falta; `RouteIdempotency::of($rota)` devolve as opções da rota. Lê alias,
  `HandleIdempotencyKey::using()`, grupo e `withoutMiddleware`
  ([API](docs/api.md#trava-de-arquitetura-o-modo-de-cada-rota)).

### Documentação

- **Impasse do banco no modo transacional (#40):** não há nova tentativa no
  servidor — a transação é desfeita, a chave liberada e a resposta é `500`; o
  cliente repete com a mesma chave. Um teste prova o comportamento
  ([API](docs/api.md#modo-transacional-idempotenttransactional)).

## [2.0.0-beta.20] — 2026-11-04

As telas do kit (entrada, cadastro, segundo fator, perfil, contas, chaves de
API, webhooks, configurações, layouts e componentes) passam a morar nos
pacotes, nos dois starters: o projeto criado traz só a página inicial e o
dashboard, e sobrescreve uma tela pondo a própria versão no mesmo caminho.
`php artisan kit:overrides` lista também as telas. Para os arquivos que
continuam no projeto (Docker, CI, `.env`, scripts), `php artisan tws:upgrade
--check` compara com o starter da versão instalada e separa o desatualizado do
personalizado. Fecha a pasta de personalização (#72) e traz as correções de
segurança da Symfony de 2026-11-04.

### Atenção ao atualizar
- **Telas React do kit no pacote (#72, etapa 2), só starter React.** Nada
  quebra: as cópias de `resources/js` que o projeto já tem continuam valendo
  como antes. Para voltar a receber as correções das telas, copie do starter
  React da versão nova, nesta ordem:
  1. `vite.config.ts` (o `kitReact()` de
     `vendor/twstec/kit-foundation/vite/react.js`), `tsconfig.json` (o `paths`
     do `@/*` com os dois lugares, o `include` com a pasta do pacote e o
     `preserveSymlinks`), `resources/js/app.tsx` (o `resolve: resolvePage`),
     `resources/views/app.blade.php` (a página pelo
     `ReactScreens::pageEntry`), `config/inertia.php` (a pasta de páginas do
     pacote) e o `depends_on` do serviço `vite` no `compose.yaml`;
  2. rode `php artisan kit:overrides` e apague o que estiver marcado "igual
     ao padrão do kit — pode apagar" em `resources/js`;
  3. rode `npm run types:check`, `npm run build` e a suíte.

  Os testes do starter que liam arquivos do front passaram a usar
  `frontFile()`/`frontSourceFiles()` (`tests/Pest.php`): copie os helpers e
  os testes de `tests/Feature/Customization/KitScreensTest.php` se quiser as
  mesmas travas.
- **Telas Livewire do kit no pacote (#72, etapa 2), só starter Livewire.**
  Nada quebra: as cópias de `resources/views` continuam valendo como antes.
  Para voltar a receber as correções das telas:
  1. copie do starter Livewire da versão nova a linha
     `LivewireScreens::register($this->app)` do `AppServiceProvider` e os
     `@source` de `vendor/twstec/kit-foundation/resources/livewire` em
     `resources/css/app.css` e `resources/css/filament.css`;
  2. rode `php artisan kit:overrides` e apague o que estiver marcado "igual
     ao padrão do kit — pode apagar" em `resources/views`;
  3. rode `npm run build` e a suíte.

  Os testes do starter que liam views passaram a usar `viewFile()`,
  `viewDirectories()` e `kitViewsPath()` (`tests/Pest.php`).
- **Conferência dos arquivos de starter (#72, etapa 3), opcional.** Nada muda
  sem rodar o comando. Projeto criado antes não tem a base
  (`.tws/manifest.json`): `php artisan tws:upgrade --check` lista então o que
  **difere** do starter publicado da versão instalada; confira, atualize o que
  for do kit e grave a base com `php artisan tws:upgrade --record` (versione o
  `.tws/manifest.json`). Daí em diante, só aparece o que o kit mudar.

### Segurança
- **Symfony com as correções publicadas em 2026-11-04** nos `composer.lock`
  dos starters: `symfony/http-foundation`, `symfony/http-kernel`,
  `symfony/routing` e `symfony/html-sanitizer` 8.1.11 (cabeçalhos
  encaminhados que mudavam host e esquema das URLs geradas, placeholder de
  host casando o começo do caminho no roteador compilado, e as falhas do
  sanitizador de HTML). Projeto criado: `composer update symfony/*
  --with-dependencies` (o `composer audit` aponta).

### Adicionado
- **`php artisan tws:upgrade --check` (twstec/kit-installer, #72 etapa 3):**
  confere os arquivos de starter que ficam no projeto (Docker, CI, `.env*`,
  scripts, Vite, TypeScript, testes, rotas, providers) contra o starter
  publicado da versão do kit instalada — baixado pelo Composer
  (`create-project --no-install --no-scripts --no-plugins`, guardado em
  `storage/framework/cache/tws-starters/`) ou de uma pasta (`--from`) — e
  lista o que ficou diferente, **sem aplicar nada**: "desatualizado — pode
  substituir" (o kit mudou e você não mexeu), "personalizado — comparar à
  mão", "novo no kit", "o kit deixou de trazer" e, sem a base, "difere".
  Ficam fora o que é gerado, os lockfiles, o `.env`, o README e o
  `composer.json` (do projeto desde a criação).
  `--diff` mostra a diferença (git), `--record` grava a base nova. Saída 0
  (nada a conferir), 1 (há o que conferir) ou 2 (sem referência). O
  `tws:install` grava a base na criação, em `.tws/manifest.json`: o hash de
  cada arquivo do starter como chegou e do projeto como ficou depois de
  adaptado — o que o instalador adaptou (nome, banco, identidade) não aparece
  como diferença, e o que o kit não mudou fica calado mesmo personalizado.
  Ver [personalização](docs/personalizacao.md).

### Mudado
- **As telas React do kit moram no `twstec/kit-foundation`** (`resources/react`,
  a mesma árvore de `resources/js`): páginas de entrada, cadastro, segundo
  fator, recuperação de senha, perfil, senha de transação, notificações,
  conta e membros, convites, chaves de API, projetos e webhooks, os layouts,
  os componentes (shadcn/ui inclusive), os hooks, os tipos e o `lib/`. O
  projeto criado tem só o que é dele (`app.tsx`, a página inicial e o
  dashboard) e muda uma tela do kit copiando só aquele arquivo para o mesmo
  caminho em `resources/js` — o do aplicativo vence, também para as telas do
  kit que o importam ([personalização](docs/personalizacao.md#telas-react)).
- **As telas Livewire do kit moram no `twstec/kit-foundation`**
  (`resources/livewire`, com os nomes de view de sempre): entrada, cadastro,
  segundo fator, recuperação de senha, senha de transação, convite, perfil,
  notificações, conta e membros, chaves de API, projetos, webhooks, a página
  429, a galeria de e-mails, o seletor de idioma do `/admin`, os layouts, o
  esqueleto do site, os componentes do design system e as parciais. O
  projeto criado tem só a página inicial e o dashboard, e muda uma tela ou um
  componente do kit copiando só aquele arquivo para o mesmo caminho em
  `resources/views` ([personalização](docs/personalizacao.md#telas-livewire)).
  As classes Livewire, os controllers e os apoios continuam no aplicativo.
- `php artisan kit:overrides` também compara as telas React e Livewire do
  aplicativo com as do kit (cópia igual pode sair; personalizada é apontada).
- O serviço `vite` do Docker de desenvolvimento do starter React espera o
  `init` (num clone novo, é ele que instala o `vendor/` de onde vêm as telas).

## [2.0.0-beta.19] — 2026-11-03

Textos, e-mails e configuração do kit passam a morar nos pacotes: o projeto
criado não recebe cópia e sobrescreve só o que muda (`php artisan
kit:overrides` mostra o que está sobrescrito e o que é só cópia do padrão).
Projeto de um idioma só pode apagar os outros sem quebrar a suíte, o README
abre com um "Comece aqui" curto e o escopo fica congelado até a 2.0.0.

### Atenção ao atualizar

- **Textos, e-mails e configuração do kit não precisam mais de cópia no
  projeto** ([personalização](docs/personalizacao.md)). Nada quebra: as
  cópias que o projeto já tem continuam vencendo o pacote, exatamente como
  antes. Mas cópia parada impede as correções do kit de chegar. Para
  voltar a recebê-las:
  1. rode `php artisan kit:overrides`;
  2. apague os arquivos marcados "igual ao padrão do kit — pode apagar";
  3. nos personalizados, deixe só as chaves que você mudou (na
     configuração, a chave de primeiro nível inteira);
  4. rode a suíte.

  Atenção a três casos:
  - Projeto cujo `config/security.php` chama `App\Support\ViteDevServerCsp`:
    a classe saiu dos starters e foi para
    `Twstec\Kit\Foundation\Security\ViteDevServerCsp`. Apague o
    `config/security.php` (se for cópia) ou troque o nome da classe. Pode
    apagar `app/Support/ViteDevServerCsp.php` e o teste dele.
  - Se o projeto tem `config/audit.php` com `ignored_models`,
    `config/settings.php` com `overrides` ou `config/api_keys.php` com
    `scopes_catalog`, a lista é dele, inteira: os módulos não acrescentam
    nada ali (como já acontecia com as cópias). Apagando a chave, os itens
    dos módulos voltam a entrar sozinhos.
  - O `twstec/kit-admin` não traz mais `lang/*/auth.php` e `panel.php`
    próprios: esses textos são do `twstec/kit-auth` (e do
    `twstec/kit-accounts`), que o admin já exige.

  Os testes do starter que liam `config/<arquivo>.php` direto
  (`ProductionDockerFilesTest`, `DevelopmentEnvironmentFilesTest`,
  `AuditTrailTest`, `ApiKeyPepperConfigTest`) passam a ler o padrão do pacote
  pelo `kitConfigFile()` do `tests/Pest.php` — copie a função do starter se
  apagar as cópias.

- **Suíte de um projeto de um idioma só (testes dos starters).** Para poder
  apagar `lang/en` e `lang/es` sem quebrar a suíte, copie do starter:
  `tests/Support/ProjectLocales.php` (novo), o `requireLocales()` do fim de
  `tests/Pest.php` e o `limitLocalesToProject()` de `tests/TestCase.php`
  (chamado no fim do `setUp()`). Depois, no teste que troca para `en`/`es`,
  chame `requireLocales('en', 'es')` (ou `requireLocales($locale)` no
  dataset de idiomas) na primeira linha — os do starter já fazem isso: React
  `tests/Feature/Localization/LanguageFilesTest.php`,
  `FrontTranslationsTest.php`, `tests/Feature/Identity/ProjectIdentityTest.php`,
  `tests/Feature/Panel/ProfileTest.php` e
  `tests/Feature/Security/AccountStatusTest.php`; Livewire
  `tests/Feature/Localization/` (`LocaleTest.php`, `ProjectLocalesTest.php`
  novo, que recebe a paridade, e os `*PackageTranslationsOverrideTest.php`),
  `tests/Feature/Admin/` (`AdminLocaleTest.php`, `AdminUserMenuTest.php`,
  `AuditEventResourceTest.php`, `MarkEmailVerifiedTest.php`),
  `tests/Feature/Auth/` (`AccountStatusEnforcementTest.php`,
  `EmailVerificationTest.php`, `PasswordPolicyTest.php`,
  `PasswordResetTest.php`, `TwoFactorLoginTest.php`), `tests/Feature/Mail/`
  (`MailLocaleTest.php`, `MailPreviewTest.php`) e
  `tests/Feature/Security/EdgeRateLimitTest.php`. Quem mantém os três idiomas
  não precisa fazer nada: com as três pastas, a suíte roda como antes.

### Adicionado

- **`php artisan kit:overrides`** (`twstec/kit-foundation`): lista os
  arquivos do aplicativo que sobrescrevem textos, e-mails e configurações do
  kit e diz, de cada um, se é só cópia do padrão (pode apagar), quais chaves
  personaliza e quais são do próprio projeto. Não altera nada.
- **`PackageConfig`, `PackageViews`** (`Twstec\Kit\Foundation\Customization`):
  a configuração e as views de e-mail dos pacotes com a regra "o aplicativo
  vence", e `PackageConfig::contribute()` para um módulo acrescentar itens à
  configuração de outro sem cópia no aplicativo.

### Mudado

- **O padrão mora no pacote; o projeto sobrescreve só o que muda** (#72,
  etapa 1). O projeto criado não recebe mais cópias:
  - **textos:** `auth`, `panel`, `passwords`, `mail` (os do kit),
    `validation`, `pagination` e os JSON saíram dos starters para os
    pacotes (`kit-auth`, `kit-accounts`, `kit-foundation`, `kit-demo`). O
    `lang/<idioma>/<grupo>.php` do aplicativo, só com as chaves que mudam,
    vence chave a chave;
  - **e-mails:** o corpo de cada e-mail do kit (`mail.messages.<slug>`)
    saiu do starter para o pacote dono dele (`kit-auth`, `kit-accounts`); o
    arquivo de mesmo nome em `resources/views/mail/messages/` vence;
  - **configuração:** `platform`, `security`, `audit`, `settings`,
    `dashboards`, `uploads` e `api_keys` saíram dos starters, e o
    `config/auth.php` ficou só com as chaves do Laravel. O
    `config/<arquivo>.php` do aplicativo vence nas chaves de primeiro nível
    que escrever, cada uma inteira (a regra do `mergeConfigFrom`; a junção
    profunda devolveria em silêncio o que o projeto tirou de uma lista de
    permissões). O que um módulo acrescenta a outro — os models da
    autenticação que a auditoria ignora, a expiração das chaves e os limites
    de upload nas configurações do /admin, o escopo `uploads` nas chaves de
    API — o próprio módulo acrescenta.
- **`tws:add` não publica mais a configuração dos módulos** (`vendor:publish
  --tag=<módulo>-config`): criaria justamente a cópia que impede as
  atualizações de chegar.
- **`ViteDevServerCsp`** saiu dos dois starters (`App\Support`) para o
  `twstec/kit-foundation` (`Twstec\Kit\Foundation\Security`), usada pelo
  `config/security.php` do pacote.

### Corrigido

- **Projeto de um idioma só pode apagar `lang/en` e `lang/es`.** A paridade de
  traduções exigia os três idiomas (lia `lang/en` e `lang/es` fixos e falhava
  sem eles), e toda chave nova obrigava a escrever en e es. Agora ela compara
  só os idiomas que o projeto tem em `lang/` com o idioma padrão — o que
  existe precisa estar completo (arquivo e chaves, sem faltar nem sobrar). A
  suíte passa a usar só os idiomas com pasta (o `PLATFORM_AVAILABLE_LOCALES`
  forçado no `phpunit.xml` é limitado a eles), e o teste que troca para um
  idioma ausente pula, com o motivo. Com as três pastas, nada muda.

### Documentação

- **README com "Comece aqui".** O começo do README é só para quem usa o kit:
  os dois caminhos (só com o Docker ou com PHP e Composer) em poucos
  comandos, o que o instalador pergunta e onde ver como atualizar, sem o
  histórico de versões no meio. Tudo sobre desenvolver o kit (organização do
  monorepo, ambiente, credenciais da demo, comandos, estrutura e branches)
  foi para o [CONTRIBUTING.md](CONTRIBUTING.md#desenvolver-o-kit-o-monorepo).
- **Escopo congelado até a 2.0.0 estável** ([roteiro](docs/roadmap.md)): só
  entram a lista fechada (critérios do roteiro e issues com o rótulo
  `antes-da-2.0.0` — pasta de personalização #72, banco e Redis no instalador
  #73, #65, #27, #33, #34, #39, #40) e defeitos achados no uso. Depois da
  2.0.0: cobrança e planos (#74), webhooks de entrada (#75), login de app pelo
  navegador (#76) e o `tws:upgrade` que aplica sozinho. Fora do escopo:
  MySQL e hospedagem compartilhada.

## [2.0.0-beta.18] — 2026-10-31

O projeto criado nasce com a identidade dele (nome, textos, marca e ícone da
aba vindos da configuração, sem nada do kit; sem seletor quando há um idioma
só) e o webhook recebido com corpo assinado fica fora do filtro de ataques e
da trilha de requisições.

### Atenção ao atualizar

- **Marca e ícone da aba (#30).** Sem `PLATFORM_LOGO_URL`, a marca passa a
  ser a **inicial do `PLATFORM_NAME`** (antes, o "T" do kit), e o ícone da aba
  sai de `PLATFORM_FAVICON_URL`/`PLATFORM_FAVICON_SVG_URL` (novas), do
  logotipo ou da inicial gerada — não mais de `public/favicon.*`. O
  `BrandMark` do pacote já vem assim (o `/admin` muda sozinho). Nos arquivos
  de starter: copie o `config/platform.php` (as duas chaves novas), as
  linhas novas do `.env.example` e do `docker-compose.prod.yml`
  (`PROD_PLATFORM_FAVICON_URL`, `PROD_PLATFORM_FAVICON_SVG_URL`), o
  `->favicon(...)` do `AdminPanelProvider` e o
  `BrandMark::faviconLinks()` dos `<head>` (Livewire:
  `components/layouts/site.blade.php`, `components/brand.blade.php` e
  `errors/429.blade.php`; React: `app.blade.php`, `errors/429.blade.php`,
  `mail/preview.blade.php`, `HandleInertiaRequests` — a prop `app.initial` —,
  `types/shared.ts`, `components/app-logo-icon.tsx`). Quem usava o favicon
  do kit pode apagar `public/favicon.ico`, `public/favicon.svg` e
  `public/img/brand-mark.svg`; quem tem favicon próprio em `public/` aponta
  `PLATFORM_FAVICON_URL` para ele.

- **Identidade do projeto (#29).** Os padrões de `config/platform.php` deixam
  de ser os do kit: sem `PLATFORM_NAME`, o nome é o `APP_NAME`; sem
  `PLATFORM_COMPANY_NAME`, o nome da plataforma; sem `PLATFORM_OFFICIAL_URL`,
  a `APP_URL`; sem `PLATFORM_VERSION`, `0.1.0`; e **sem
  `PLATFORM_AVAILABLE_LOCALES`, só o `PLATFORM_LOCALE`** (antes, os três
  idiomas do kit). Projeto que usa os três sem declarar: acrescente
  `PLATFORM_AVAILABLE_LOCALES=pt_BR,en,es` ao `.env` (e ao `.env.prod` /
  `docker-compose.prod.yml`). O `config/platform.php` do pacote já vem
  assim; o do projeto é arquivo de starter: copie o do starter.
- **Produção:** `PROD_PLATFORM_NAME` passa a ser **obrigatória** no
  `docker-compose.prod.yml` (vira o `APP_NAME` e o `PLATFORM_NAME` de todos
  os containers; antes o padrão `TWS Starter Kit` vencia em silêncio o
  `.env.prod`, e o `APP_NAME` ficava `laravel` no cache, no Redis, no Horizon
  e no backup). A cor padrão passa a ser nenhuma, como na config. Copie do
  starter o bloco `APP_NAME`/`PLATFORM_NAME`/`PLATFORM_PRIMARY_COLOR` do
  `x-app-env` e defina `PROD_PLATFORM_NAME` no shell ou no `.env` ao lado.
- Os outros arquivos de starter, para copiar se quiser o comportamento novo:
  `app/Providers/Filament/AdminPanelProvider.php` (nome do `/admin` lido a
  cada página e topbar sem seletor com um idioma só), `config/mail.php`
  (`mail.preview.mailpit_url`), `lang/*/landing.php` e `lang/*/mail.php`
  (textos neutros e a chave nova `mail.preview.mailpit_hint_generic`),
  `resources/views/mail/preview.blade.php`, `routes/console.php` (sem o
  `inspire`), `phpunit.xml`/`phpunit.pgsql.xml` (os idiomas da suíte) e,
  no Livewire, `resources/views/components/locale-switcher.blade.php` e
  `resources/views/livewire/profile.blade.php`; no React,
  `resources/js/app.tsx`, `resources/js/components/locale-switcher.tsx` e
  `resources/js/pages/settings/profile.tsx`.
- Monorepo: no `.env` de cada starter, descomente
  `PLATFORM_AVAILABLE_LOCALES=pt_BR,en,es` (o `.env.example` já vem assim) e
  recrie os containers; sem isso, o ambiente de desenvolvimento fica só em
  português.
- **Webhook recebido com corpo assinado (#63), opcional:** para usar
  `SECURITY_VALIDATION_SIGNED_BODY_PATHS`, copie do starter a chave
  `signed_body_paths` do bloco `validation` do `config/security.php` (sem
  ela, nada muda) e liste os caminhos dos seus receptores de webhook.

### Segurança

- **Corpo assinado de webhook recebido fora do filtro de ataques e da trilha
  (#63).** Num webhook recebido (ex.: WhatsApp Cloud API), uma mensagem de
  cliente com texto parecido com código ia **inteira e em claro** para
  `request_logs` (dado pessoal fora do armazenamento cifrado da aplicação) e,
  no modo `block`, era recusada com 422 — o provedor reenviava e acabava
  descartando a mensagem. Com o caminho em
  `SECURITY_VALIDATION_SIGNED_BODY_PATHS`, o corpo não é inspecionado nem
  recusado em nenhum modo, e a trilha grava só o tamanho e o formato — nem a
  linha comum, nem a evidência de tentativa copiam o corpo. Query, cabeçalhos
  inspecionados, caminho e o teto de inspeção (413) continuam valendo. Só
  caminho literal ou prefixo literal com `/*` no fim; curinga largo é
  recusado (o corpo continua inspecionado) e avisado no log a cada boot em
  produção. O `twstec/kit-webhooks` só envia webhooks e não registra nada na
  lista. Ver `docs/seguranca.md`, *Webhook recebido com corpo assinado*.

### Adicionado

- **Marca e ícone da aba configuráveis (#30):** `PLATFORM_FAVICON_URL` e
  `PLATFORM_FAVICON_SVG_URL`; sem eles, o logotipo; sem logotipo, a inicial
  do nome em SVG gerado (cor da marca ou neutro), sem arquivo nenhum.
  `platform()->initial()`, `platform()->favicons()` e
  `BrandMark::faviconLinks()` para todo `<head>` (site, entrada, painel,
  galeria, página 429 e `/admin`). Identidade visual documentada num lugar só:
  `docs/identidade.md`.

### Corrigido

- **Sem marca do kit no projeto criado (#30):** a marca de reserva do site,
  do painel e do `/admin` era o "T" do kit e o favicon era o do kit; agora é
  a inicial do nome configurado, e o projeto não recebe
  `public/favicon.*` nem `public/img/brand-mark.svg` (a simulação da
  instalação publicada reprova).
- **O projeto criado nasce com a identidade dele (#29).** O instalador grava
  no `.env` e no `.env.example` o `APP_NAME` e o `PLATFORM_NAME` com o nome do
  projeto, `PLATFORM_VERSION=0.1.0` e vazios o repositório e a empresa do
  kit, e dá o nome do projeto ao Dev Container. Página inicial, telas de
  entrada, painel, perfil, `/admin`, galeria e e-mails (nos três idiomas)
  não mostram mais a marca nem os textos do kit; a galeria cita o Mailpit do
  próprio projeto (o host da `APP_URL` na `DEV_MAIL_PORT`, ou
  `MAIL_PREVIEW_MAILPIT_URL`), não o endereço do monorepo; a aba da página
  inicial do React mostra só o nome (era "Nome — Nome"); o `/admin` lê o nome
  a cada página (antes, uma vez no boot).
- **Projeto de um idioma só (#29):** nenhum seletor de idioma (site, entrada,
  painel, campo do perfil, topbar do `/admin`, galeria), e a suíte do starter
  passa com qualquer `PLATFORM_AVAILABLE_LOCALES` no `.env` — os idiomas dos
  testes estão no `phpunit.xml`. Novo `platform()->offersLocaleChoice()`.
- A simulação da instalação publicada reprova a marca do kit no `.env` e no
  `.env.example` do projeto criado e nas telas no ar, e confere que o compose
  de produção recusa subir sem o nome e sai com `APP_NAME` igual ao
  `PLATFORM_NAME`.

## [2.0.0-beta.17] — 2026-10-30

Papéis separados no PostgreSQL (a aplicação deixa de ser superusuário ou dona
do esquema), extensão do Larastan em cada pacote, automação opcional do
projeto criado (Dependabot, E2E no CI, verificação local com selo) e a
explicação do job em closure "concluído sem executar".

### Atenção ao atualizar

- **Papéis do PostgreSQL (#28).** Sem `DB_MIGRATION_USERNAME` nada muda (e o
  `php artisan db:check-roles` aponta o problema). Para separar, nos arquivos
  de starter que não chegam pelo Composer:
  - `.env` de desenvolvimento: `DB_MIGRATION_USERNAME=tws` e
    `DB_MIGRATION_PASSWORD=<o DB_PASSWORD de antes>`; `DB_USERNAME=tws_app` e
    `DB_PASSWORD=<senha nova>`;
  - `compose.yaml`: o `postgres` (`POSTGRES_USER`/`POSTGRES_PASSWORD`) e o
    `db-init` (`PGUSER`/`PGPASSWORD`) passam a usar `DB_MIGRATION_*` (copie de
    `docker/dev/compose.yaml` do starter). Com o `compose.yaml` novo e o
    `.env` antigo, o Compose recusa subir e diz o que falta;
  - `tests/TestCase.php`: o `runAsMigrationRole()` (a suíte no PostgreSQL roda
    com o dono do banco de teste);
  - `.github/workflows/ci.yml`: `DB_MIGRATION_USERNAME`/`DB_MIGRATION_PASSWORD`
    iguais ao usuário do serviço, e no job de E2E a senha sorteada;
  - depois: `docker compose up -d` (o `init` roda o `migrate`, que cria o
    `tws_app`) e `docker compose exec app php artisan db:check-roles`.
- **Produção:** no `docker-compose.prod.yml`/`.env.prod.example`, copie o
  `x-migration-env`, o `DB_USERNAME`/`DB_PASSWORD` do `x-app-env` e o
  `command`/`environment` do `migrate` e do `scheduler`; defina
  `PROD_DB_APP_PASSWORD` (agora obrigatória). O primeiro deploy cria o papel
  da aplicação, e o `migrate` termina com o `db:check-roles` — com a separação
  quebrada, a aplicação não sobe. O `scheduler` recebe a senha do dono por
  causa das podas das trilhas (`docs/producao.md` mostra a alternativa de um
  papel de manutenção só com `DELETE` nelas).
- **Larastan (#31):** copie do starter o `phpstan.neon.dist` e o
  `phpstan.modules.php` e acrescente o script `analyse` ao `composer.json`.
  Com `phpstan.neon` próprio: inclua as extensões dos pacotes que usa, **liste
  `database/migrations` no `databaseMigrationsPath`** (com as extensões o
  Larastan deixa de lê-lo sozinho), tire a lista manual de
  `vendor/twstec/kit-*/database/migrations` e o `parseModelCastsMethod`, e não
  inclua a mesma extensão duas vezes (o PHPStan recusa). Os caminhos do
  `databaseMigrationsPath` passam a valer em relação ao arquivo onde estão
  escritos. Classe própria que implemente `AuthUser` sem estender model
  Eloquent passa a ser acusada.
- **Automação do projeto (#34), opcional:** copie do starter
  `docker/dev/dependabot.yml` → `.github/dependabot.yml`; o `inputs.e2e` e o
  job `e2e` de `docker/dev/ci.yml` para o seu `.github/workflows/ci.yml`;
  `scripts/e2e`, `scripts/promover`, `scripts/instalar-hooks`,
  `scripts/hooks/pre-push`, `scripts/lib/selo.sh` e o `scripts/verificar`
  novo (com permissão de execução). O selo só vale depois do
  `scripts/instalar-hooks`.
- Monorepo: rode `scripts/preparar-dev` de novo (acrescenta o
  `DB_APP_PASSWORD` ao `.env` da raiz), recrie os containers e rode o
  `migrate` de cada starter.
- **Starter React — Vite+ 1.4 (só desenvolvimento e build).** No
  `package.json`, `vite-plus` passa a `1.4.0` e o `vite` (em `dependencies` e
  num `overrides` novo) aponta para `npm:@voidzero-dev/vite-plus-core@1.4.0`;
  copie os dois do starter e rode `npm install`. Sem o apontamento, o
  `vp build` recusa rodar e manda alinhar o alias. Depois do `npm install`,
  reinicie o container de desenvolvimento do Vite (`docker compose restart
  vite`): o processo antigo continua de pé, o `/@vite/client` responde 404 e
  as telas param de carregar (no E2E, o login falha sem erro claro).
- **Teste que abre processo PHP separado** (corrida de concorrência com
  `artisan` ou `php` em subprocesso): depois da separação de papéis, o
  subprocesso lê o `.env` e entra com o papel da aplicação, que não cria
  tabela nem acessa o banco de teste (`permission denied for schema
  public`). Passe a ele `DB_USERNAME`/`DB_PASSWORD` de
  `config('database.connections.pgsql.*')`, que já são os da suíte.

### Segurança

- **Ferramentas de front do starter React sem os alertas abertos:** o
  Vite+ sobe de 0.3 para 1.4, o que leva o Vitest à 5.0.5 e o Tinypool à
  2.2. Fecha dois alertas críticos de execução remota de código no Tinypool
  (poluição de protótipo nas opções do worker), a injeção de código pelo
  registro de mock do Vitest e os alertas do servidor de desenvolvimento do
  Vite e do `launch-editor`. Afetava só o desenvolvimento e o build; nada vai
  para a imagem de produção.
- **A aplicação deixa de conectar ao PostgreSQL como superusuário ou dona do
  esquema (#28).** No Docker de desenvolvimento (projeto criado e monorepo) e
  no `docker-compose.prod.yml`, ela usa `tws_app` (sem superusuário, sem
  posse, sem `CREATE` no esquema), e nas tabelas só-acréscimo
  (`audit_events`, `request_logs`, `outbound_http_logs`) só tem `SELECT` e
  `INSERT`: `UPDATE`, `DELETE`, `TRUNCATE` e desligar o gatilho falham por
  privilégio, não só pelo gatilho. O dono do banco só chega ao `migrate` e ao
  `scheduler`.
- **CI do kit:** todo checkout com `persist-credentials: false`, com trava no
  job obrigatório (#34).

### Adicionado

- `twstec/kit-foundation`: `DB_MIGRATION_USERNAME`/`DB_MIGRATION_PASSWORD` —
  com eles, `migrate*`, `db:wipe`, `schema:dump`, `audit:prune` e
  `outbound-http:prune` rodam com o papel de migração, e todo `migrate` cria
  (se faltar) e acerta o papel da aplicação, inclusive os privilégios padrão
  para tabelas futuras.
- `config/database_roles.php` com `append_only_tables`: o projeto registra as
  tabelas só-acréscimo dele (com `updatable_columns` opcional); as três do kit
  não saem.
- `php artisan db:check-roles`: código 1 se a conexão da aplicação for
  superusuário, puder criar papéis ou ignorar RLS, for dona do banco, do
  esquema ou de tabela registrada, puder criar no esquema ou tiver privilégio
  proibido numa tabela registrada; 0 = papéis separados; 2 = não deu para
  conferir.
- **Extensão do Larastan em cada pacote com tabelas**
  (`vendor/twstec/kit-*/extension.neon`, #31): a análise do projeto enxerga
  as colunas e os casts dos models do kit sem listar as migrations dos pacotes
  à mão; os starters incluem a de cada pacote instalado pelo
  `phpstan.modules.php`. A simulação da instalação publicada prova com uma
  sonda (erro de nulidade proposital numa coluna do kit reprova a análise).
- `composer analyse` nos starters.
- `AccountDirectory::roleOf()` e `memberSince()`: papel (`AccountRole`) e data
  de entrada de quem veio de `members()`, com tipo.
- Tipos para a análise estática: o contrato `AuthUser` traz `email`
  (`string`) e só model Eloquent o implementa (`@phpstan-require-extends`); as
  traits do `twstec/kit-auth` declaram os casts que aplicam.
- **Projeto criado (#34):**
  - Dependabot modelo em `.github/dependabot.yml` (o instalador o põe no
    lugar, sem sobrescrever um existente): Composer, npm, GitHub Actions,
    imagens e compose, semanal e agrupado; `twstec/*` num grupo próprio; a
    versão major do PostgreSQL fica de fora (exige migração de dados).
  - `scripts/e2e` e um job de E2E opcional no CI base, só no disparo manual,
    com `.env` efêmero gerado no job e nenhum segredo do repositório.
  - Modelo opcional, desligado por padrão, de verificação local com selo:
    `scripts/verificar --selo [--e2e]` publica o commit status
    `verificacao-local` no SHA exato (zero minutos de Actions),
    `scripts/instalar-hooks` liga o `pre-push` que o exige e
    `scripts/promover` leva o commit adiante só por fast-forward; branches e
    contexto por `VERIFICACAO_*`.
- A simulação da instalação publicada valida o Dependabot contra o schema
  oficial, passa o CI base pelo actionlint e os scripts pelo ShellCheck, e
  roda o `db:check-roles` no projeto criado.

### Corrigido

- **Análise estática dos starters ampliada para `bootstrap/`, `config/`,
  `database/` e `routes/`** (nível 8, sem baseline): `config/filesystems.php`
  e `config/horizon.php` passavam `env()` (`bool|string`) direto a
  `rtrim()`/`Str::slug()`. Projeto sem algum módulo opcional também passa (o
  mapa de módulos ganhou os arquivos mistos dessas pastas).
- **Fila — job como closure "concluído sem executar".** Vem do
  `laravel/serializable-closure`, não do kit: com duas closures na mesma linha
  (`Accounts::actingAs($conta, fn () => dispatch(function () { ... }))`), ele
  serializa a de fora; o worker só reenfileira a closure e marca o job como
  `DONE`. Testes novos garantem que a closure enfileirada roda o corpo com o
  contexto de conta (conta, modo sistema, sem conta, fila `sync`) e o
  `correlation_id` de quem a enfileirou; `docs/tenancy.md` ("Jobs") traz a
  regra: closure de job nunca na mesma linha de outra closure; prefira classe
  de job.

### Documentação

- `docs/producao.md`, "Papéis do PostgreSQL": os `GRANT`/`REVOKE` exatos e os
  privilégios padrão para banco gerenciado.
- `docs/instalacao.md`: dependência PHP pelo Composer do container `app` (a
  imagem `composer:2` não tem bcmath/gd/pcntl/intl); a automação opcional do
  projeto e o ruleset do GitHub que a acompanha.

## [2.0.0-beta.16] — 2026-10-28

Revisão de segurança antes da divulgação do kit como código aberto (login,
sessões, painel `/admin`, idempotência, uploads, convites, ambiente de
desenvolvimento, instalador e produção), webhooks de saída mais robustos
(nenhum evento se perde com o endpoint fora do ar), análise estática no
projeto criado mesmo sem módulos opcionais, compatibilidade com o Filament
5.11 e a conferência de que todo pacote está no Packagist depois da
publicação.

### Atenção ao atualizar

- **Senha mínima de login passa de 6 para 8 caracteres** (`AUTH_PASSWORD_MIN`)
  para quem não define a variável. Senhas antigas continuam entrando; vale
  para as novas.
- **Trocar a senha ou ligar/desligar o segundo fator encerra as outras
  sessões** da conta e invalida os cookies "lembrar de mim" (quem fez a
  mudança continua logado). Um middleware novo entra no grupo `web`.
- **`/horizon` exige a permissão `horizon.access`** (de fábrica: `owner` e
  `operations`); `support` e auditoria deixam de abrir. Projeto com
  `config/admin.php` publicado: acrescente `'horizon.access'` ao papel que
  deve abrir o dashboard.
- **Demonstração fechada fora de `local` e `testing`** (antes, só em
  `production`), salvo o opt-out declarado.
- **Uploads:** disco de uploads público é recusado em produção; `url()` de um
  disco que não assina lança exceção em vez de devolver a URL sem assinatura;
  chave de API vinculada a projetos recebe 403 em `POST /api/v1/uploads`.
- **Arquivos de starter que não chegam pelo Composer** (copie à mão no
  projeto): `docker-compose.prod.yml`, `.env.prod.example` (variável nova
  `PROD_SERVER_NAMES`), `docker/nginx/prod.conf`, `docker/nginx/Dockerfile`,
  `docker/nginx/server-names.envsh`, `docker/php/entrypoint-prod.sh`,
  `config/livewire.php`, `config/auth.php`, `config/uploads.php`, no React
  `app/Http/Responses/Inertia/SessionEndedResponse.php` e o registro dele no
  `AppServiceProvider`,
  `app/Providers/HorizonServiceProvider.php`, `phpstan.modules.php`,
  `phpstan.neon.dist`, `scripts/verificar`, `docker/dev/ci.yml`,
  `package-lock.json` (dependências do front) e os `.env.example`. Num
  projeto existente, as dependências PHP com aviso saem com
  `composer update livewire/livewire symfony/mime`. No Livewire, também
  `app/Livewire/Profile.php` e `app/Livewire/Concerns/ConfirmsSensitiveAction.php`
  (e a view do modal); no React, `app/Http/Controllers/Panel/PasswordController.php`.
- **Monorepo:** rode `scripts/preparar-dev` uma vez — o ambiente de
  desenvolvimento não tem mais senha padrão.

### Segurança

- **Login: tentativa de senha sem limite real.** O bloqueio contava
  "e-mail + IP exato": trocando de endereço IPv6 (uma rede inteira por
  máquina) ou usando uma botnet, dava para testar senhas de uma conta sem
  parar. Agora o IPv6 conta pelo prefixo, há um teto por conta somando todas
  as origens (`AUTH_LOGIN_MAX_ATTEMPTS_PER_ACCOUNT`, padrão 20) e a
  redefinição de senha por e-mail tira a conta do bloqueio. O código do
  segundo fator e o limitador `sensitive` também contam o IPv6 pelo prefixo.
- **Sessões antigas sobreviviam à troca de senha.** Redefinir ou trocar a
  senha, ou ligar o segundo fator, não derrubava a sessão de quem já estava
  dentro. Agora cada sessão guarda uma impressão da senha e do segundo fator;
  a que não confere mais é encerrada na requisição seguinte, com qualquer
  driver de sessão.
- **Senha errada com limite por conta nas próprias regras**
  (`AUTH_PASSWORD_CONFIRMATION_MAX_ATTEMPTS`, padrão 5;
  `AUTH_PASSWORD_CONFIRMATION_LOCKOUT_MINUTES`, padrão 15): senha atual,
  senha de transação e envio do código da ação sensível — no Livewire essas
  ações não tinham limite nenhum. A recusa "senha de transação igual à de
  login" deixa de servir para adivinhar a senha de login.
- **Login confere a senha uma vez só**, também para conta inativa: o tempo de
  resposta não revela mais quais contas estão bloqueadas.
- **Livewire:** a senha de transação digitada no modal sai do estado do
  componente logo após o envio do código.
- **`/admin`: um papel não age sobre quem está acima dele.** A `operations`
  podia editar um `owner` (trocar e-mail e senha e entrar como ele),
  bloqueá-lo ou excluí-lo. Agora ninguém edita, bloqueia, desbloqueia, exclui
  (nem pede ou aprova a exclusão) nem marca o e-mail de quem tem papel que ele
  não poderia conceder — na tela e no servidor. E-mail trocado pelo painel
  volta a "não verificado"; trocar e-mail ou senha renova o "lembrar de mim".
- **`/admin` com as mesmas proteções do login do aplicativo:** o login do
  painel usa os mesmos contadores de bloqueio (IPv6 pelo prefixo e o teto por
  conta somando `/login` e `/admin/login`), e ligar ou desligar o segundo
  fator em outro lugar encerra também as sessões abertas no painel (páginas e
  ações Livewire), que voltam ao login do painel.
- **`/horizon` respeita os papéis do painel** (permissão `horizon.access`).
- **Idempotência: a retomada de uma chave podia executar a operação duas
  vezes.** Agora ela só vale sobre a linha que ainda está no estado que a
  justificou; se a execução dona conclui no meio, a repetição recebe o
  replay. A documentação diz que a retomada do modo `transactional` só é
  segura quando todo o efeito está no banco (chamada a provedor externo: modo
  normal, sem retomada, e a idempotência do provedor).
- **Chaves de API:** a chave criada ou rotacionada pela API não vale além da
  validade da chave autenticada (herda a validade quando omitida; além dela,
  403 `api_key_expiry_exceeded`).
- **Uploads:** envio pela API exige chave de conta; a URL falha fechada; disco
  público recusado em produção; a entrega do confidencial gerado no `/admin`
  confere de novo a permissão `uploads.view_confidential`; o upload temporário
  do Livewire não pré-visualiza mais SVG, áudio nem vídeo e tem o teto dos
  uploads.
- **Convites:** revogar e reenviar só valem com o convite ainda aberto (sem
  corrida com o aceite); reenviar um expirado passa pelas recusas da criação
  (já é membro, outro pendente, limite).
- **Ambiente de desenvolvimento do monorepo** publicava banco, Redis (sem
  senha), Mailpit e os sites em todas as interfaces, com senha fixa. Agora só
  em 127.0.0.1 (`DEV_BIND` para abrir), sem senha padrão (`scripts/preparar-dev`
  gera), e o Redis exige senha.
- **Instalador em container:** só a escolha e a reserva do volume têm o
  socket do Docker; Composer e npm rodam sem ele, o `npm ci` sem scripts e as
  imagens com versão exata (`twstec-kit-instalar:2`).
- **nginx de produção só atende os nomes do site** (host do `APP_URL` ou
  `PROD_SERVER_NAMES`): Host desconhecido recebe 444, SNI desconhecido é
  recusado, e o redirecionamento para HTTPS não reflete mais o Host.
- **Demonstração fechada fora de `local` e `testing`**; o segredo de exemplo
  da landing usa um valor obviamente fictício.
- **`.env` criado pelo instalador com permissão 0600.**
- **Ações do CI e do CodeQL fixadas por commit**, com trava no CI.
- **Dependências PHP dos starters com aviso de segurança** atualizadas:
  `livewire/livewire` 4.4.8 (desvio do `#[Authorize]`, GHSA-mhf7-xp6r-6qrc) e
  `symfony/mime` 8.1.10 (injeção de cabeçalho de e-mail, CVE-2026-45070).

### Corrigido

- **Admin com o Filament 5.11:** o estado de tabela salvo com os nomes da 1.x
  continua migrando (formato novo da chave de sessão); a suíte passa no 5.8 e
  no 5.11.
- **Produção:** o `public/` é sincronizado no volume do nginx sem deixar
  arquivo velho, e falha na cópia derruba a subida; healthchecks no app, no
  Redis e no nginx, com cada serviço subindo na ordem do pronto.
- **Instalador:** os comandos de terminar mostrados levam aspas quando a pasta
  tem espaço ou aspa.
- **Simulação da instalação** só apaga a pasta que ela mesma criou.
- **E2E do monorepo** lê o Mailpit por 127.0.0.1.
- **E2E de webhooks** confere o texto genérico do destino recusado (e que o
  motivo exato não aparece), como a tela passou a mostrar.

- **Webhooks: endpoint desativado não perde mais eventos.** A desativação
  automática exige as falhas seguidas (`WEBHOOKS_DISABLE_AFTER_FAILURES`) **e**
  um tempo sem nenhum sucesso (`WEBHOOKS_DISABLE_AFTER_HOURS`, padrão 72 h; 0 =
  só a contagem). Com o endpoint desativado (à mão ou por falhas), as entregas
  em aberto e os eventos novos ficam no status novo `paused`; ao reativar, as
  pausadas dentro da retenção voltam para a fila (as mais velhas viram falha,
  com o motivo). O `webhooks:prune` trata a pausada como resolvida.
- **Webhooks: entrega presa "em envio".** Erro antes de gravar a tentativa
  (segredo que não decifra, conta que sumiu, DNS) vira tentativa falha
  registrada, com texto genérico na tela e o detalhe no log, e segue as novas
  tentativas; não conta para desativar o endpoint. Entrega abandonada que já
  usou todas as tentativas é encerrada como falha, em vez de reservada para
  sempre.
- **Webhooks: reenvio manual.** Só volta para "pendente" se a entrega
  continua no estado lido (sem corrida com o worker), e a falha do reenvio
  não cancela as novas tentativas automáticas que faltavam.
- **Webhooks: reserva conferida.** O resultado só é gravado se a reserva
  ainda é da tentativa; o prazo da reserva nunca fica abaixo do tempo máximo
  do job + 30 s. A nova tentativa com atraso não gera job repetido na fila.
- **Webhooks: índices** para a limpeza e a exclusão em escala
  (`webhook_deliveries.webhook_event_id`, `webhook_events.created_at` e um
  índice parcial das entregas em aberto), numa migration nova.
- **Webhooks: liberações de desenvolvimento só em ambiente listado.**
  `WEBHOOKS_REQUIRE_HTTPS=false` e `WEBHOOKS_ALLOWED_PRIVATE_NETWORKS` valem só
  nos ambientes de `WEBHOOKS_RELAXED_ENVIRONMENTS` (padrão `local,testing`;
  nunca `production`). Antes, qualquer `APP_ENV` diferente de `production`
  (staging, sandbox) as aceitava.
- **Webhooks: destino recusado sem detalhe na tela.** "Nome não resolve",
  "endereço interno" e "metadados de nuvem" mostram o mesmo texto (o motivo
  fica na trilha e no log) — a tela não serve mais para sondar o DNS interno.
- **Webhooks:** o endereço de metadados IPv6 do GCP (`fd20:ce::254`) entra na
  lista bloqueada; o reenvio recusa entregas criadas antes da última troca da
  URL do endpoint; os textos sobre o segredo dizem que ele pode ser revelado
  de novo, com confirmação.
- **Projeto criado sem algum módulo opcional reprovava na análise estática**
  (ex.: sem webhooks, 27 erros no `WebhooksController`). O
  `phpstan.modules.php` novo de cada starter confere o `vendor/` e tira da
  análise as telas do módulo ausente (que continuam no `app/` para o
  `tws:add`); com todos os módulos, não tira nada.
- **Dependências do front dos starters** com falha de segurança conhecida
  (`vite` e `concurrently`, 2 altas e 2 críticas nas de produção) atualizadas.

### Adicionado

- **Contrato de resposta `SessionEndedResponse`** (twstec/kit-auth), para a
  sessão encerrada por troca de senha ou do segundo fator; o starter React
  traz a versão Inertia (carga completa no login, com o aviso).
- **Larastan no `scripts/verificar` e no CI do projeto criado** (antes só no
  CI do kit), com teste que exige a etapa nos dois. A simulação da instalação
  publicada roda o Larastan também nos projetos sem módulos opcionais.
- **Publicação que falha fica vermelha** (`split.yml`). O `twstec/kit-webhooks`
  da beta.15 nunca chegou ao Packagist: o `SPLIT_TOKEN` não tinha o espelho,
  o push levou 403, a ação de split engoliu o erro e o job saiu verde com o
  espelho vazio. Agora cada split confere no espelho a tag e a branch `main`,
  e, depois do aviso, cada pacote da lista precisa responder no Packagist com
  a versão da tag (pega também o espelho nunca registrado).

### Documentação

- **Para a comunidade:** `CODE_OF_CONDUCT.md` novo; `SECURITY.md` com o
  e-mail de contato do mantenedor além do canal privado do GitHub;
  `CONTRIBUTING.md` diz que pull requests são bem-vindos (contra
  `desenvolvimento`, sob a licença MIT); o "New issue" do GitHub aponta o
  canal privado para vulnerabilidades.
- `docs/webhooks.md`: a ordem de chegada não é garantida (o receptor compara
  o `created_at` ou consulta o estado atual); o comportamento novo acima e as
  variáveis novas, também nos `.env` de exemplo dos starters.
- `docs/testes.md` e `docs/instalacao.md`: a análise estática no projeto
  criado e o mapa dos módulos opcionais.
- `README.md`: o `git clone` com o endereço real do repositório; as portas
  do ambiente do monorepo dizem o que ajustar no `.env` de cada starter e
  como rodar uma segunda cópia (`docker compose -p`);
  `docs/autenticacao.md`, `docs/admin-e-dashboards.md`, `docs/filas.md`,
  `docs/api.md`, `docs/uploads.md`, `docs/tenancy.md`, `docs/producao.md` e
  `docs/seguranca.md` com o comportamento novo.

## [2.0.0-beta.15] — 2026-10-03

Webhooks de saída: o aplicativo avisa outros sistemas quando algo acontece
numa conta, com o envio assinado, a entrega garantida e a proteção contra
SSRF que cada projeto acabaria esquecendo (#24).

### Adicionado

- **Pacote `twstec/kit-webhooks`** (#24, novo, módulo OPCIONAL `webhooks`,
  exige `accounts`):
  - **Disparo:** `Webhooks::dispatch($conta, 'order.created', [...], $projeto)`.
    O evento precisa estar no catálogo (`WEBHOOKS_EVENTS`); vai para cada
    endpoint ativo da conta que o assina (com projeto, os sem projeto e os
    daquele projeto).
  - **Outbox:** o evento e as entregas são gravados no banco, na transação de
    quem disparou, antes da fila; as tentativas vão para a fila depois do
    commit. Fila fora do ar não perde evento: `webhooks:dispatch-pending`
    (agendado a cada minuto) repõe o que não chegou lá, e a falha da fila
    nunca sobe para quem disparou. O corpo do evento fica cifrado no banco.
  - **Assinatura:** `X-Webhook-Signature: t=<timestamp>,v1=<hex>` —
    HMAC-SHA256 de `timestamp.corpo` com o segredo do endpoint; um `v1` por
    segredo vigente durante a convivência de uma rotação. `X-Webhook-Id` e o
    `id` do corpo são o id do EVENTO, o mesmo em toda tentativa e reenvio,
    para o receptor deduplicar. Exemplo de verificação em PHP
    (`examples/verify-signature.php`) e em Node, com tolerância de tempo e
    comparação em tempo constante — o mesmo código que os testes usam.
  - **Segredo:** gerado no servidor (`whsk_` + 256 bits), mostrado uma vez,
    guardado cifrado com a `APP_KEY` (o HMAC precisa dele em claro). Revelar
    e rotacionar (com convivência configurável dos dois segredos) são ações
    sensíveis, na trilha de auditoria. Criar e alterar o endpoint também.
  - **SSRF:** a política de destino roda no cadastro, na edição, na
    reativação e em cada envio, com o DNS resolvido na hora. Só HTTPS em
    produção; recusa loopback, redes privadas, CGNAT, link-local, metadados
    de nuvem, reservados, os equivalentes IPv6 (e as formas que carregam um
    IPv4 dentro), host em forma disfarçada de IP e credencial na URL; todos
    os endereços resolvidos precisam passar. O envio conecta no IP conferido
    (`CURLOPT_RESOLVE`) e confere a conexão antes do primeiro byte
    (`CURLOPT_PREREQFUNCTION`): o rebinding é recusado. Sem redirect, sem
    proxy, só o esquema conferido, tempo curto. As recusas vão para a trilha
    (cadastro) ou para o log de entregas e o log da aplicação (envio).
  - **Entrega:** fila com o job cifrado e só com ids; reserva no banco contra
    envio duplo; novas tentativas com backoff configurável (1 min, 5 min,
    30 min, 2 h, 12 h); endpoint desativado depois de N falhas seguidas
    (padrão 20), com aviso por e-mail ao dono e aos admins e linha na trilha.
  - **Log de entregas:** status, tentativas, duração, IP da conexão, erro sem
    URL e o trecho da resposta cortado (1 KB) e redigido; o `correlation_id`
    liga a tentativa à trilha de saída (`outbound_http_logs`, que não grava
    cabeçalho, assinatura nem corpo). O webhook não leva o correlation id
    interno ao receptor.
  - **Reenvio manual** auditado (`webhook_delivery.resent`, com quem pediu) e
    evento de teste (`webhook.ping`), com limite por conta.
  - **Papéis:** todo membro vê; dono e admin gerem. Conta alheia = 404.
  - **Exclusão:** endpoints, eventos, entregas e tentativas saem com a conta
    (e com o projeto); a pessoa excluída perde a autoria do que criou.
    Webhooks não impedem exclusão. `webhooks:prune` apaga eventos com mais de
    30 dias.
- **Telas de webhooks nos dois starters** (`/webhooks`, item "Webhooks" no
  menu, só com o módulo): endpoints, log de entregas com as tentativas e
  reenvio na mesma tela, sobre as Actions do pacote. Testes de tela e E2E
  (`tests/e2e/webhooks.spec.*`, com um receptor local que confere a
  assinatura).
- **Instalador e comando único:** o módulo `webhooks` em `tws:install`,
  `tws:add` e no menu do `twstec/kit`, com a regra "exige contas".
- **Publicação:** o espelho `kelvindk9w/twstec-kit-webhooks` na lista do
  split e da simulação da instalação publicada.

### Mudado

- `Twstec\Kit\Foundation\Kit` conhece o módulo `webhooks` (opcional, exige
  `accounts`).
- `AccountAudit` (`twstec/kit-accounts`) aceita o enum de ações de outro
  pacote do kit (qualquer enum com valor em texto), para os webhooks
  gravarem pela mesma porta.

### Segurança

- **Chave de API criada no starter Livewire com a restrição de projetos
  perdida** (defeito publicado desde a 1.0.0, em todas as versões até a
  2.0.0-beta.14): as caixas de seleção da tela de chaves de API (`<x-checkbox>`
  com `wire:model` de lista) não sincronizavam no navegador. Os projetos
  marcados na criação não chegavam ao servidor, e a chave nascia **valendo
  para a conta toda**, mais ampla do que a pessoa pediu. A edição dos projetos
  de uma chave (o modal) também não gravava o que fosse marcado. Os escopos
  granulares marcados também não chegavam, mas a criação era recusada
  ("formato recurso:acao"), sem gerar chave. O starter React não tinha o
  defeito. Ver "Corrigido" e "Atualizando".
- **"Todas as permissões" é escolha explícita no starter React:** o envio da
  tela de chaves sem o campo `all_scopes` (pedido vazio ou malformado) é
  recusado, em vez de valer como "todas" (`*:*`) por omissão. No Livewire, o
  interruptor é estado da tela, ligado e visível por padrão.
- **Sem escalada de privilégio na API v1** (`twstec/kit-accounts`): uma chave
  de API com o escopo `api-keys:create` (ou `api-keys:rotate`,
  `api-keys:assign`) conseguia criar chave mais ampla que ela mesma — com
  `scopes` omitido, a chave nova saía `*:*` —, rotacionar uma chave mais ampla
  (e receber a secreta nova dela) e editar os projetos de uma chave mais ampla.
  A criação e a rotação já exigiam a ação sensível (senha de transação e
  código por e-mail), então não havia escalada sem a pessoa; ainda assim, uma
  credencial restrita gerava uma mais ampla. Agora a regra mora no
  `ApiKeyService`: pela API, a chave criada, rotacionada ou editada tem de
  caber na chave autenticada — escopos (com curinga: `orders:*` cobre
  `orders:create`; `*:*` só quem tem `*:*`) e, se ela for restrita, projetos.
  **`scopes` omitido herda exatamente os escopos da chave autenticada**,
  nunca `*:*`. A recusa é `403` com código estável no envelope
  (`api_key_scope_exceeded` ou `api_key_projects_exceeded`) e fica na trilha
  (`api_key.privilege_exceeded`, contexto `api`). Pelo painel, vale o papel da
  pessoa na conta, como antes. Ver `docs/api.md`, "Sem escalada de privilégio
  pela API".

### Corrigido

- **`<x-checkbox>` do starter Livewire:** os atributos que carregam o estado
  (`wire:model`, `value`, `data-*`, `aria-*`) vão para o `input`, não mais
  para a `label`; o valor padrão continua `"1"` (caixa única de formulário).
  Uma lista de caixas com `wire:model` passa a sincronizar no navegador, em
  qualquer tela. A tela de webhooks passou a usar o componente. E2E novo
  (`tests/e2e/api-key-scopes.spec.js`) cria chaves com escopos e projetos
  marcados e confere, pela API v1 com a própria chave, que ela pode
  exatamente o que foi marcado.
- **502 no nginx do starter React com cabeçalho de resposta grande:** uma tela
  com muitos módulos (a de webhooks) passava de 4 KB de cabeçalhos (o `Link`
  de pré-carregamento do Vite, a CSP, os cookies) e o nginx respondia "upstream
  sent too big header". O `prod.conf`, o `nginx.conf.template` de
  desenvolvimento do projeto e o `react-dev.conf` do monorepo ganharam
  `fastcgi_buffer_size 32k` e `fastcgi_buffers 8 32k`.
- **Limpeza do E2E sob o limite de borda:** a busca do `/admin` que confere a
  exclusão das pessoas criadas espera o `Retry-After` quando recebe 429 (a
  rodada inteira divide o limite por IP), em vez de acusar sobra.

### Atualizando da 2.0.0-beta.14

- **Starter Livewire — chaves de API:** troque o
  `resources/views/components/checkbox.blade.php` do seu projeto pelo da
  versão nova (ou aplique a mesma regra: os atributos, menos a classe, no
  `input`). Depois, **confira as chaves criadas pela tela** que deviam estar
  restritas a projetos: as que estão "para a conta toda" sem a pessoa ter
  escolhido isso nasceram sem a restrição. Restrinja-as pela tela (o modal de
  projetos já funciona) ou rotacione/revogue. Uma consulta para achá-las:
  `ApiKey::query()->where('restricted_to_projects', false)->get()` em modo
  sistema, conferindo com quem as criou.
- **Starter React em produção:** aplique no `docker/nginx/prod.conf` do seu
  projeto as duas linhas de `fastcgi_buffer*` (ver "Corrigido").
- **Clientes da API v1 que criam ou rotacionam chaves** (mudança de
  contrato):
  - `POST /api/v1/api-keys` **sem `scopes`** passa a herdar os escopos da
    chave que fez a chamada (antes: `*:*`). Quem chama com uma chave `*:*`
    não vê diferença; com uma chave restrita, a chave nova sai com os mesmos
    escopos dela. Mande `scopes` para escolher menos.
  - Pedir escopo que a chave autenticada não tem, rotacionar ou editar chave
    mais ampla que ela responde `403` com `api_key_scope_exceeded` (ou
    `api_key_projects_exceeded`). Trate o `code`, não a mensagem.
  - Para gerar uma chave mais ampla, use o painel (dono ou admin da conta) ou
    uma chave `*:*`.
- **Quer webhooks?** `php artisan tws:add webhooks` (com o `twstec/kit-accounts`
  instalado) ou `composer require "twstec/kit-webhooks:^2.0@beta"` e
  `php artisan migrate`. Depois, declare os eventos em `WEBHOOKS_EVENTS`,
  dispare com `Webhooks::dispatch(...)` dentro da transação da mudança e dê
  às contas uma tela (os starters trazem as deles). Fila e agendador
  precisam estar rodando. Detalhes em `docs/webhooks.md`.
- **Não quer:** nada muda.
- **Projeto criado só com a base pelo comando único/instalador:** a lista de
  módulos opcionais agora tem quatro; para "só a base", use
  `--without=accounts,uploads,admin,webhooks` (o instalador recusa
  `webhooks` sem `accounts`).
- **Troca da `APP_KEY`:** com webhooks, ponha a anterior em
  `APP_PREVIOUS_KEYS` — os segredos dos endpoints e os corpos dos eventos
  pendentes são cifrados com ela.

## [2.0.0-beta.14] — 2026-10-03

A API ganha idempotência nas escritas: o cliente que reenvia um `POST` com o
mesmo cabeçalho `Idempotency-Key` recebe a resposta original, sem a operação
rodar de novo, mesmo com duas tentativas ao mesmo tempo (#20).

### Adicionado

- **`Idempotency-Key` nas escritas da API** (#20, `twstec/kit-foundation`):
  middleware `idempotent`, ligado por rota ou grupo, em `POST` e `PATCH`
  (`IDEMPOTENCY_METHODS`).
  - **Repetição** com a mesma chave e a mesma requisição: devolve o status e
    o corpo da original, byte a byte, sem executar. Vem com
    `Idempotent-Replayed: true` e `X-Original-Correlation-Id`; o
    `X-Correlation-Id` é o do próprio replay.
  - **Recusas** no envelope de erro, com código estável e sem executar:
    - mesma chave com outra requisição: `422 idempotency_key_reused`;
    - mesma chave ainda em execução: `409 idempotency_request_in_progress`,
      com `Retry-After`. Com `IDEMPOTENCY_WAIT_MS`, a segunda espera um pouco
      e recebe o replay;
    - chave fora do formato (16 a 255 caracteres de uma lista branca):
      `400 idempotency_key_invalid`;
    - rota com `idempotent:required` e sem a chave:
      `400 idempotency_key_missing`.
  - **Corrida decidida pelo banco:** a linha "em processamento" entra com
    `INSERT … ON CONFLICT DO NOTHING` sobre a unicidade (escopo, chave), na
    tabela nova `idempotency_keys`. De duas requisições simultâneas, só uma
    executa. Não depende do cache.
  - **Escopo:** conta + chave de API na API; conta + pessoa na sessão; só
    com a base, a pessoa. A mesma chave em contas ou credenciais diferentes
    são chaves diferentes. Sem ninguém identificado, a requisição com chave
    é recusada (falha fechada).
  - **Nada em claro do cliente:** a chave e o escopo ficam só em SHA-256. O
    corpo da requisição nunca é guardado, só o hash de uma forma canônica
    (método, caminho, query e corpo normalizado; JSON e formulário
    documentados em `docs/api.md`). O log leva uma impressão curta do hash,
    nunca a chave.
  - **Resposta guardada cifrada** com a `APP_KEY`, só enquanto a chave vale
    (`IDEMPOTENCY_TTL_HOURS`, 24 h). A poda `idempotency:prune` roda de hora
    em hora, agendada pelo pacote.
  - **Rotas que exibem um segredo uma vez** (`withhold`): o corpo não é
    guardado, nem cifrado. A repetição diz "já processada", com só os campos
    de uma lista branca (`keep`), e nunca reexibe o segredo.
  - **Falhas não congelam a chave:** erro de servidor, exceção e erro de
    validação liberam a chave para a próxima tentativa. O 422 congela com
    `IDEMPOTENCY_FREEZE_VALIDATION_ERRORS=true`, e outros 4xx só se
    listados em `IDEMPOTENCY_FREEZE_CLIENT_ERRORS`.
  - **Resultado indeterminado não executa de novo:** quando o processo morre
    ou a gravação da conclusão falha depois de a rota gravar, a chave fica
    "em processamento". Por padrão ela nunca é retomada e responde `409` até
    vencer, e o cliente consulta o recurso antes de repetir com uma chave
    nova. Com `IDEMPOTENCY_ABANDONED_TAKEOVER_SECONDS` > 0, ela é retomada
    depois do prazo, com o risco de efeito duplicado documentado.
  - **Modo transacional** (`idempotent:transactional`): a rota e a conclusão
    da chave são confirmadas na mesma transação. Um `5xx` ou uma falha ao
    concluir desfazem a escrita da rota, e a execução abandonada é retomada
    com segurança depois de `IDEMPOTENCY_LOCK_SECONDS`. Serve para efeito
    todo no banco.
  - **Ordem garantida:** o middleware roda depois da autenticação, do
    limite e da autorização, em qualquer ordem declarada na rota.
  - **Trilha:** recusas, replays e liberações no canal `request_log`
    (`api.idempotency.*`), com o correlation id.
- **API v1 com idempotência** (`twstec/kit-accounts`): os `POST` aceitam a
  chave, opcional.
  - `POST /projects` repete a resposta original.
  - `POST /api-keys` e `POST /api-keys/{uuid}/rotate` não guardam a secreta.
    A repetição devolve o `uuid`, o código público e a chave pública, sem
    reexibir a secreta, e não consome um token de ação sensível novo.
  - O escopo é o `TenantIdempotencyScope`. Um resolvedor do aplicativo vence.
- **Upload pela API com idempotência** (`twstec/kit-uploads`): o
  `POST /api/v1/uploads` aceita a chave, opcional.
  - O reenvio do mesmo arquivo não grava de novo, nem no banco nem no
    armazenamento.
  - Outro arquivo com a mesma chave recebe `422`. O conteúdo do arquivo entra
    no hash, não só o nome.
  - A URL assinada, credencial enquanto vale, não é guardada nem reexibida.
    A repetição devolve identificadores, tipo, tamanho, hash e situação.
  - A API v1 não tem consulta de upload. Como obter uma URL nova está em
    `docs/uploads.md`.
- **Código próprio no envelope de erro** (`twstec/kit-foundation`): uma
  exceção que implementa `ProvidesApiErrorCode` sai com o `code` dela, mais
  específico que o do status.
- **Testes de concorrência real** nos dois starters
  (`tests/Feature/Api/IdempotencyConcurrencyTest.php`): dois processos no
  PostgreSQL, sem e com a espera curta, sempre com uma escrita só.
- **Sem chave de cifra, nada executa:** a requisição com `Idempotency-Key`
  sem `APP_KEY` utilizável é recusada antes de a rota executar (500 genérico
  e `api.idempotency.encryption_unavailable` no log, nível crítico), em vez
  de executar e deixar a chave presa com o efeito gravado. Sem a chave, a
  rota segue normal.

### Atualizando da 2.0.0-beta.13

- **Rode `php artisan migrate`:** a tabela `idempotency_keys` vem do
  foundation. Não publique a migration.
- **Agendador:** a poda `idempotency:prune` entra sozinha, de hora em hora.
  Para outro horário, use `IDEMPOTENCY_PRUNE_SCHEDULE`.
- **`.env`:** as variáveis `IDEMPOTENCY_*` são opcionais, e os padrões valem
  sem elas. A lista comentada está no `.env.example` dos starters.
- **Rotas do projeto:** para proteger uma escrita, acrescente `idempotent`
  (ou `idempotent:required`) depois da autenticação. Em rota que exibe um
  segredo uma vez, use `HandleIdempotencyKey::using(withhold: true, keep: [...])`.
  Confirmação de uso único vai depois do `idempotent`. Grave dentro de
  transação, porque um `5xx` libera a chave. O passo a passo está em
  `docs/api.md`, "Idempotência".
- **Clientes da API v1:** nada muda sem o cabeçalho. Um cliente que já
  mandava `Idempotency-Key` por conta própria passa a ter a regra aplicada,
  com o formato validado.

## [2.0.0-beta.13] — 2026-10-02

O E2E dos starters passa a funcionar com o segundo fator obrigatório e com o
cadastro fechado, e quem acaba de configurar o segundo fator não espera mais
o intervalo de reenvio para a primeira ação sensível (#36). As duas lacunas
foram achadas no uso real de um projeto criado pelo kit.

### Mudado

- **Família própria para o código da configuração do segundo fator** (#36,
  `twstec/kit-auth`): o código pedido na tela de configuração do segundo
  fator obrigatório tem agora a finalidade `VerificationPurpose::TwoFactorSetup`,
  separada da confirmação de segurança (`SensitiveAction`). A primeira ação
  sensível logo depois da configuração (criar chave de API, transferir uma
  conta) manda o código na hora, em vez de "Aguarde N segundos". Ela continua
  pedindo a senha de transação e um código novo. O código de uma família não
  vale na outra, e dentro de cada uma o intervalo de reenvio continua
  valendo. O e-mail é o mesmo da confirmação ("Seu código de verificação").
  O `SensitiveActionService` ganhou `sendTwoFactorSetupCode()` e
  `confirmTwoFactorSetupCode()`, e só o `TwoFactorSetupController` os usa. A
  outra saída avaliada, tratar a configuração recém-concluída como
  confirmação recente e dispensar o código da ação seguinte por uma janela,
  foi descartada porque abriria uma janela de ações sensíveis sem o e-mail.
  O porquê está em `docs/autenticacao.md`, "Segundo fator obrigatório".

### Corrigido

- **E2E com o segundo fator obrigatório** (#36, nos dois starters): com
  `AUTH_TWO_FACTOR_REQUIRED=admins|all` a suíte não passava do login. Agora:
  - `tests/e2e/fixtures.php` liga o segundo fator (e a senha de transação
    que ligar exige) em quem a regra alcança (`TwoFactorRequirement::appliesTo`)
    e apaga os códigos de verificação que as pessoas fixas tinham;
  - o `global-setup` (painel e `/admin`) e os testes de login pela tela leem
    o código real no Mailpit;
  - os testes de login pela tela usam pessoas fixas próprias
    (`login-e2e@example.com` e, no React, `admin-login-e2e@example.com`),
    para não esbarrar no intervalo de reenvio de quem o `global-setup`
    acabou de logar;
  - a limpeza do Livewire reusa a sessão do `/admin` gravada pelo
    `global-setup` em vez de logar a cada teste;
  - a pessoa nova que o servidor leva à configuração do segundo fator passa
    por ela (senha de transação, depois o código do Mailpit);
  - as mensagens das pessoas fixas saem do Mailpit no fim da rodada (novo
    `tests/e2e/global-teardown.js` no Livewire).
- **E2E com o cadastro fechado** (`AUTH_REGISTRATION_ENABLED=false`): os
  testes que precisam de uma pessoa nova (segundo fator, contas com membros,
  perfil e chave de API no React) criam a pessoa pelo `/admin` em vez de
  pular. Só o teste do próprio cadastro continua pulando, com o motivo.
- **Rodada do E2E do Livewire sem sobra no banco, no disco e no Mailpit:**
  - o teste da foto de perfil usa uma pessoa nova, apagada no fim pelo
    `/admin` com a foto (registro e arquivo). Antes, a foto ia para a pessoa
    fixa `e2e@example.com` e ficava no banco e em
    `storage/app/private/avatars` a cada rodada;
  - o teste do formulário de contato (só com a demonstração) confere que a
    mensagem chega ao Mailpit, com o texto enviado, e a apaga no fim. Uma
    rede de segurança no `global-teardown.js` apaga a que a fila entregar
    depois, só as que trazem o marcador do E2E.
- O E2E foi conferido verde nos dois starters com `none`, `admins` e `all`,
  com o cadastro aberto e fechado. Como trocar a combinação está em
  `docs/testes.md`, "E2E com segundo fator obrigatório e cadastro fechado".

### Atualizando da 2.0.0-beta.12

- **Nada a migrar no banco.** A finalidade nova cabe na coluna `purpose`. Um
  código de configuração que já estava no ar na hora da atualização deixa de
  valer, e a pessoa pede outro na mesma tela.
- **Testes do projeto que leem o código da configuração** filtrando o e-mail
  por `VerificationPurpose::SensitiveAction` passam a procurar
  `VerificationPurpose::TwoFactorSetup`.
- **E2E:** copie de `tests/e2e/` do starter `fixtures.php`, `global-setup`,
  os arquivos de `support/` e os specs alterados. No Livewire, copie também
  `global-teardown.js` e o `playwright.config.js`. Depois rode o
  `fixtures.php` de novo.

## [2.0.0-beta.12] — 2026-10-02

Três lacunas achadas na atualização de um projeto real: a exclusão chamada por
código (job, comando, serviço) não tinha a recusa limpa nem a trilha (#38), o
starter React não passava na análise estática nível 8 de quem a adota (#35) e
a trava dos testes de módulo opcional acusava o que não é declaração de classe
(#37).

### Adicionado

- **Caminho único de exclusão de pessoa e de conta** (#38), no
  `twstec/kit-accounts`: `Deletion\AccountDeletion::deleteUser($pessoa)` e
  `deleteAccount($conta, $quemPediu)`. Pergunta antes aos verificadores de
  impedimento (e, para a pessoa, à regra do dono de conta com outros
  membros), roda a exclusão com a rede de segurança da chave estrangeira
  `RESTRICT` não declarada e grava a recusa na trilha de auditoria **uma vez
  só**, que fica no banco mesmo quando quem chamou desfaz a transação em
  volta (em qualquer profundidade). A exclusão de conta grava também o
  sucesso. As telas passam a usá-lo: a página da conta nos dois starters, a
  exclusão de pessoa no `/admin` e a execução da aprovação em dois passos. O
  código do aplicativo deve usá-lo também — exemplo em `docs/tenancy.md`, "O
  caminho único de exclusão", e no README do pacote.
- **Análise estática dos starters** (#35): o Larastan (PHPStan com as regras
  do Laravel) entra no `require-dev` dos dois starters, com o
  `phpstan.neon.dist` em **nível 8** no `app/`, **sem baseline**. O CI do kit
  roda a análise nos dois starters a cada push; o projeto criado nasce com ela
  configurada e passando (`./vendor/bin/phpstan analyse`). Ver
  `docs/testes.md`, "Análise estática".

### Mudado

- **`delete()` direto no model da conta é recusado** (#38): fora do caminho
  único, a conta não sai — `DeletionOutsideServiceException` antes de qualquer
  linha sair, com `account.deleted` `denied` na trilha. Um `delete()` solto
  pulava os verificadores, deixava para trás o que é da conta e não avisava
  os uploads para apagar os arquivos.
- **A conta pessoal não sai pelo caminho de exclusão de conta** (#38): ela sai
  junto com a pessoa. Antes, `AccountService::deleteAccount()` aceitava a
  conta pessoal.
- **`AccountService::deleteAccount()`** passa a ser o caminho único por baixo
  (mantido por compatibilidade): ganha a rede de segurança da `RESTRICT`, a
  recusa na trilha e a linha de sucesso.
- **`$pessoa->delete()` direto** continua valendo e perguntando aos
  verificadores no `deleting`; a recusa da regra do dono de conta com outros
  membros (`OwnerOfSharedAccountException`) também passa a ir para a trilha
  (`user.deleted`, `denied`). Só a rede de segurança da `RESTRICT` não
  declarada fica restrita ao caminho único.
- **`/admin`** (#38): `UserAdminGuard::deleteRefusal(Closure)` deu lugar a
  `UserAdminGuard::delete($pessoa)`, que exclui pelo caminho único e lança a
  recusa já gravada (`Support\Exceptions\RecordedDenial`); o
  `Approvals\ExecutionRefused` ganhou `recorded: true` para o serviço de
  aprovações não gravar a mesma recusa duas vezes.
- **Exemplos neutros na documentação, nos textos e nos testes:** os exemplos
  de escopo de chave de API passam a ser `orders:create` e `invoices:*` (a
  mensagem de formato inválido de escopo mudou nos três idiomas), a rota de
  exemplo da ação sensível passa a ser cancelar um pedido, o código de
  impedimento de exemplo passa a ser `retained_records`, e o subtítulo da
  senha de transação cita "exclusão de conta" no lugar do exemplo antigo.
- **Preferência de notificação de exemplo renomeada** nos starters:
  `payment_confirmed` passa a ser `order_confirmed` ("Pedido confirmado").
  É o esqueleto de notificação do produto; nenhum e-mail do kit depende dela.
- **Models dos pacotes com as colunas declaradas** (`@property` em `Account`,
  `AccountMembership`, `ApiKey`, `Project` e `RequestLog`): a análise estática
  de quem usa os pacotes passa a conhecer as colunas, cujas migrations ficam no
  `vendor/`.

### Corrigido

- **Starter React, Larastan nível 8** (#35): a tela de configurar o segundo
  fator (e as do código do login em duas etapas e do aviso de e-mail não
  verificado) lia `$user->email` de um objeto tipado pelo contrato `AuthUser`,
  e a análise recusava (`property.notFound`).
  Passa a usar `getEmailForVerification()` (o mesmo valor). O starter Livewire
  tinha o mesmo padrão e foi corrigido junto. As demais acusações da análise
  nos dois starters também foram corrigidas, sem mudar o comportamento: a
  pessoa que some no meio da sessão (preferência de tema, perfil) recebe a
  mesma recusa do `auth` em vez de um erro, a lista de membros confere o model
  de usuário (`ensure`) e as listas do menu de contas e da página da conta
  saem com tipos exatos.
- **Trava dos testes de módulo opcional** (#37,
  `tests/Feature/Architecture/OptionalModuleTestFilesTest.php`, nos dois
  starters): acusava `Algo::class` no topo de um arquivo de teste como se
  fosse a declaração de uma classe — num projeto real, 91 falsos positivos.
  Reescrita sobre os tokens do PHP: só acusa declaração de verdade
  (`class`/`interface`/`trait`/`enum` com nome, no topo do arquivo ou de um
  bloco `namespace`, que estende, implementa ou usa como trait um tipo de
  módulo opcional ou do Filament — por `use`, apelido, `use` em grupo ou nome
  completo). Não acusa `X::class`, `new X`, `instanceof X`, classe anônima,
  comentário nem texto. A própria trava ganhou os casos que não pode acusar e
  os que tem de acusar, inclusive a classe da 2.0.0-beta.10.

- **Suíte de testes dos starters** (sem efeito no aplicativo): duas
  execuções simultâneas da suíte PostgreSQL no mesmo banco de teste davam
  falhas ao acaso; agora a segunda é recusada logo, com o motivo (trava
  consultiva na `tests/TestCase.php`). O teste dos hosts confiáveis do
  Livewire dependia da ordem da suíte (a lista de hosts é estado estático do
  Symfony e vinha com a sobra do teste anterior) e passa a começar limpo; e o
  teste dos dados semeados da demonstração deixou de variar o número de
  asserções de uma rodada para outra. Os dois testes que comparam a URL
  assinada da foto de perfil gerada duas vezes (perfil do React e menu do
  `/admin`) congelam o relógio: a virada do segundo entre as duas gerações
  mudava a expiração e reprovava ao acaso.

### Atualizando da 2.0.0-beta.11

- **Exclusão por código:** troque `$conta->delete()` (agora recusado) e
  `AccountService::deleteAccount()` por
  `app(AccountDeletion::class)->deleteAccount($conta, $quemPediu)`, e
  `$pessoa->delete()` em job ou comando por
  `app(AccountDeletion::class)->deleteUser($pessoa)` — para ter a recusa limpa
  da `RESTRICT` e a trilha. Quem recebe a recusa só mostra o motivo: ela já
  está na trilha.
- **Código que chamava `UserAdminGuard::deleteRefusal(fn () => ...)`:** use
  `UserAdminGuard::delete($pessoa)` e trate `RecordedDenial`.
- **Preferência de notificação:** quem usava a chave de exemplo
  `payment_confirmed` em `config/notifications.php` mantém a dele (o arquivo
  é do projeto); quem adotar a nova `order_confirmed` perde a escolha gravada
  com o nome antigo e volta ao padrão.
- **Trava dos testes:** troque `tests/Feature/Architecture/OptionalModuleTestFilesTest.php`
  pelo da 2.0.0-beta.12.
- **Análise estática:** para ter o Larastan num projeto já criado,
  `composer require --dev larastan/larastan:^3.12` e copie o
  `phpstan.neon.dist` do starter. Num projeto criado sem algum módulo
  opcional, as telas do módulo ausente continuam em `app/` e a análise acusa
  as classes que não estão instaladas (ver `docs/testes.md`).

## [2.0.0-beta.11] — 2026-10-01

Correção da 2.0.0-beta.10: o projeto criado sem os módulos opcionais voltava
a não carregar a própria suíte de testes.

### Corrigido

- **Projeto criado só com a base** (sem contas, uploads e `/admin`): o `pest`
  do projeto parava antes de rodar, com `Interface
  "Twstec\Kit\Accounts\Deletion\Contracts\DeletionCheck" not found`. Um
  teste novo da 2.0.0-beta.10 no starter Livewire declarava, no topo do
  arquivo, uma classe de apoio que implementa um contrato do
  `twstec/kit-accounts`; o Pest carrega todos os arquivos antes de pular os
  testes de módulo ausente, e a classe derrubava o carregamento. A classe
  passou a nascer dentro do teste (classe anônima), e os testes continuam
  rodando quando o módulo está instalado. O instalador e o código do aplicativo
  não tinham o problema.

### Adicionado

- Trava nos dois starters (`tests/Feature/Architecture/OptionalModuleTestFilesTest.php`):
  reprova arquivo de teste que declara no topo uma classe que estende ou
  implementa tipo de módulo opcional (`accounts`, `uploads`, `admin`) ou do
  Filament. A regra está em `docs/testes.md`.
- A simulação da instalação publicada (`.github/release/simulate-install.sh`)
  passa a conferir a chave dos uploads confidenciais gerada pelo instalador:
  presente (e diferente da `APP_KEY`) com o módulo de uploads, ausente sem ele.

### Atualizando da 2.0.0-beta.10

Nada a fazer no aplicativo. Num projeto criado com a 2.0.0-beta.10 sem os
módulos opcionais, se o `pest` não carregar, apague
`tests/Feature/Uploads/ConfidentialAndRetentionTest.php` (os testes dele são
dos módulos de contas e uploads) ou troque pelo da 2.0.0-beta.11.

## [2.0.0-beta.10] — 2026-10-01

Uploads confidenciais, retenção legal e impedimentos de exclusão.

Para a **2.0.0-beta.10**: documentos de identificação, contratos e
comprovantes passam a ser cifrados antes de ir ao armazenamento, com chave
própria e trilha de cada acesso; um upload pode ser guardado por obrigação
legal mesmo quando o titular pede a exclusão; e o aplicativo ganha um jeito de
declarar por que uma pessoa ou uma conta não pode ser excluída agora — em vez
do erro bruto do banco (#23).

### Adicionado

- **Classificação por finalidade** (#23), no `twstec/kit-uploads`: `public`,
  `private` (padrão — o comportamento de sempre) e `confidential`, declarada
  pelo projeto em cada chamada do `SecureUploadService` (`classification:`)
  ou pelo padrão `UPLOADS_DEFAULT_CLASSIFICATION`. Valor desconhecido é erro,
  nunca rebaixamento silencioso. O `/admin` mostra a classificação, com
  filtro.
- **Uploads confidenciais cifrados em repouso**: o conteúdo é cifrado ANTES de
  ir ao armazenamento (libsodium secretstream, XChaCha20-Poly1305, AEAD), em
  blocos de 64 KB — o arquivo inteiro nunca precisa estar em memória e o texto
  claro nunca vai para arquivo temporário. Cada bloco é autenticado com o
  cabeçalho e o uuid do registro: bit trocado, corte, bytes a mais ou o objeto
  de outro upload posto no lugar não decifram, e nada que não autentica sai.
  O caminho no armazenamento termina em `.enc`.
- **Chave própria, separada da `APP_KEY`**: `UPLOADS_ENCRYPTION_KEY`, gerada
  por `php artisan uploads:encryption-key` (grava no `.env`; `--show` só
  mostra; recusa sobrescrever uma chave existente). O identificador da versão
  da chave (derivado dela, sem revelá-la) vai no cabeçalho de cada arquivo e
  em `uploads.encryption_key_id`. **Falha fechada**: sem a extensão sodium,
  sem chave, com chave inválida ou igual à `APP_KEY`, o upload confidencial é
  recusado antes de ler o arquivo (503, nada grava) e a entrega responde 503;
  em produção o boot avisa no log a cada subida — o motivo, nunca a chave.
- **Rotação sem indisponibilidade**: `uploads:encryption-key --rotate` (a
  atual vira anterior, em `UPLOADS_ENCRYPTION_PREVIOUS_KEYS`, e continua
  decifrando) e `uploads:reencrypt`, que recifra bloco a bloco num objeto
  novo, confere o sha256, troca o registro numa atualização condicional e
  apaga o antigo — idempotente, retomável, uma rodada por vez, com o que falha
  ficando como estava (e o comando saindo com erro). No fim, diz quando as
  chaves anteriores podem sair. A rodada vai para a trilha
  (`upload.reencrypted`).
- **Entrega e trilha de acesso dos confidenciais**: `Upload::url()` de um
  confidencial devolve a rota `uploads.confidential` (registrada pelo pacote,
  sem sessão, limitada por IP), com URL assinada de `UPLOADS_CONFIDENTIAL_URL_MINUTES`
  (5) amarrada ao upload, à conta, a quem a gerou e ao contexto; na entrega a
  regra é conferida de novo (quem gerou ainda existe, está ativo e é membro da
  conta — no `/admin`, ainda é admin). Gerar a URL, visualizar e baixar gravam
  `upload.confidential_url_issued`, `upload.confidential_viewed` e
  `upload.confidential_downloaded` no banco — ator, conta, arquivo, contexto
  (`panel`, `api`, `admin`), IP — antes de a URL existir e antes do primeiro
  byte; as recusas também (outra conta, quem perdeu o acesso: 404; URL
  adulterada ou vencida: 403; sem chave: 503).
- **`/admin`**: "Abrir documento confidencial" com permissão própria
  `uploads.view_confidential` (fora de `*.view` — o auditor vê a lista, não o
  documento), a URL gerada no clique; colunas de classificação e "guardar
  até"; tipo de dono "Retido (guarda legal)"; ações "Guarda legal" e "Tirar a
  guarda legal" (permissão `uploads.legal_hold`).
- **Retenção legal ("guardar até")**: `Retention\LegalHold::place()` /
  `release()`, com o prazo e o motivo, na trilha (`upload.legal_hold_placed`,
  `upload.legal_hold_released`). Enquanto vale: a **exclusão** do dono (pessoa
  ou conta) segue, e o upload guardado é **desvinculado** — sem conta, sem
  autor, nome original trocado pelo código público — com a recusa de apagá-lo
  na trilha (`upload.erasure_refused`, `denied`, com o código, o prazo, o
  motivo e a conta de onde saiu); `delete()` direto é recusado
  (`UploadUnderLegalHoldException`, com a trilha); a limpeza não o toca.
  Vencido o prazo, `uploads:erase-expired-holds` — agendado pelo pacote
  (`UPLOADS_LEGAL_HOLD_SCHEDULE`, `50 3 * * *`; vazio desliga, com aviso) —
  apaga registro e arquivo. Com `UPLOADS_LEGAL_HOLD_BLOCKS_DELETION=true`, a
  guarda vira impedimento: a exclusão é recusada inteira.
- **Impedimentos de exclusão** (`twstec/kit-accounts`): o aplicativo declara
  verificadores (`Deletion\Contracts\DeletionCheck`, em
  `accounts.deletion.checks` ou registrados em código) que dizem se e por que
  uma pessoa ou uma conta não pode ser excluída agora — consultados ANTES de
  qualquer linha sair. Havendo impedimento, a exclusão é recusada inteira
  (`DeletionImpededException`, mensagem traduzida, nada apagado pela metade),
  com a recusa na trilha — que fica mesmo quando quem chamou desfaz a
  transação em volta. Na página da conta (Livewire e React), a recusa vem na
  pré-checagem, antes de pedir o código, junto do botão; no `/admin`, a ação
  de excluir usuário some com o motivo.
- **Recusa limpa para registro do aplicativo não declarado**: a exclusão da
  conta (página da conta) e da pessoa (`/admin`) rodam num savepoint, e a
  recusa do banco por chave estrangeira (`RESTRICT`/`NO ACTION`, PostgreSQL,
  SQLite e MySQL) vira a mesma recusa limpa ("há registros que ainda dependem
  desta conta"), com a transação desfeita, `denied` na trilha e
  `accounts.deletion.undeclared_reference` no log — nunca o erro bruto.
- **Excluir usuário com aprovação em dois passos** respeita os impedimentos
  em cada passo: com impedimento declarado, o pedido nem nasce; impedimento
  surgido depois recusa a aprovação; na execução (quatro olhos ou o segundo
  passo do um operador), a recusa que só aparece na hora — impedimento novo
  ou `RESTRICT` do aplicativo não declarado — deixa o pedido `failed` com a
  mensagem traduzida (sem nome de classe nem texto do banco), nada apagado e
  `user.deleted` `denied` na trilha. A primitiva ganhou
  `Approvals\ExecutionRefused` para qualquer ação recusar assim.
- **O instalador gera a chave dos uploads confidenciais**: `tws:install` e
  `tws:add uploads` (e, por eles, o `composer create-project twstec/kit` e o
  caminho só com o Docker) gravam `UPLOADS_ENCRYPTION_KEY` no `.env` quando
  o módulo de uploads entra — nunca impressa, e a que já existe nunca é
  trocada. Sem `.env` nem `.env.example`, o aviso traz a instrução
  (`php artisan uploads:encryption-key`).
- **Sem a extensão sodium**, a recusa do upload confidencial, o aviso de boot
  em produção e o `uploads:encryption-key` dizem isso com todas as letras
  (instalar a `ext-sodium`), em vez de "cifra não configurada".

### Mudado

- "Exclusão" (do titular: pessoa, conta) e "apagamento" (do registro e do
  arquivo) viram conceitos separados na documentação e no código: a exclusão
  pede o apagamento do que é do titular, menos o que está sob guarda legal.
- A chave estrangeira `uploads.account_id` passa de `CASCADE` para `SET NULL`
  (migration `2026_10_01_000001_add_classification_and_legal_hold_to_uploads`):
  o banco não leva junto o que está guardado; quem apaga é sempre o pacote,
  explicitamente. Upload que ficou sem conta sem passar pelo pacote conta como
  órfão na limpeza.
- `DeleteAccount::authorize()` também confere os impedimentos de exclusão, e
  `AccountService::deleteAccount()` recusa quando há um.
- A assinatura de URLs assinadas (`signature`) passa a ser mascarada na
  trilha de requisições.
- Variáveis novas no `.env.example` (e a chave no `.env.prod.example`) dos
  dois starters e no `config/uploads.php`: `UPLOADS_DEFAULT_CLASSIFICATION`,
  `UPLOADS_ENCRYPTION_KEY`, `UPLOADS_ENCRYPTION_PREVIOUS_KEYS`,
  `UPLOADS_CONFIDENTIAL_URL_MINUTES`, `UPLOADS_CONFIDENTIAL_RATE_LIMIT`,
  `UPLOADS_LEGAL_HOLD_BLOCKS_DELETION`, `UPLOADS_LEGAL_HOLD_SCHEDULE`.

### Atualizando da 2.0.0-beta.9

1. Atualize os pacotes e rode `php artisan migrate`: todo upload existente
   vira `private` e continua exatamente como era (mesmo caminho, mesma URL
   assinada). A migration é reversível; a volta recusa enquanto houver
   upload confidencial (cifrado) ou desvinculado sob guarda.
2. Se o projeto vai receber documentos confidenciais: `php artisan
   uploads:encryption-key` no desenvolvimento (projeto novo criado pelo kit já
   vem com ela; num projeto existente, o `tws:install` também a gera) e, em
   produção, a chave do
   `--show` no cofre de segredos e em `UPLOADS_ENCRYPTION_KEY` de todos os
   serviços PHP. Sem ela, nada muda para os uploads comuns; só o confidencial
   é recusado (e o boot de produção avisa).
3. Marque os envios confidenciais com `classification:
   UploadClassification::Confidential` (ou mude o padrão do projeto).
4. Se o aplicativo tem tabelas que apontam para `accounts` ou `users` com
   chave estrangeira `RESTRICT`, declare um verificador em
   `accounts.deletion.checks` — a mensagem fica melhor e a recusa vem antes de
   pedir o código (sem declarar, a recusa limpa já acontece na hora).
5. Papéis do `/admin` do projeto: abrir confidencial e mexer na guarda legal
   pedem `uploads.view_confidential` e `uploads.legal_hold`, que `*.view` não
   cobre — acrescente aos papéis que devem tê-las (o `owner` já tem).
6. A cópia do aplicativo de `config/uploads.php` (se publicada) não precisa
   mudar: as chaves novas de primeiro nível vêm do pacote. Os dois starters já
   trazem as seções novas.

## [2.0.0-beta.9] — 2026-10-01

Segundo fator obrigatório por configuração e interruptor do cadastro público.

Para a **2.0.0-beta.9**: a instalação passa a poder exigir a verificação em
duas etapas de todos ou só dos administradores — no painel e no `/admin` —
e a fechar o cadastro público sem mexer em código (#22).

### Adicionado

- **Segundo fator obrigatório** (#22), no `twstec/kit-auth`, ligado pelo
  pacote: `AUTH_TWO_FACTOR_REQUIRED` = `none` (padrão, o comportamento de
  sempre), `admins` ou `all`; valor desconhecido vale como `all`. Com a regra
  valendo, quem ainda não ligou o segundo fator é levado, logo depois do
  login, a uma tela de configuração e não alcança nenhuma outra: páginas,
  formulários, ações Livewire e endpoints JSON de sessão respondem com o
  redirecionamento (ou 403 em JSON). Ficam abertos só a própria configuração,
  sair, idioma, tema e definir a senha de transação. A barreira é um
  middleware anexado pelo pacote ao fim do grupo `web`
  (`EnsureTwoFactorIsConfigured`) com uma lista do que fica aberto — rota
  nova nasce fechada para quem está pendente. A conta com e-mail ainda por
  confirmar confirma primeiro.
- **Tela de configuração** (`two-factor.setup`) nos dois starters, com os
  envios do pacote (`TwoFactorSetupController`): a mesma regra de ligar pelo
  perfil — senha de transação (definida ali mesmo, se faltar) → código por
  e-mail → liga —, sem atalho. No fim, a pessoa volta para onde queria ir,
  inclusive o `/admin` (contrato `TwoFactorSetupResponse`; no React, carga
  completa).
- **Desligar é recusado no servidor** enquanto a regra vale para a conta,
  qualquer que seja a tela (perfil Livewire, perfil React, perfil do
  `/admin`), antes de mandar código e antes de gastar o token — e a tentativa
  vai para a trilha de auditoria como `user.two_factor_disabled`, `denied`,
  com o motivo. O perfil mostra o selo "Obrigatória nesta instalação" e o
  botão desabilitado com a explicação.
- **`/admin` com o MFA do Filament obrigatório** quando a regra alcança os
  administradores (`admins` ou `all`): o painel registra o MFA como
  obrigatório, cobrado por um middleware do kit (que respeita a carência), e
  a mesma barreira entra na pilha persistente do painel — vale em toda tela
  e ação Livewire, conferida a cada requisição. A configuração é a do front
  (uma preferência só para os dois logins).
- **"Administrador"**, para o modo `admins`: quem entra no `/admin`
  (`is_admin`) ou tem qualquer papel do painel (`owner`, `operations`,
  `support`, `auditor` ou os declarados pelo projeto), conta ativa ou não —
  o critério erra para o lado de exigir. Contrato
  `IdentifiesAdministrators` no `twstec/kit-auth`; sem o `twstec/kit-admin`,
  vale a coluna `is_admin`.
- **Carência opcional** para quem já existia: `AUTH_TWO_FACTOR_GRACE_DAYS`
  (padrão 0) contados de `AUTH_TWO_FACTOR_REQUIRED_SINCE` (a data em que a
  regra entrou). Conta criada antes dessa data opera até o prazo, com um
  aviso em todas as telas do painel e a tela de configuração aberta; conta
  criada depois configura já no primeiro acesso. Carência sem data válida
  não vale (aviso no log a cada boot).
- **Cadastro público desligável** (#22): `AUTH_REGISTRATION_ENABLED=false`
  faz GET e POST `/register` responderem 404 — o envio antes da validação
  (nem "e-mail já cadastrado" sai) e a própria Action `RegisterUser` também
  recusa —, e nenhuma tela renderiza "Criar conta" (login, página inicial e
  cabeçalho do Livewire, login e página inicial do React — onde a rota sai do
  mapa do front —, o CTA da landing da demonstração). Convite e criação pelo
  `/admin` continuam criando contas.
- E2E dos dois starters se adaptam ao cadastro: os specs que criam a conta
  pelo `/register` perguntam ao servidor e **pulam com o motivo** quando ele
  está fechado; um spec novo em cada starter confere os links e a rota nos
  dois estados.

### Mudado

- Com a regra de obrigatoriedade valendo, a opção de segundo fator fica
  disponível mesmo com `AUTH_TWO_FACTOR_ENABLED=false` (exigir algo que não
  se pode ligar trancaria todo mundo).
- O grupo `web` termina com `EnsureAccountIsActive` seguido de
  `EnsureTwoFactorIsConfigured` (conta inativa sai antes). Com
  `AUTH_WEB_PROTECTIONS=false`, o segundo fator obrigatório também não é
  cobrado no painel (o aviso do log diz isso).
- A pilha de autenticação do `/admin` (`AdminPlugin::authMiddleware()`)
  ganhou `EnsureAdminTwoFactorIsConfigured`, entre o acesso de admin e o
  modo sistema.
- Variáveis novas no `.env.example` e no `.env.prod.example` dos dois
  starters e na `config/auth.php` (`two_factor.required`,
  `two_factor.grace_days`, `two_factor.required_since`,
  `two_factor.setup_allowed_routes`, `registration.enabled`). Depois de mudar
  a regra em produção, rode `php artisan optimize` de novo (o `/admin`
  registra a rota de "MFA exigido" com as rotas).

## [2.0.0-beta.8] — 2026-10-01

Papéis e permissões no `/admin` e aprovação em dois passos (quatro olhos).

Para a **2.0.0-beta.8**: o `/admin` deixa de ser tudo-ou-nada — cada pessoa
tem um papel com permissões por tela e por ação, conferidas no servidor — e
ganha uma primitiva genérica de aprovação em dois passos para ações de alto
impacto (#21).

### Adicionado

- **Papéis do `/admin`** (#21), no `twstec/kit-admin`, ligados pelo pacote:
  coluna `admin_role` em `users` (migration do pacote) e papéis declarados em
  `admin.authorization.roles` — `owner` (tudo), `operations`, `support` e
  `auditor` (só leitura) de fábrica, editáveis pelo projeto. Permissão =
  `<recurso>.<ação>` (`users.block`, `settings.update`, `approvals.approve`),
  com curinga (`users.*`, `*.view`). Entrar no painel continua sendo
  `is_admin` + conta ativa; admin sem papel só vê os dashboards e o perfil.
- **Checagem no servidor, em toda chamada Livewire do painel**
  (`Authorization\AdminAuthorization`, pelo gancho da trilha de auditoria):
  a tela e cada Action, inclusive a chamada forjada a um botão que não
  aparece, exigem a permissão; faltou, a resposta é 403 e a tentativa fica na
  trilha como `denied`. A conferência acontece antes de o componente hidratar
  (antes até da recusa do próprio Filament) e de novo em cada chamada. Os
  resources do kit (`BaseResource`) passam a respeitar os papéis também na
  policy do Filament (ver/criar/editar/excluir somem para quem não pode) e
  escondem as ações próprias da tabela sem permissão; a página de
  Configurações pede `settings.view`/`settings.update`.
- **Atribuir/retirar papel** é ação sensível (senha de transação + código
  por e-mail, o mecanismo do `twstec/kit-auth`), na tela do usuário, auditada
  como `user.role_changed`, e sem escalada: ninguém concede papel com
  permissão que não tem (comparação de padrões, não da lista de hoje), ninguém
  muda o próprio papel, ninguém mexe em quem tem um papel acima do seu, e o
  último dono ativo não é rebaixado, bloqueado nem excluído.
- **Aprovação em dois passos** (`Approvals\ApprovalService`): uma
  `ApprovableAction` registrada (`Approvals::register()`) e listada em
  `ADMIN_APPROVALS_ACTIONS` não executa — vira um pedido pendente com quem
  pediu, o quê, o antes/depois redigido, o motivo, os dados cifrados e a
  validade. Modo **quatro olhos** (padrão): outra pessoa com
  `approvals.approve` e a permissão da ação aprova, com a ação sensível
  (desligável com aviso), e a ação executa na hora. Modo **um operador**
  (`ADMIN_APPROVALS_MODE=single_operator`, com aviso): o mesmo operador
  aprova só com a ação sensível e executa num segundo passo, depois de uma
  espera mínima. A execução acontece uma vez, sob trava do pedido
  (`SELECT … FOR UPDATE`), com o estado do registro conferido de novo
  (mudou → pedido obsoleto); falha desfaz a execução e deixa o pedido
  `failed`; pedido vence. Pedido, aprovação, recusa, execução, falha e
  vencimento ficam na trilha. Tela "Aprovações" no grupo Segurança, com os
  pendentes no menu.
- O exemplo do kit: **excluir usuário** com aprovação, atrás de config
  (`ADMIN_APPROVALS_ACTIONS=users.delete`), com as mesmas guardas do caminho
  direto conferidas no pedido e de novo na aprovação.
- `ApprovableAction::alwaysRequiresApproval()` para ação que exige aprovação
  por natureza (a config só acrescenta); a notificação do pedido traz o link
  dele; pedido encerrado pode ser excluído por quem tem `approvals.delete`
  (o histórico fica na trilha).
- Na demonstração (`twstec/kit-demo`): "Reajustar preço" de produto, sempre
  com aprovação em dois passos — o fluxo que o E2E percorre de ponta a ponta,
  criando e apagando os próprios dados.
- `user:make-admin` aceita `--role=` (padrão: o papel de dono); a factory de
  usuário dos starters ganhou o estado `admin($role)`.

### Mudado

- **Quem já é `is_admin` vira dono (`owner`) na migration** — nenhum
  administrador existente perde acesso no deploy. Depois dela, `is_admin`
  sozinho dá só a entrada no painel: o papel vem do `user:make-admin` ou da
  ação "Alterar papel". Seeder ou código do aplicativo que promove admin
  gravando só `is_admin` precisa gravar também `admin_role` (a factory dos
  starters faz isso sozinha).
- A flag "Admin" do formulário de usuário pede `users.assign_role`; tirá-la
  tira também o papel, e devolvê-la não devolve o papel antigo.
- O papel no painel entrou nos campos blindados das contas demo
  (`twstec/kit-demo`, com o gatilho do PostgreSQL reinstalado).

## [2.0.0-beta.7] — 2026-10-01

Rastreio de ponta a ponta: identificador de correlação nas filas e nas chamadas HTTP de saída.

Para a **2.0.0-beta.7**: o `correlation_id` passa a acompanhar a operação
inteira — requisição, jobs da fila e chamadas HTTP de saída — com trilha
redigida das chamadas de saída (#25).

### Adicionado

- **Correlation id nos jobs da fila** (#25), no `twstec/kit-foundation`,
  ligado pelo pacote: todo job despachado leva no payload a chave
  `twsCorrelation` (só id e origem) e o worker o restaura antes do job —
  contexto do log (`correlation_id`, `correlation_origin`), trilhas e chamadas
  de saída — e o desfaz depois. Drivers `database`, `redis` e `sync`;
  `Bus::chain`, `Bus::batch` e job despachado de dentro de outro job herdam o
  mesmo id. Job sem id (ou com id que não é UUID) ganha um novo, de origem
  `queue`; cada tarefa do agendador ganha o seu, de origem `scheduler`, que
  chega também ao processo filho de um `command()`; comando avulso ganha um
  de origem `console`. No código: `CorrelationId::current()` e
  `CorrelationId::origin()`.
- **Chamadas HTTP de saída rastreadas** (#25): middleware global do cliente
  `Http` do Laravel que envia o id no cabeçalho `X-Correlation-Id` (nome
  configurável; desligável por destino em `TRACING_HTTP_HEADER_EXCEPT_HOSTS` e
  por chamada com `Http::withoutCorrelationHeader()`) e grava cada tentativa
  na tabela só-acréscimo `outbound_http_logs`: método, host, rota
  normalizada (identificadores, documentos, e-mails e tokens do caminho viram
  marcadores), só os nomes dos parâmetros da query, status, duração,
  tentativa, tamanhos, correlation_id e conta. Cabeçalhos nunca; corpo só com
  `Http::withBodyInTrail()`, redigido pelo `Redactor`. Falha ao gravar a
  trilha não afeta a chamada (vira `http.outbound.persist_failed` no canal
  `request_log`). UPDATE/DELETE recusados pelo model, pelo builder e, no
  PostgreSQL, por gatilho; retenção em `TRACING_HTTP_RETENTION_DAYS` (90 dias)
  com a poda `outbound-http:prune` agendada pelo próprio pacote.
- `config/tracing.php` no foundation (e as variáveis `TRACING_*` no
  `.env.example` dos starters); opt-out explícito de cada parte, com aviso no
  log em produção.
- Com o `twstec/kit-accounts` instalado, a linha da trilha de saída leva a
  conta (`tenant_uuid`) em nome da qual a chamada foi feita.

### Mudado

- Rotas leves fora da trilha em banco (health check, assets) também ganham
  correlation_id, para o job e a chamada de saída que elas fizerem.
- A trilha de auditoria de ações gravada de dentro de um job ou de uma tarefa
  agendada (contexto `console`) passa a levar o `correlation_id` da operação
  que a originou (antes, sempre nulo no console).

## [2.0.0-beta.6] — 2026-09-30

Money que calcula com segurança e correção das frequências do backup.

Para a **2.0.0-beta.6**: aritmética monetária segura no `Money` (#26) e as
frequências do backup com a config em cache, mais as travas de arquitetura
que passam a valer no projeto criado (#32).

### Corrigido

- **Frequências do backup ignoradas em produção** (#32). O
  `routes/console.php` dos dois starters lia `BACKUP_RUN_CRON`,
  `BACKUP_CLEAN_CRON` e `BACKUP_MONITOR_CRON` com `env()`; com
  `config:cache` o `.env` não é lido, e o backup rodava sempre no padrão, sem
  aviso. As frequências foram para `config/backup.php` (`schedule.run`,
  `schedule.clean`, `schedule.monitor`) e a rota as lê com `config()`. Um
  teste roda o `artisan` de verdade: gera o cache com frequências fora do
  padrão e confere o `schedule:list` sem as variáveis no ambiente.
  **Projeto já criado:** copie a chave `schedule` do `config/backup.php` e
  troque os três `env('BACKUP_*_CRON', …)` do `routes/console.php` por
  `config('backup.schedule.run|clean|monitor', …)`.

### Adicionado

- **`Money` que calcula** (#26), no `twstec/kit-foundation`, ao lado das
  funções estáticas de sempre: objeto de valor imutável `Money::of($centavos,
  $moeda)` com soma, subtração, negação, valor absoluto, `sum`/`min`/`max`,
  comparação e sinal (moedas diferentes → `CurrencyMismatchException`);
  multiplicação por inteiro; percentual em pontos-base (`basisPoints(399,
  …)`) ou decimal exato em string (`percentage('3.99', …)`), fator decimal,
  fração e divisão com a **regra de arredondamento obrigatória no
  parâmetro** (o enum nativo `RoundingMode`: metade para longe do zero,
  metade para o par, truncar, piso, teto…), e `Money::defaultRounding()`
  para o projeto que quer uma regra só (`PLATFORM_MONEY_ROUNDING`); rateio
  por pesos (`allocate`) e em partes iguais (`split`) com a soma das partes
  sempre igual ao total e o resto distribuído de forma determinística (maior
  resto primeiro; empate, a parte que vem antes); `Money::ofDecimal()` para
  entrada decimal exata; estouro de 64 bits recusado
  (`MoneyOverflowException`) em vez de virar float; casas decimais por moeda
  configuráveis (`platform.money.fraction_digits`). Cast `AsMoney`, que grava
  valor e moeda. Intermediários em bcmath (a extensão já era exigida).
  Documentação com exemplos e a tabela das regras em `docs/convencoes.md`.
- **Travas de arquitetura no projeto criado** (#32), nos dois starters:
  todo PHP de `app/`, `database/` e `routes/` com `declare(strict_types=1)`;
  nenhum `env()` fora de `config/`; models e domínio sem classe de interface
  (Filament, Livewire, Inertia), com os prefixos lidos do autoload do
  Composer, pacote a pacote; e a trava "todo model com `account_id` usa
  `BelongsToAccount`" também no React, com a lista de exceções explícita e
  o motivo de cada uma. Cada trava tem o teste que prova que ela não é cega.
- `docs/testes.md`: as travas do projeto e a pegadinha do `arch()` do Pest com
  pacotes divididos (`not->toUse('Filament')` não pega
  `Filament\Notifications`).

### Mudado

- `Money::format()` e `Money::parse()` sem float por dentro, com a mesma
  assinatura e o mesmo resultado (a formatação é idêntica à anterior em 13
  combinações de locale e moeda testadas, e exata além de 2^53); o `parse`
  também lê dígitos de outros sistemas (árabe-índicos) e os parênteses de
  contabilidade como negativo. Uma trava do pacote reprova float, `/`,
  `round()` e afins no módulo `Money`.
- O construtor do `Money` passou a ser privado (a classe só tinha métodos
  estáticos; `new Money()` não fazia sentido e agora lança erro — use
  `Money::of()`).
- `strict_types` nos arquivos do esqueleto que ainda não tinham: o
  controller base, as três migrations iniciais, `UserFactory`,
  `DatabaseSeeder` e `routes/console.php`.

## [2.0.0-beta.5] — 2026-09-30

Correções do projeto criado, encontradas no primeiro uso real do kit.

Para a **2.0.0-beta.5**: as correções do primeiro uso real do kit (um projeto
criado pelo caminho só com o Docker, starter React com contas, uploads e
`/admin`) e da mesma prova com o starter Livewire. Tudo no projeto criado;
o monorepo e a produção seguem como estavam.

### Corrigido

- **Tela em branco no desenvolvimento de todo projeto criado pelo Docker.** A
  página vem do site (nginx) e os scripts do Vite, de outra porta; com o
  `server.origin` do Vite, o `laravel-vite-plugin` liberava no CORS só a
  origem do próprio Vite, e o navegador bloqueava os scripts. O serviço `vite`
  recebe a URL do site (`VITE_DEV_APP_URL`) e o `vite.config` libera no CORS
  **só** ela (outro projeto `*.localhost`, a origem do Vite ou um site
  qualquer continuam sem o cabeçalho). Nos dois starters. Provado no
  navegador pelo E2E novo `tests/e2e/front-assets.spec`.
- **Starter Livewire: a CSP recusava o Vite de desenvolvimento** (os scripts e
  o CSS dele não carregavam no projeto criado). Em `APP_ENV=local`, com o
  `public/hot` presente, a origem do Vite entra na CSP — como no React
  (`App\Support\ViteDevServerCsp`); nunca `unsafe-eval`, nada muda fora do
  desenvolvimento.
- **Starter Livewire: modais e ações do `/admin` não abriam no projeto
  criado.** Os assets do Livewire só eram publicados no `composer install`;
  o projeto nasce de um `composer update`, e o `/admin` recebia o bundle
  CSP-safe. O `post-update-cmd` também os publica.
- **`RATE_LIMIT_SENSITIVE=5` no `.env` de desenvolvimento** fazia o E2E do
  projeto criado levar 429. O desenvolvimento usa 30 (`.env.example` e o
  instalador); a produção continua com 5 (`config/security.php` e
  `.env.prod.example`).
- **O E2E do projeto criado apontava para o monorepo** (`127.0.0.1:8181` e o
  Mailpit `18025`): sem variáveis, criaria e apagaria pessoas e mensagens no
  ambiente do kit. O E2E lê `E2E_BASE_URL`/`E2E_MAILPIT_URL` e, na falta, a
  `APP_URL` e a `DEV_MAIL_PORT` do `.env` do projeto; sem nenhum dos dois, para
  com a instrução. Antes de qualquer teste, confere que o site que responde é
  o projeto (o cookie de sessão tem o nome dele) e que o Mailpit é o dele; o
  teardown do React não varre nada fora do projeto. No monorepo, nada muda.
- **Banco de teste com dois nomes:** o `db-init` criava `tws_starter_test` e o
  `phpunit.pgsql.xml` do React usava `tws_starter_react_test`. Agora os dois
  são `<banco do projeto>_test` (o compose deriva do `DB_DATABASE`; o
  instalador grava o `phpunit.pgsql.xml`).
- **Testes "pulados" para sempre no projeto criado:** no React, os 24 da
  comparação dos textos com o starter Livewire (só existe no monorepo), que
  viraram arquivo próprio, fora do pacote publicado (`export-ignore`) — a
  conferência das chaves dos três idiomas continua no projeto; no Livewire, os
  349 da demonstração (grupo `demo`), que não é publicada: os `phpunit*.xml`
  publicados excluem o grupo. A suíte do projeto criado roda sem nenhum
  "pulado" no PostgreSQL (no SQLite, só os que exigem o PostgreSQL).
- **Arquivos e comentários do monorepo no projeto:** o nginx de dev do
  monorepo saiu dos starters (para `docker/nginx/` da raiz), e o alvo `dev`
  do Dockerfile do nginx deixou de existir; o E2E e as capturas da
  demonstração do Livewire ficam fora do pacote publicado; os comentários do
  compose, dos Dockerfiles, do `.env.example`, do `phpunit.pgsql.xml`, do
  Playwright e de `tests/e2e` descrevem o projeto (a simulação da instalação
  publicada reprova citação do monorepo neles), e a mensagem da guarda de path
  repository do Dockerfile do PHP não fala mais em monorepo.
- **Valores do starter no projeto:** o `.env.example` recebe o `APP_URL`, o
  `PLATFORM_OFFICIAL_URL`, o `DB_DATABASE` e o `SESSION_COOKIE` do projeto
  (as senhas ficam só no `.env`), e o `docker-compose.prod.yml`, o nome do
  banco dele.
- E2E do Livewire: o teste da foto de perfil esperava por um texto que já
  estava na página e recarregava antes de o envio terminar (falhava por
  pressa); agora espera a foto aparecer.

### Adicionado

- **O projeto criado com a identidade dele.** O `composer.json` ganha o nome
  `<vendor>/<nome>` (`TWS_KIT_VENDOR`, padrão `app`) e a licença
  `proprietary` (`TWS_KIT_LICENSE`), sem a descrição, a página, o suporte, as
  palavras-chave e a versão do starter (o `content-hash` do lock acompanha); a
  licença MIT do kit vira `NOTICE-KIT-MIT.txt`, com o aviso de que não é a
  licença do projeto. Vendor ou licença inválidos param antes de qualquer
  mudança.
- **CI base e `scripts/verificar` no projeto criado.**
  `.github/workflows/ci.yml` (Pint, auditorias, build e Pest contra o
  PostgreSQL 18), à mão e semanal por padrão — ligar em push está documentado —,
  só leitura, ações fixadas por commit; e `scripts/verificar`, o mesmo conjunto
  na máquina, pelo Docker.
- **E2E do Livewire sem a demonstração:** `tests/e2e/fixtures.php` (as pessoas
  fixas, como no React), login do `/admin` com o admin do E2E quando não há o
  super admin demo, e os specs da demonstração ou de um módulo ausente fora da
  rodada (sem aparecer como pulados) — os testes do `/admin` sobre os dados
  demo só são registrados com a demonstração instalada.
- Documentação: `docs/testes.md` e `docs/instalacao.md` com a versão "projeto
  criado" (testes, E2E, CI, CORS do Vite, IPv6 e `*.localhost`).

## [2.0.0-beta.4] — 2026-09-30

Correção do caminho do iniciante publicado na beta.3.

### Corrigido

- **O nome sugerido (o da pasta) era recusado no caminho só com o Docker.**
  O `docker compose run --rm instalar` roda num container do projeto com o
  nome da pasta — e a conferência de "projeto Docker que já existe" contava o
  próprio instalador. Seguindo o guia (pasta com o nome do projeto, Enter na
  sugestão), todo iniciante caía em "já existe um projeto Docker chamado…". O
  container do instalador (serviço `instalar`, de uma vez) não conta mais, nem
  nos nomes nem nas portas; um projeto de verdade com o mesmo nome (containers
  ou só o volume do banco) continua recusado.
- **`docker compose run --rm instalar` numa pasta que já é o projeto**: em vez
  de "no such service", o recado — a pasta já é o projeto, como subir, e como
  criar outro.

## [2.0.0-beta.3] — 2026-09-30

Terceira versão de testes da 2.0: começar só com o Docker Desktop, nome e
portas por projeto para rodar vários ao mesmo tempo, e instalação com PHP
nativo no Windows.

### Adicionado

- **Criar um projeto só com o Docker Desktop, sem PHP na máquina:** baixe o
  espelho `twstec-kit` (GitHub → Code → Download ZIP, ou `git clone`), entre na
  pasta e rode `docker compose run --rm instalar`. O mesmo menu do comando
  único roda num container (imagem `twstec-kit-instalar`: PHP 8.4 com as
  extensões dos starters, Composer, Node 24 e a linha de comando do Docker) e
  monta o projeto **na própria pasta**; depois, `docker compose up -d`. Os
  arquivos saem com o dono da pasta na máquina (nunca root); o roteiro não
  quebra com CRLF; a rede é a padrão do Docker e não fica volume para trás.
  Sem terminal: `docker compose run --rm -T instalar` com as variáveis
  `TWS_KIT_*`.
- **Duas perguntas novas no começo do menu, com a resposta sugerida (Enter
  aceita):** o **nome do projeto** (vira `COMPOSE_PROJECT_NAME`, o endereço
  `http://<nome>.localhost:<porta>`, o banco e o cookie de sessão; o nome de
  um projeto Docker que já existe é recusado com outra sugestão) e o **número
  do projeto**, que define todas as portas com o mesmo final — site `808N`,
  e-mails `802N`, Vite `803N`, banco `804N`; ocupados de 0 a 9, a centena
  seguinte (`818N`…). O número sugerido é o primeiro com as quatro portas
  livres, e o menu mostra quem usa os outros ("0 já é usado por
  loja-da-maria"). Pelo ambiente: `TWS_KIT_NAME`, `TWS_KIT_SLOT` e
  `TWS_KIT_EXPOSE_DB`.
- **Todo projeto criado já vem com o Docker de desenvolvimento** (pelos dois
  caminhos e pelos comandos por starter): `compose.yaml` com app, nginx,
  PostgreSQL, Redis, Mailpit, fila, agendador, Vite (recarga ao vivo) e as
  migrations na primeira subida; `.devcontainer/devcontainer.json` para o VS
  Code. O `tws:install` grava no `.env` o nome, as portas, o dono dos arquivos
  e senhas geradas para o banco e o Redis (nada da senha fixa do
  `.env.example`); tudo publicado só em `127.0.0.1`, o Redis nunca, o banco só
  com `COMPOSE_PROFILES=db-port`. O nome e o número de um projeto criado ficam
  reservados até o primeiro `up`.
- **Guia "Primeiros passos para iniciantes"** no README do `twstec-kit` (e o
  link no README do monorepo).
- Starters: estágio `workspace` no `docker/php/Dockerfile` (o `dev` com o
  Composer e o git), para o desenvolvimento do projeto criado. O `dev` do
  monorepo e a imagem de produção não mudam.
- CI: o caminho só com o Docker, simulado no job do SQLite (instalar, subir e
  o site respondendo), depois da simulação do comando único.

- **Windows e extensões do PHP.** As opções de plataforma do `composer
  create-project` (`--ignore-platform-req…`, lidas no Linux e no WSL) e as
  variáveis `COMPOSER_IGNORE_PLATFORM_REQ(S)` chegam ao Composer que o
  instalador roda por dentro. No Windows, só `ext-pcntl` e `ext-posix` (o
  Horizon) são ignoradas, sozinhas, com o aviso no resumo (a fila roda com
  `queue:work`). Qualquer outra extensão que falte para a instalação com a
  lista e as duas saídas: instalar, ou o caminho só com o Docker. O mesmo no
  `tws:install` e no `tws:add`.

### Alterado

- O `phpunit.xml` dos starters sobe o `memory_limit` para 512M: a suíte
  passava dos 128M do padrão do PHP fora do Docker.
- O menu do comando único tem cinco perguntas (nome, número, interface,
  módulos, confirmação). Com o Docker de desenvolvimento configurado, o
  `tws:install` deixa as migrations para o `docker compose up -d`.
- O teste do `X-Forwarded-Host` do starter Livewire compara com o host da
  `APP_URL` (e não com `localhost` fixo): passa num projeto com o endereço
  `<nome>.localhost`.
- O teto do job `Pest · SQLite (comando local padrão)` subiu de 75 para 90
  minutos.

## [2.0.0-beta.2] — 2026-09-29

Segunda versão de testes da 2.0: comando único com menu para criar o
projeto, `tws:add` para apps existentes e aviso automático ao Packagist.

### Adicionado

- **Comando único: `composer create-project "twstec/kit:^2.0@beta"
  meu-projeto`.** Pacote novo `twstec/kit` (`starters/kit`, tipo projeto). Um
  menu (Laravel Prompts) pergunta a interface (Livewire ou React) e os módulos
  opcionais (contas com membros e API, uploads e foto, painel `/admin`;
  `foundation` e `auth` vêm sempre). O menu não aceita uploads sem contas: o
  Enter mostra o motivo e a pergunta continua aberta. Depois, o starter
  escolhido é baixado pelo mesmo Composer e toma o lugar do `twstec/kit`, o
  `composer.json` dele perde os módulos não marcados (eles nem chegam a ser
  instalados) e rodam os passos do `create-project` do starter, com o
  `tws:install` recebendo a escolha sem perguntar de novo: `APP_KEY`, pepper
  das chaves de API e migrations. Se o banco do `.env` não responder, a
  mensagem final diz o que ajustar e o comando a rodar.
  - **Sem terminal:** `TWS_KIT_STACK` (`livewire`/`react`),
    `TWS_KIT_WITHOUT` e `TWS_KIT_WITH` no ambiente (padrão: Livewire com todos
    os módulos); `TWS_KIT_LOCALE` escolhe o idioma do menu (pt_BR, en, es).
    Escolha inválida é recusada antes de baixar qualquer coisa.
  - **Windows:** PHP puro, sem bash; sem WSL, o menu sai em listas numeradas
    (Question Helper do Symfony Console), com a mesma validação.
  - **Falha limpa:** antes de o starter ser montado, nada fica instalado (a
    mensagem manda apagar a pasta e rodar de novo); depois, a mensagem diz o
    passo que falhou e os comandos exatos para terminar. O `create-project`
    sai com código diferente de 0.
- **`php artisan tws:add`** (`twstec/kit-installer`): acrescenta pacotes do
  kit a um aplicativo Laravel que já existe. Mostra o que está instalado e o
  que falta; a autenticação vem junto de qualquer módulo; recusa o módulo cujo
  pré-requisito falta, com a explicação e o comando certo (`tws:add uploads`
  sem contas → "adicione os dois juntos: `php artisan tws:add accounts
  uploads`"); recusa contas enquanto o model de usuário do aplicativo não
  implementar o contrato da autenticação do kit (o pacote de contas o usa já
  no boot: num aplicativo recém-criado, ele deixaria de subir), com o caminho —
  `tws:add auth`, ajustar o model, `tws:add accounts`; instala com
  `composer require` (o foundation e a autenticação
  viram requisito direto do projeto), publica a configuração de cada módulo
  sem sobrescrever, gera a `APP_KEY` se faltar e o pepper com contas, roda as
  migrations e resume o que só o aplicativo pode fazer (model de usuário,
  foto, painel do Filament, primeiro admin). Recusa produção sem `--force`.
- **`tws:install` lê `TWS_KIT_WITH`/`TWS_KIT_WITHOUT`** quando `--with`/
  `--without` faltam (a opção vence), e com elas não pergunta. Serve ao
  comando único e a quem cria o projeto direto pelo starter sem terminal
  (`TWS_KIT_WITHOUT=admin composer create-project twstec/starter-livewire …`).
- **CI:** a suíte do `twstec/kit` (menu, escolha pelo ambiente, troca dos
  arquivos, falhas limpas, catálogo igual ao do foundation) roda nos dois jobs
  de teste. A simulação da instalação publicada ganhou o comando único
  (`STARTER=kit`), com os dois starters empacotados: React sem uploads no job
  do PostgreSQL e Livewire só com a base no do SQLite, cada uma com build,
  suíte e imagens de produção do projeto criado. Ela confere também que o
  projeto é o do starter escolhido, que nada do `twstec/kit` sobrou e que os
  módulos desmarcados não estão no `composer.json`, no vendor, no registro do
  Composer nem na imagem.
- **Publicação:** 9º espelho, `starters/kit → kelvindk9w/twstec-kit`. O
  `prepare-composer.php` grava no `twstec/kit` publicado a restrição do
  starter que ele baixa (`^2.0@beta` durante o beta) e tira a suíte dele
  (`require-dev`, `autoload-dev`, scripts de teste).
- **Packagist atualizado pelo split:** depois que todos os splits passam, o
  `split.yml` chama a API `update-package` do Packagist para cada espelho
  (os espelhos não têm webhook e apareciam como "not auto-updated"). Token no
  segredo `PACKAGIST_API_TOKEN` (o SAFE basta) e usuário na variável
  `PACKAGIST_USERNAME`; sem eles, o passo avisa e não falha o split. A lista
  dos espelhos passou a ficar num job só ("Espelhos"), usada pelo split e pelo
  aviso.

### Alterado

- As conferências da imagem de produção (`.github/images/check-*-app.sh`)
  recebem os módulos do projeto em `KIT_MODULES` (padrão: todos, o starter do
  monorepo, sem mudança para o job de imagens) e reprovam módulo não escolhido
  no vendor ou no registro do Composer; as fontes e o tema do `/admin` só são
  exigidos com o `/admin`.
- O instalador acha a restrição de versão do kit também num aplicativo que só
  tem o instalador em `require-dev` (antes, só pela do foundation em
  `require`).
- Tetos dos jobs obrigatórios: PostgreSQL 65 → 85 min, SQLite 55 → 75 min
  (uma simulação a mais em cada, com imagens).

### Para publicar a 2.0.0-beta.2

- O mantenedor cria o segredo `PACKAGIST_API_TOKEN` (token SAFE do
  Packagist) e a variável `PACKAGIST_USERNAME`, para o split avisar o
  Packagist.
- O mantenedor inclui o repositório `kelvindk9w/twstec-kit` (já criado) no
  token do segredo `SPLIT_TOKEN`, antes da tag; depois do primeiro split,
  registra `https://github.com/kelvindk9w/twstec-kit` no Packagist (vendor
  `twstec`) e roda de novo o job "Avisar o Packagist" (nessa primeira vez ele
  fica vermelho só para esse espelho, ainda não registrado).

## [2.0.0-beta.1] — 2026-09-29

Primeira versão de testes da 2.0: o kit vira monorepo com pacotes
instaláveis pelo Composer e dois starters (Livewire e React).

### A 2.0 em resumo

- **Monorepo com pacotes.** O kit virou 7 pacotes Composer
  (`twstec/kit-foundation`, `-auth`, `-accounts`, `-uploads`, `-admin`,
  `-installer` e, só no monorepo, `-demo`) e dois starters
  (`twstec/starter-livewire` e `twstec/starter-react`), publicados por split
  em repositórios só-leitura e no Packagist. `composer create-project
  "twstec/starter-livewire:^2.0@beta"` (ou `starter-react`) cria um projeto
  limpo, sem a demonstração; `php artisan tws:install` escolhe os módulos
  opcionais (contas e API, uploads, `/admin`).
- **Contas com membros** (dono, admin, member), convites, transferência de
  propriedade e exclusão de conta, com toda recusa na trilha de auditoria.
- **Uploads da conta** e foto de perfil pessoal.
- **Starter React** (Inertia + TypeScript) com o mesmo backend do Livewire.

### Atualizando da 1.x para a 2.0 (resumo)

O detalhe está nas seções "Quebra de compatibilidade" e "Atualizando um clone
existente", abaixo. Em produção:

1. **Backup do banco** e uma **janela de manutenção** (ver os riscos abaixo).
2. **Esvazie a fila antes do deploy**: pare de aceitar trabalho novo, deixe o
   Horizon terminar o que está na fila (`php artisan horizon:pause`, espere a
   fila zerar, `php artisan horizon:terminate`). Um job da 1.x que rode depois
   da migração não conhece a conta (projetos, chaves e uploads passam a ser
   da conta) e falha.
3. **Pepper das chaves de API**: defina `API_KEYS_HASH_PEPPER` (dedicado). Se
   a 1.x usava o fallback da `APP_KEY`, declare a `APP_KEY` atual em
   `API_KEYS_PREVIOUS_HASH_PEPPERS` — as chaves emitidas continuam
   autenticando e migram de hash no primeiro uso. Se o `.env` tinha
   `API_KEYS_HASH_PEPPER=` vazio, ver "Pepper vazio" em `docs/api.md`.
4. **Demonstração**: se a instalação rodava a demo, **antes** de subir a 2.0
   rode `php artisan demo:uninstall --drop-tables` (tira os gatilhos das
   contas demo, que ficariam intocáveis no banco depois que o pacote sai) —
   a imagem de produção da 2.0 não tem a demo.
5. Troque o código próprio conforme "Quebra de compatibilidade" (a trava de
   arquitetura do starter aponta consulta que pula o escopo da conta).
6. Suba a imagem nova; o container `migrate` roda `php artisan migrate --force`
   (cria as contas, passa projetos, chaves e uploads para elas, instala os
   gatilhos); depois reinicie Horizon e agendador e retome a fila
   (`php artisan horizon:continue`, se pausou sem terminar).

### Riscos de deploy conhecidos

- **A migração das contas roda numa transação** (PostgreSQL): cria a conta
  pessoal de cada pessoa e passa projetos e chaves, por faixas
  (`ACCOUNTS_MIGRATION_CHUNK`), e só confirma no fim. As tabelas de projetos e
  chaves ficam travadas até lá; a autenticação da API por chave espera. Numa
  base grande, isso é uma **janela de manutenção**, não um deploy sem parada.
  Se falhar, nada muda (e `migrate:rollback` desfaz depois de um sucesso).
- **Fila com jobs da 1.x**: ver o passo 2 acima — sem esvaziar, os jobs
  antigos falham depois da migração (ficam em `failed_jobs`).
- **`demo:uninstall` antes de tirar a demo**: sem ele, os gatilhos das contas
  demo continuam no banco e `demo@…`/`admin@…` seguem intocáveis.
- **Pepper**: trocar a `APP_KEY` sem declarar a antiga como pepper anterior
  (quando ela era o fallback) invalida todas as chaves de API emitidas.
- **Projeto criado pelo `create-project`**: o `.env.example` aponta para o
  PostgreSQL do Docker de desenvolvimento do monorepo (`DB_HOST=postgres`),
  que o projeto não tem — as migrations ficam para depois (`--graceful`), até
  o `.env` apontar para um banco. A imagem de produção do projeto instala os
  pacotes do kit pelo Packagist (o mesmo Dockerfile do monorepo).

### Adicionado
- **Pré-lançamento: imagem de produção de um projeto criado pelo
  `create-project`.** O Dockerfile de produção dos dois starters tem um
  estágio `packages` vazio, que o contexto de build nomeado do monorepo
  substitui: no monorepo os pacotes vêm da pasta `packages/`; num projeto
  criado a partir dos pacotes publicados, do Composer — o mesmo arquivo.
  O `docker-compose.prod.yml` publicado sai sem o `additional_contexts` do
  monorepo (`prepare-composer.php`). A simulação da instalação publicada, no
  CI, constrói as imagens (app e nginx) do projeto criado, dos dois starters,
  e passa as conferências de imagem limpa (`.github/images/check-livewire-app.sh`,
  novo, e `check-react-app.sh`).
- **Pré-lançamento: espelhos prontos para publicar.** `LICENSE` nos dois
  starters; `SECURITY.md` em cada pasta publicada, apontando para o
  monorepo; READMEs dos espelhos com o link do monorepo, das docs e a
  instalação pelo Packagist (links relativos trocados por absolutos, que
  valem no espelho); `.gitattributes` no starter Livewire.
- **Starter React — fase F11c: E2E, imagem de produção, combinações e
  publicação preparada.** E2E em Playwright (`starters/react/tests/e2e`):
  cadastro com verificação de e-mail e login com segundo fator pelo Mailpit,
  perfil (idioma, tema, foto), senha de transação, contas (convidar → aceitar
  criando o acesso → trocar de conta → transferir com senha de transação e
  código → remover), chave de API com a secreta uma vez, projetos e o `/admin`
  (login e ação auditada); pessoas fixas por `tests/e2e/fixtures.php`,
  limpeza pelo `/admin` independente do idioma e varredura final. Imagem de
  produção própria (`starters/react/docker`, app e nginx, no desenho da do
  Livewire), conferida por `.github/images/check-react-app.sh` num job novo
  do CI (**"Imagens de produção do starter React"**, não obrigatório; os 4
  checks obrigatórios não mudaram). As combinações de módulos do Livewire
  (sem uploads, só o `/admin`, só a base, sem o `/admin`) agora também no
  React, e a instalação publicada simulada também com
  `create-project twstec/starter-react` (`STARTER=react`). Publicação
  preparada (continua desligada): `starters/react →
  kelvindk9w/twstec-starter-react` no split.
- **Starter React — fase F11b: contas, membros, chaves de API, projetos e
  foto de perfil.** Seletor de conta em todo o painel; página da conta
  (renomear, membros com papéis pela regra do pacote, convites, transferir e
  excluir com senha de transação + código); criar conta de empresa; tela
  pública do convite (aceitar logado, entrar e voltar, criar o acesso já
  verificado, estados de erro sem dado da conta); chaves de API (criar com
  escopos e projetos, a secreta **uma vez** — só na resposta imediata, como
  `flash` do Inertia —, rotacionar com transição, revogar, vínculo com
  projetos); projetos (criar, renomear, arquivar/reativar, excluir); foto de
  perfil (enviar, validada pelo conteúdo, e tirar). Tudo sobre as Actions e os
  serviços dos pacotes, com a trilha gravada por eles; respostas Inertia dos
  contratos de convite e troca de conta; rotas com parâmetro enviadas ao front
  como modelo. `twstec/kit-uploads`: `AvatarService::remove()`.
- **Starter React (`starters/react`, `twstec/starter-react`) — fase F11a:
  base e autenticação.** React 19 + Inertia 3 + TypeScript + Tailwind 4 +
  shadcn/ui a partir do kit oficial React do Laravel, com a autenticação do
  `twstec/kit-auth` no lugar do Fortify: telas Inertia (login, cadastro,
  verificação de e-mail, esqueci/redefinir senha, segundo fator por código de
  e-mail), envios pelos controllers do pacote (com o `throttle:sensitive`
  deles) e as **implementações Inertia dos 11 contratos de resposta** — quem
  entra ou sai recebe carga completa (409 + `X-Inertia-Location`), o destino
  guardado passa pelo `SafeRedirect`. Painel mínimo com a arquitetura de
  informação do Livewire (menu lateral e avatar): painel inicial com os
  números da conta (`AccountOverviewQuery`), perfil (nome, idioma, tema,
  senha de login, senha de transação e o segundo fator como ação sensível,
  com o token emitido e consumido no servidor) e notificações. i18n pt-BR/en/es
  pelos arquivos de tradução do Laravel, enviados uma vez por idioma; tema
  claro/escuro/sistema com o padrão da conta; props compartilhadas em lista
  fechada, sem nenhuma credencial (teste que varre todas as telas); CSP estrita
  sem `unsafe-eval` (o servidor do Vite só entra em `APP_ENV=local`, com o
  `public/hot`); módulos opcionais detectados por `Kit::has()` e enviados ao
  front; o mesmo `/admin`. Docker de dev: serviços `react-*` na porta 8181, com
  banco (`tws_starter_react`), bancos do Redis e cookie de sessão próprios. CI:
  passos do React dentro dos dois jobs de teste (Pint, auditorias, tipos,
  lint/formatação, build, Pest no SQLite e no PostgreSQL), sem check novo. Ver
  [starters/react/README.md](starters/react/README.md) e
  [docs/instalacao.md](docs/instalacao.md#starter-react).
- **Módulos opcionais e o instalador `php artisan tws:install`.**
  `twstec/kit-foundation` e `twstec/kit-auth` vêm sempre; contas e API
  (`twstec/kit-accounts`), uploads (`twstec/kit-uploads`, que exige contas) e
  o painel `/admin` (`twstec/kit-admin`) passam a ser **opcionais**. O
  instalador (pacote novo `twstec/kit-installer`, em `require-dev` do
  starter) pergunta os módulos e a demonstração (Laravel Prompts) ou recebe
  `--with`/`--without`/`--no-demo`, e aplica: `demo:uninstall` antes de a
  demo sair, `composer remove`/`require`, `optimize:clear`, o `.env` (do
  `.env.example` se faltar), a `APP_KEY` e o pepper dedicado das chaves de
  API quando faltam (a `APP_KEY` que já existia vai para os peppers
  anteriores — nenhuma chave emitida deixa de autenticar) e `migrate`.
  Idempotente; recusa `APP_ENV=production` sem `--force`. Ver
  [docs/instalacao.md](docs/instalacao.md).
- **Detecção de módulos num ponto só:** `Twstec\Kit\Foundation\Kit::has()`
  e a diretiva `@kit('uploads') … @else … @endkit`. O starter pergunta antes de
  registrar rota, item de menu ou bloco de tela de um módulo opcional; sem o
  módulo, a rota não existe (404), o menu não a mostra e o painel inicial abre
  com os atalhos da conta. O model de usuário compõe o acesso ao `/admin` e a
  foto de perfil por nomes do próprio aplicativo
  (`app/Support/optional-modules.php`), que viram a peça do pacote ou uma
  peça neutra.
- **O `/admin` se adapta aos pacotes instalados:** sem contas, sem as telas de
  contas, chaves e projetos (e o que delas dependia nos dashboards, na trilha
  e na guarda de exclusão); sem uploads, sem a tela de uploads, o widget e o
  campo de foto. `twstec/kit-accounts` e `twstec/kit-uploads` saem do
  `require` do `twstec/kit-admin` (ficam em `suggest`).
- **CI das combinações:** o job do SQLite passa, com o instalador, pelas
  combinações sem uploads, só o `/admin`, só a base e sem o `/admin` (build do
  front e `pest` em cada uma), depois do "sem a demo" que já existia.
- **Preparação da publicação (desligada):** `composer.json` de cada pacote
  pronto para o Packagist (homepage, suporte, autores, `branch-alias`); o
  starter vira `twstec/starter-livewire` (projeto; `post-create-project-cmd`
  chama o instalador) para `composer create-project` e
  `laravel new --using=`; o workflow `split.yml` (tag `v2.*` → 7 repositórios
  só-leitura `kelvindk9w/twstec-*`, desligado até a variável
  `KIT_SPLIT_ENABLED`); e a **simulação da instalação publicada** no CI — os
  pacotes empacotados com `composer archive` e o projeto criado só a partir
  deles, com build e suíte.
- **A demonstração vive só no monorepo:** `twstec/kit-demo` não é publicada
  (sem repositório só-leitura, fora do split). O `composer.json` publicado do
  starter sai sem ela — quem cria um projeto recebe o starter limpo, com a
  página inicial do produto (os testes da demo pulam). No monorepo nada muda:
  ela segue em `require-dev` e o ambiente de desenvolvimento tem as landings.
- **Uploads da conta** (`twstec/kit-uploads`). Todo upload passa a pertencer
  a uma **conta** (`account_id`) e guarda quem enviou (`created_by`); a web e
  a API gravam do mesmo jeito (a conta atual e quem agiu). O isolamento é o
  mesmo dos projetos e das chaves: toda consulta sai filtrada pela conta atual
  e, sem conta, dá erro; a URL assinada só sai para upload da conta atual (ou
  em modo sistema declarado, como no `/admin`). A **foto de perfil é da
  pessoa**: vira um upload pessoal, sem conta, que aparece em todas as contas
  dela e é lido só pela foto de perfil — restrito ao upload que a própria
  pessoa aponta. Migração dos uploads antigos na `php artisan migrate` (ver
  "Quebra de compatibilidade — uploads da conta").
- **LGPD — excluir a pessoa apaga os arquivos dela:** a foto de perfil, as
  fotos pessoais que ela enviou e os uploads das contas que somem junto (a
  pessoal e as de que era a única dona) saem do banco e do **disco**; os
  uploads que ela criou em contas de outras pessoas ficam (são daquela conta).
  Excluir uma **conta** apaga os uploads dela. Os registros saem na transação
  da exclusão; os arquivos, por job na fila **depois do commit**, com nova
  tentativa; exclusão recusada ou desfeita não apaga nada. Trilha de auditoria
  (`upload.erased`, `upload.files_deleted`) só com contagens e motivo.
- **`uploads:prune-orphans`** (com `--dry-run`): apaga os órfãos antigos da
  migração, as fotos pessoais que não são a foto de ninguém e os arquivos nas
  pastas de upload sem registro no banco; agendado pelo próprio pacote
  (`UPLOADS_PRUNE_SCHEDULE`, vazio desliga com aviso no log). Novas variáveis
  `UPLOADS_PRUNE_*` e `UPLOADS_MIGRATION_CHUNK` (`.env.example`).
- **`/admin`:** a tela de Uploads mostra a conta de cada linha, quem enviou e
  o tipo (da conta, foto pessoal, órfão), com filtro por conta e por tipo; a
  Auditoria filtra pela conta em que a ação aconteceu.
- **Cache do papel por requisição** (`twstec/kit-accounts`): as perguntas de
  papel de uma tela consultam o banco uma vez por conta e pessoa; o cache some
  quando um vínculo muda, no fim de cada requisição e a cada job da fila.
- **Eventos de exclusão** no `twstec/kit-accounts` para quem guarda dado das
  contas fora dele: `PersonDeleting` (só leitura), `PersonDeleted` e
  `AccountDeleting` (dentro da transação da exclusão da conta).
- **Membros, convites e transferência de propriedade** (`twstec/kit-accounts`
  + telas no starter Livewire + "Contas" no `/admin`). Seletor de conta em todo
  o painel (conta atual, papel, troca só para conta de que a pessoa é membro);
  página da conta (`/account`) com membros em tabela ou cartões, convidar,
  reenviar e revogar convite, mudar papel e remover pela regra de quem mexe em
  quem (o dono em todos; o admin só em members; ninguém no dono), sair da
  conta, **transferir a propriedade** e **excluir a conta** (os dois com senha
  de transação + código por e-mail; o antigo dono vira admin, sempre um dono);
  criar conta de empresa. **Convite** por e-mail com token só em hash, uso
  único, validade, limites e intervalo configuráveis, sem enumeração; o aceite
  pede o mesmo e-mail e, para quem não tem conta, **cria a conta já
  verificada**. **Aviso de chave órfã** por e-mail ao dono e aos admins quando
  alguém sai, é removido ou tem o acesso excluído por qualquer caminho (as
  chaves continuam valendo; uma vez por conta, pela fila, depois do commit;
  sem segredo no e-mail). **Trilha no banco** de todo evento de conta (e `denied` nas
  recusas), na transação da mudança. A regra mora em Actions do pacote, com
  respostas HTTP em contratos (para o front React reaproveitar). No `/admin`,
  "Contas" só leitura: membros e papéis, projetos e chaves da conta. Novas
  variáveis `ACCOUNTS_INVITATION_*` e `ACCOUNTS_MAX_OWNED` (`.env.example`),
  componentes `<x-icon-button>`, `<x-view-toggle>` e `<x-account-switcher>`,
  e-mails "Convite para uma conta" e "Chave de API órfã" na galeria. Guia em
  `docs/tenancy.md`.
- **Trilha de auditoria por conta:** `audit_events.tenant_uuid` (migration do
  `twstec/kit-foundation`; o mesmo valor de `request_logs.tenant_uuid`), com
  índice por período; `AuditTrail::record()`/`denied()` aceitam a conta.
- **Contas com membros e isolamento automático** (`twstec/kit-accounts`, sem
  telas novas). Projetos e chaves de API passam a pertencer a uma **conta**
  (e guardam quem os criou); uma pessoa pode estar em várias contas, com um
  papel fixo em cada (`owner`, `admin`, `member` — exatamente um dono por
  conta, garantido no código e no banco), e toda pessoa tem a sua conta
  pessoal, com o mesmo uuid dela. Toda consulta de dado de conta sai filtrada
  sozinha pela **conta atual** (no painel, a selecionada na sessão — padrão a
  pessoal; na API, a da chave) e, **sem conta, dá erro em vez de devolver
  tudo**. O `/admin`, os comandos, os seeders e os jobs que varrem contas
  operam num **modo sistema** explícito, com motivo, e cada uso é conferido
  por uma trava de arquitetura; jobs enfileirados levam a conta de quem os
  enfileirou e a restauram no worker. Papéis com a matriz em `docs/tenancy.md`
  (também no Gate como `accounts.*`); o painel Livewire esconde e recusa (403)
  o que o papel não permite — o dono da conta pessoal, único caso da 1.x, faz
  tudo como antes. No `/admin`, projetos e chaves mostram a conta de cada
  linha (com filtro), o dono e quem criou. Guia em `docs/tenancy.md`.
- **Exclusão de pessoa com contas:** recusada enquanto ela for dona de conta
  com outros membros (no `/admin`, com o motivo na trilha; por qualquer outro
  caminho, exceção; por SQL, o gatilho do PostgreSQL); senão a conta pessoal
  sai com os dados, como na 1.x. Chaves de API de quem sai da conta continuam
  valendo (são da conta).

### Alterado
- **Starter React no dev em `http://127.0.0.1:8181`** (antes `localhost:8181`):
  cookie é por host, e em `localhost` o `XSRF-TOKEN` do React e o do Livewire
  (`localhost:8180`) eram o mesmo cookie. O nginx de dev leva `localhost:8181`
  para lá (308). Os serviços `react-*` passam a usar a imagem PHP do próprio
  starter (`starters/react/docker/php/Dockerfile`). Nada muda na produção.
- **Sem o pacote de contas, o aplicativo mantém as proteções da API** do
  `/api/health`: o `throttle:api` e o envelope de erro de `api/*`, que antes
  vinham só do `twstec/kit-accounts`, são ligados pelo `bootstrap/app.php`
  quando ele não está instalado. Com ele, nada muda.
- **Sem o `/admin`, o `/horizon` fecha** fora do ambiente local (o critério de
  acesso é o do painel). Com ele, nada muda.
- **Scripts do Composer:** `filament:upgrade`/`filament:assets` passam por
  `php artisan tws:filament-assets`, que só chama o Filament quando ele está
  instalado; o `filament/filament` sai do `require` do starter (vem pelo
  `twstec/kit-admin`). O `filament.css` só entra no build com o `/admin`.
- A migration de usuários do aplicativo só cria a chave estrangeira de
  `avatar_upload_id` quando a tabela `uploads` existe (instalação sem uploads).
- **A demonstração virou o pacote `twstec/kit-demo`** (`packages/demo`,
  namespace `Twstec\Kit\Demo`), instalado **só no desenvolvimento**: o
  starter o declara em `require-dev`. As landings (`/`, `/v2`), a vitrine
  `/ui`, o contato, o catálogo e as submissões do `/admin`, as contas demo, os
  seeders de dado fictício, as migrations da demo (mesmos nomes de arquivo:
  nenhuma migration pendente num banco existente), as views, as traduções, o
  JS, o CSS e as imagens das landings saíram do aplicativo — inclusive o que
  a separação anterior tinha deixado nele. O pacote se liga pela descoberta
  automática e pelos pontos de extensão; nenhum arquivo do produto o nomeia.
  A **imagem de produção não leva a demo** (`composer install --no-dev`; o
  código dela nem entra no contexto do build), e o CI confere isso na imagem.
  Sem a demo, `/` mostra a página inicial do produto e a suíte do starter
  passa com o `pest` de sempre (os testes do grupo `demo` pulam sozinhos).
  As landings continuam idênticas. Ver [docs/demo.md](docs/demo.md).
- **`php artisan demo:uninstall [--drop-tables]`** (no pacote da demo): tira
  do banco os gatilhos das contas demo — e, com `--drop-tables`, as tabelas e
  o registro das migrations da demo — antes do `composer remove --dev
  twstec/kit-demo`.
- **Mensagens de conta protegida neutras.** `admin.users.demo_protected`,
  `admin.command.demo_protected` e `auth.two_factor.demo_blocked` viraram
  `admin.users.account_protected`, `admin.command.account_protected` e
  `auth.two_factor.account_protected`, com texto que vale para qualquer conta
  protegida (e as notas do perfil do `/admin` deixaram de falar em "demo"). Os
  nomes antigos continuam existindo, com o mesmo texto, até a 3.0. Com a
  demonstração instalada, ela devolve às chaves o texto "de demo" de antes.
- A variante de dashboard padrão do produto é `overview,growth`. O `content`
  é da demonstração: com ela instalada e sem `DASHBOARD_ENABLED` declarado,
  ela o acrescenta ao fim da lista; declarado, vale a lista do operador (o
  `.env.example` continua listando os três).
- **Primeiro pacote: `twstec/kit-foundation`** (`packages/foundation`). A base
  de segurança e infraestrutura — filtro de ataques, limites, cabeçalhos,
  hosts e proxies, trilhas de requisição e de auditoria, e-mail, idioma,
  dinheiro, identificadores, configurações editáveis, guarda de segredos e de
  backup — saiu de `app/Core` para o pacote, que o starter instala por path
  repository. O comportamento é o mesmo: a pilha de segurança continua na
  frente de tudo, na mesma ordem (agora instalada pelo provider do pacote), e
  as migrations mantêm os nomes, então nenhum banco vê migration pendente.
  As classes passam a `Twstec\Kit\Foundation\<Módulo>\…`; os nomes antigos
  `App\Core\<Módulo>\…` continuam resolvendo até a 3.0 (tabela em
  `packages/foundation/README.md`). Mensagens de log e de erro que citam uma
  classe da base passam a citar o nome novo.
- **Segundo pacote: `twstec/kit-auth`** (`packages/auth`), sem telas: a regra
  de login, cadastro, verificação de e-mail, segundo fator, senha de
  transação, ação sensível e status da conta. Mesmo comportamento, sem
  migration pendente. O pacote liga sozinho o status da conta no grupo `web`,
  os aliases `verified` e `sensitive.token` e o `throttle:sensitive` dos
  envios (opt-out: `AUTH_WEB_PROTECTIONS=false`, com aviso no log). Telas,
  rotas e `user:make-admin` ficam no starter.
- **Terceiro pacote: `twstec/kit-accounts`** (`packages/accounts`), sem
  telas: projetos, chaves de API e a API v1 (o dono continua sendo a pessoa).
  Mesmo comportamento, mesmas rotas e sem migration pendente. O pacote liga
  sozinho a autenticação por chave, os escopos, o limite por chave e o
  envelope de erro de `api/*` (opt-out: `API_KEYS_API_PROTECTIONS=false`, com
  aviso no log); as rotas `/api/v1` podem ser registradas pelo aplicativo
  (`API_KEYS_API_ROUTES=false`). Classes em `Twstec\Kit\Accounts\…`; os nomes
  `App\Core\Tenancy\…` e `App\Core\ApiKeys\…` resolvem até a 3.0. Telas,
  resources do painel e o agendamento da inatividade ficam no starter.
- **Quarto pacote: `twstec/kit-uploads`** (`packages/uploads`), sem telas:
  upload validado pelo conteúdo, re-encode de imagem, URL assinada, foto de
  perfil (`HasAvatar`) e o `POST /api/v1/uploads`, agora registrado pelo
  pacote no mesmo grupo da API v1 (`UPLOADS_API_ROUTES=false` deixa o
  aplicativo registrá-lo). Mesmo comportamento e sem migration pendente. O
  pacote liga sozinho a entrega assinada no disco local de uploads, mesmo que
  o disco não a declare (opt-out: `UPLOADS_PROTECTIONS=false`, com aviso no
  log). Classes em `Twstec\Kit\Uploads\…`; os nomes `App\Core\Uploads\…`
  resolvem até a 3.0. Telas, rota web do avatar e o painel ficam no starter,
  e `app/Core` deixou de existir.
- **Quinto pacote: `twstec/kit-admin`** (`packages/admin`), o super admin
  `/admin` como **plugin do Filament** (`AdminPlugin`), que o aplicativo
  registra no próprio painel: resources, páginas, login com segundo fator por
  e-mail, dashboards, a trilha de auditoria das ações, as guardas e o comando
  `user:make-admin`. Mesmo comportamento, mesmas rotas e o mesmo visual, sem
  migration. Marca, cores, tema e o seletor de idioma ficam no
  `AdminPanelProvider` do starter. As proteções do painel passam a ser ligadas
  pelo pacote, em qualquer ordem do `PanelProvider`: a allowlist de IP em
  primeiro lugar e persistente nas ações Livewire (e no download de exports),
  o acesso só de `is_admin` com conta ativa conferido também pelo pacote, e as
  ações em transação (opt-out: `ADMIN_PROTECTIONS=false`, com aviso no log).
  O tema compilado pelo aplicativo importa as fontes do pacote
  (`vendor/twstec/kit-admin/resources/css/sources.css`). Classes em
  `Twstec\Kit\Admin\…`; os nomes `App\Filament\…` e
  `App\Console\Commands\MakeAdminUser` resolvem até a 3.0, e o estado de
  tabela e de visualização guardado na sessão migra sozinho. As traduções
  `admin.*` do produto vêm do pacote; as da demonstração continuam no
  `lang/admin.php` do aplicativo.
- O canal de log `request_log` (a segunda camada das trilhas de requisição,
  segurança e auditoria) passa a vir do `twstec/kit-foundation`, com a mesma
  definição; uma aplicação sem o canal não perde mais essas linhas para o log
  de emergência, e um `request_log` próprio no `config/logging.php` vence.
- O model de usuário é do aplicativo: **`App\Models\User`** (era
  `App\Core\Auth\Models\User`). Os nomes antigos `App\Core\Auth\…`
  resolvem até a 3.0, inclusive em job na fila durante o deploy. Quem
  implementa `AccountProtection`, `VerificationChannelDriver` ou
  `RegisterResponse` passa a tipar o usuário como `AuthUser`.
- As guardas de produção (recusa sem `APP_KEY`, HTTPS, `APP_DEBUG` desligado,
  avisos dos opt-outs) e os limitadores `api` e `sensitive` passam a ser
  aplicados pelo pacote sozinho, em qualquer aplicação que o instale; saíram
  do `AppServiceProvider`. Desligar é opt-out explícito
  (`SECURITY_PRODUCTION_GUARDS=false`, `RATE_LIMIT_DEFINE_LIMITERS=false`), com
  aviso no log em produção. Nas traduções, o `lang/` do aplicativo vence o do
  pacote na mesma chave.
- **O repositório virou monorepo.** O aplicativo foi para `starters/livewire/`
  (histórico preservado); a raiz guarda o CI, a documentação (`docs/`), o
  `docker-compose.yml` de desenvolvimento e `packages/`, que recebe os pacotes
  de backend nas próximas versões. Comandos de `composer`, `npm`, `artisan`,
  Pest e Playwright rodam dentro de `starters/livewire`; `docker compose`
  funciona da raiz ou de dentro do starter.
- O código de demonstração (landings, vitrine `/ui`, contato, catálogo,
  proteção das contas demo, seeders de dado fictício) fica isolado em
  `app/Demo` e `demo/`, ligado por um único provider; o produto funciona sem
  ele.
- A regra de negócio de projetos, do dashboard do cliente e da autenticação
  saiu das telas e dos controllers para serviços e Actions; as respostas de
  autenticação passam por contratos substituíveis.

### Corrigido
- **Instabilidade do teste de idempotência do seeder de usuários da demo**
  (rodada paralela): o Faker sorteia pelo `mt_rand` global do processo, e todo
  gerador do Faker, ao ser destruído, chama `mt_srand()` sem semente; um
  gerador descartado antes (preso num ciclo de referências) podia ser coletado
  no meio da montagem da lista e o resto dela saía aleatório. A lista agora é
  montada com a coleta de ciclos desligada (`UserSeeder::linhas()`), com teste
  de regressão que provoca a coleta em cada ponto da montagem.
- **Suíte local vazando para o ambiente de dev:** o `phpunit.xml` (e o
  `phpunit.pgsql.xml`) declarava fila `sync`, e-mail `array`, sessão `array` e
  o custo mínimo do Argon2id sem `force`, e o container de dev injeta os
  valores de produção — os testes mandavam jobs para a fila do Redis de dev
  (processados pelo worker de dev contra o banco de dev), e-mails para o
  Mailpit e rodavam o hash com 64 MB. Agora forçados, como o CI já rodava.

### Segurança
- **Recusas das telas de chaves de API e de projetos na trilha.** Nos dois
  starters, toda recusa grava `denied` em `audit_events` com a ação tentada
  (`api_key.created`, `api_key.rotated`, `api_key.revoked`,
  `api_key.projects_synced`, `project.created`, `project.updated`,
  `project.deleted`), quem, a conta e o alvo: o papel que não permite (o
  mesmo 403 e a mesma mensagem), a chave ou o projeto que não está na conta
  atual (o mesmo 404 — idêntico para "de outra conta" e "não existe", sem
  revelar existência) e o projeto de fora da conta no vínculo da chave (o
  mesmo erro de validação). Novo `Account\Support\AccountResourceGuard` no
  `twstec/kit-accounts`. Na API v1, a chave autenticada que tenta além do que
  pode — escopo que não tem, ou operação de conta com chave vinculada a
  projetos — também grava `denied` (contexto `api`, `api_key.scope_denied` e
  `api_key.account_key_required`); os 401 e 404 da API continuam só no
  `request_logs`. Corrigido junto: criar chave pelo Livewire com projeto de
  outra conta forjado respondia 500 no último passo; agora é o erro de
  validação no primeiro.
- **A pré-checagem de papel das ações de conta também fica na trilha.**
  Quem não é dono e forjava transferir a propriedade ou excluir a conta
  recebia 403 da pré-checagem da tela **sem** linha em `audit_events`; o
  mesmo valia para abrir renomear, remover membro e revogar convite no
  Livewire. Agora a pré-checagem é o `authorize()` da própria Action
  (`TransferOwnership`, `DeleteAccount`, `RenameAccount`, `RemoveMember`,
  `RevokeInvitation`, no `twstec/kit-accounts`): o mesmo 403, a mesma
  mensagem, e a recusa gravada como `denied`, nos dois starters.
- **Foto de perfil no `/admin` só de upload da própria conta.** O campo de
  foto do cadastro de usuário e do perfil do admin vinculava como avatar
  qualquer upload cujo uuid chegasse no formulário, sem conferir o dono — o
  valor vem do navegador. Agora só vira foto o upload da conta editada
  (enviado por ela na web, pela chave de API dela, ou a foto atual) ou o que
  acabou de ser enviado naquele formulário; qualquer outro é recusado antes de
  gravar (nada muda, nem os outros campos) e a recusa fica na trilha de
  auditoria como `denied` (`user.updated` / `user.created`). Só
  administradores chegavam a esse campo.
- **Pepper vazio nunca é pepper.** O `.env.example` trazia
  `API_KEYS_HASH_PEPPER=` sem valor, e variável vazia não aciona o fallback do
  `env()`: o hash das chaves de API rodava com pepper de 0 caracteres, em
  silêncio — verificável por quem tivesse só uma cópia do banco. Agora vazio
  ou só espaços conta como ausente e o pepper passa a ser a `APP_KEY` (no
  config do pacote, na cópia do starter e no `ApiKeyHasher`, que cobre uma
  cópia antiga publicada no aplicativo). A linha do `.env.example` virou
  comentário, com a instrução de gerar um valor dedicado.
- **Peppers anteriores** (`API_KEYS_PREVIOUS_HASH_PEPPERS`, no estilo do
  `APP_PREVIOUS_KEYS`): trocar o pepper — ou sair do fallback da `APP_KEY` —
  não invalida mais as chaves emitidas. A chave que confere com um anterior
  autentica e tem o hash regravado com o atual no primeiro uso (evento
  `api_keys.secret_hash.migrated` no `request_log`, sem segredo). Todos os
  peppers aceitos são comparados em tempo constante; a recusa continua 401 no
  envelope, contando para o limite de falhas.
- **Legado do pepper vazio** (`API_KEYS_ACCEPT_EMPTY_PEPPER_LEGACY`, desligada
  por padrão): aceita e migra as chaves emitidas com o pepper vazio.
- Em `APP_ENV=production` o boot avisa no log, a cada boot, quando não há
  pepper dedicado (ausente ou vazio) e quando a flag do legado está ligada.
  Aviso, não recusa.

**Upgrade — quem tem `API_KEYS_HASH_PEPPER=` vazio e já emitiu chaves** (todo
servidor montado a partir do `.env.example` antigo): sem ação, essas chaves
passam a receber 401 depois do deploy. Antes do deploy:
1. defina um `API_KEYS_HASH_PEPPER` dedicado (`php artisan tinker` →
   `Str::random(64)`) e ligue `API_KEYS_ACCEPT_EMPTY_PEPPER_LEGACY=true`;
2. cada chave migra para o pepper novo no primeiro uso (acompanhe
   `api_keys.secret_hash.migrated` no `request_log`);
3. desligue a flag quando todas as chaves em uso tiverem migrado ou sido
   rotacionadas — com a inatividade ligada (padrão), bastam
   `API_KEYS_INACTIVITY_MONTHS` meses. Chave que não migrou na janela precisa
   ser rotacionada.

Quem não tinha pepper dedicado (variável ausente) não é afetado; para sair do
fallback da `APP_KEY`, defina o pepper e declare a `APP_KEY` atual em
`API_KEYS_PREVIOUS_HASH_PEPPERS`. Detalhes em `docs/api.md`.

### Quebra de compatibilidade — contas com membros

O que muda para quem tem código próprio sobre o `twstec/kit-accounts` (a API
HTTP v1 não muda: mesmas rotas, respostas, códigos e envelopes):

- **Dado de conta sem conta atual é exceção.** Consulta a `Project`/`ApiKey`
  num comando, job, seeder, tinker ou teste sem conta atual lança
  `MissingAccountContextException`. Declare: `Accounts::asSystem('motivo', fn
  () => …)` (todas as contas) ou `Accounts::actingAs($conta, fn () => …)`.
  Jobs enfileirados de uma requisição levam a conta sozinhos.
- **`projects.user_id` e `api_keys.user_id` saíram**: `account_id` +
  `created_by`. `Project::owner()` e `ApiKey::owner()` saíram: use
  `account()`, `creator()` e `account->owner`.
- **`tenant()` devolve a conta** (`Account`), não mais a pessoa; a pessoa por
  trás da chave é `app(TenantContext::class)->user()` (e o `$request->user()`
  da rota). `TenantContext::resolve()` recebe conta, chave e pessoa.
- Serviços: `ProjectService::list()`/`find($uuid)` (eram
  `listForUser`/`findForUser`), `ApiKeyService::resolveProjectIds($uuids)`
  (sem a pessoa), `AccountOverviewQuery::forCurrentAccount()` (era
  `for($pessoa)`) — todos na conta atual. `ProjectService::create()` e
  `ApiKeyService::create()` mantêm a assinatura; o primeiro parâmetro é quem
  cria, e a conta é a atual.
- Excluir pessoa **dona de conta com outros membros** passa a ser recusado.
- Testes com `Livewire::test` de telas do `/admin` precisam declarar o modo
  sistema (o painel o declara pelo middleware; o `Livewire::test` não passa
  por ele) — o starter faz isso em `tests/Pest.php`.

**Atualizando uma base da 1.x** (a migração dos dados roda no
`php artisan migrate`):
1. faça backup do banco;
2. `php artisan migrate` — cria a conta pessoal de cada pessoa com o mesmo id
   e uuid, passa projetos e chaves para ela (`created_by` = o dono), confere
   que nada ficou sem conta e instala os gatilhos. Em lotes
   (`ACCOUNTS_MIGRATION_CHUNK`, padrão 1000); no PostgreSQL, numa transação.
   `migrate:rollback` desfaz (devolve `user_id`). A trilha de auditoria e a de
   requisições não são reescritas;
3. reinicie filas e agendador (`docker compose restart queue scheduler`);
4. troque o código próprio conforme a lista acima (a trava de arquitetura do
   starter aponta consulta que pula o escopo).

### Quebra de compatibilidade — uploads da conta

- **`uploads.user_id` e `uploads.tenant_uuid` saíram**: `account_id` (a
  conta; nulo só na foto pessoal e no órfão da migração), `created_by` (quem
  enviou), `personal` e `orphaned_at`. `Upload::owner()` saiu: use
  `account()`, `creator()`.
- **Upload é dado de conta**: `Upload::query()` sem conta atual lança
  `MissingAccountContextException`; `SecureUploadService::handle()` exige conta
  atual (grava nela). A foto de perfil vai por
  `SecureUploadService::handlePersonal()` / `Avatar\AvatarService`.
- **`Upload::url()` só assina upload da conta atual** (ou em modo sistema):
  fora disso, `UploadOutsideAccountException`. A foto de perfil se lê por
  `avatarUpload()` / `avatarUrl()` (a relação `avatar()` passa pelo escopo da
  conta e não enxerga a foto pessoal).
- A migration `2026_09_28_000001_move_uploads_to_accounts` (do pacote) passa os
  uploads antigos: foto de perfil em uso → pessoal; `user_id` → conta pessoal
  de quem enviou; `tenant_uuid` → a conta com aquele uuid; sem destino →
  órfão (`orphaned_at`), nunca uma conta qualquer. Em lotes
  (`UPLOADS_MIGRATION_CHUNK`), idempotente e reversível (o órfão volta sem
  dono). Os arquivos não mudam de lugar: as URLs assinadas antigas continuam
  abrindo o mesmo conteúdo.

### Atualizando um clone existente
1. `docker compose down` **antes** do `git pull`.
2. Depois do pull, mover para `starters/livewire/` o que não é versionado:
   `.env`, `vendor/`, `node_modules/`, `public/build/` e o conteúdo de
   `storage/`.
3. `docker compose up -d`. O nome do projeto Compose é fixo
   (`tws-laravel-starter-kit`), então o banco de desenvolvimento é o mesmo; em
   clone com outro nome de pasta, defina `COMPOSE_PROJECT_NAME` com o nome
   antigo para reaproveitar os volumes.
4. `php artisan migrate` (há uma migration nova da demo) e `npm run build`.
5. Instalar as dependências PHP de novo, montando a **raiz** do repositório no
   container do Composer (o starter instala `packages/foundation` por path
   repository — ver o README) e subir com `docker compose up -d --build` (os
   containers PHP passam a montar `packages/` em `/var/packages`). Quem tinha
   código próprio usando `App\Core\<Módulo da base>\…` continua funcionando
   pelos apelidos; troque os `use` antes da 3.0. O mesmo vale para
   `App\Core\Auth\…` (agora `Twstec\Kit\Auth\…`, e `App\Models\User` para o
   model); um `AUTH_MODEL` antigo no `.env` também continua valendo.
   O mesmo para `App\Filament\…` (agora `Twstec\Kit\Admin\…`): um resource
   próprio que estende `BaseResource` ou uma config de dashboards publicada
   com os nomes antigos continuam funcionando.
6. Se o `.env` de desenvolvimento tem `API_KEYS_HASH_PEPPER=` vazio (vindo do
   `.env.example` antigo), as chaves de API já criadas no banco de dev foram
   gravadas com pepper vazio: acrescente `API_KEYS_ACCEPT_EMPTY_PEPPER_LEGACY=true`
   para que continuem autenticando (e migrem no primeiro uso), ou recrie-as.
7. O build do front em container precisa enxergar `packages/` (o tema do
   `/admin` importa as fontes do pacote): acrescente
   `-v $(pwd)/../../packages:/packages` ao `docker run … npm run build`.
8. Contas com membros: `php artisan migrate` migra os dados (ver "Quebra de
   compatibilidade — contas com membros" acima) e `docker compose restart
   queue scheduler`.
9. Uploads da conta: `php artisan migrate` passa os uploads antigos para as
   contas (ver "Quebra de compatibilidade — uploads da conta" acima) e
   `docker compose restart queue scheduler` (o worker precisa do job novo de
   remoção de arquivos; o agendador, da limpeza `uploads:prune-orphans`).
10. Demonstração como pacote: instalar as dependências PHP de novo (o
   `composer.json` passa a exigir `twstec/kit-demo` em `require-dev`, por path
   repository), `npm run build` (as entradas e as imagens das landings vêm do
   pacote) e `php artisan config:clear`. Nenhuma migration nova: as da demo
   mantêm os nomes. Código próprio que usava `App\Demo\…` passa a
   `Twstec\Kit\Demo\…`; quem tinha tirado o `DemoServiceProvider` de
   `bootstrap/providers.php` para desligar a demo agora tira o pacote
   (`php artisan demo:uninstall --drop-tables` e
   `composer remove --dev twstec/kit-demo`).
11. Módulos opcionais: instalar as dependências PHP de novo (o
   `composer.json` do starter passa a exigir `twstec/kit-installer` em
   `require-dev` e deixa de declarar o `filament/filament`, que vem pelo
   admin) e `php artisan config:clear`. Nada muda num clone completo; para
   tirar módulos, `php artisan tws:install` (ver
   [docs/instalacao.md](docs/instalacao.md)). Código próprio que usa telas ou
   classes de `accounts`, `uploads` ou `admin` deve perguntar
   `Kit::has('<módulo>')` antes, se você pretende tirar o módulo.
12. Starter React no dev: no `starters/react/.env`, troque `APP_URL` (e
   `PLATFORM_OFFICIAL_URL`) de `http://localhost:8181` para
   `http://127.0.0.1:8181` e recrie os serviços `react-*`
   (`docker compose up -d --build --force-recreate --no-deps react-app
   react-queue react-scheduler react-nginx`). Para o E2E do React, crie as
   pessoas fixas: `docker compose exec -T react-app php artisan tinker
   --execute="require 'tests/e2e/fixtures.php';"`.

## [1.1.1] — 2026-09-24

Correção de segurança da linha 1.x (a mesma correção está na 2.0.0-beta.1
acima, para a 2.0).

### Segurança
- Pepper vazio das chaves de API deixa de valer como pepper: vazio conta como
  ausente e cai na `APP_KEY`; peppers anteriores e o legado do pepper vazio
  (`API_KEYS_ACCEPT_EMPTY_PEPPER_LEGACY`, desligado por padrão) continuam
  autenticando e migram no primeiro uso. Passo a passo de upgrade no
  CHANGELOG da tag `v1.1.1` e em `docs/api.md`.

## [1.1.0] — 2026-09-24

### Adicionado
- `/admin` → Usuários: ação de suporte **Marcar e-mail como verificado**
  (listagem, cards e detalhe; só para conta não verificada, nunca para conta
  demo, com confirmação e registrada na trilha de auditoria) e filtro
  **E-mail verificado: sim/não**.
- **Trilha de auditoria de ações no banco** (`audit_events`, append-only):
  toda escrita do `/admin` — usuários (criar, editar, excluir, bloquear,
  desbloquear, marcar e-mail verificado), 2FA do próprio admin, chaves de
  API, produtos, configurações (chave e de/para) e perfil — e o
  `user:make-admin` (contexto `console`) gravam quem agiu, o registro
  afetado, o antes/depois redigido (nunca senha, hash, token ou código;
  e-mail e nome mascarados), IP, User-Agent e o `correlation_id` da linha
  de `request_logs`. Tentativas recusadas pelas guardas ficam como
  `denied`. A captura é central (`AdminAudit` + `AuditTrail`): resource
  novo já nasce auditado, e um teste de arquitetura reprova escrita que
  escapa da trilha. Falha fechada: o painel roda Actions e Criar/Salvar em
  transação, e sem a linha da trilha a mudança é desfeita.
- Tela **Auditoria** no `/admin` (somente leitura, pt-BR/en/es): filtros por
  ação, resultado, origem, quem agiu, registro afetado e período; detalhe
  com o resumo mascarado e link para a requisição.
- Retenção da trilha por `AUDIT_RETENTION_DAYS` (padrão 365; 0 = não poda),
  com poda diária `audit:prune` — a única remoção aceita; no PostgreSQL um
  gatilho recusa UPDATE/TRUNCATE e DELETE fora da poda.
- Segunda camada no arquivo: linha `audit.event` (depois do commit) e
  `audit.persist_failed`, no lugar da antiga `admin.action`.

### Alterado
- Dependências: Filament 5.8.4, Laravel 13.33.0, Horizon 5.50.0,
  Livewire 4.4.6 (e brick/math 1.0.0, transitiva).
- O E2E da verificação de e-mail apaga a conta e as mensagens que cria, como
  o de duas etapas (limpeza comum em `tests/e2e/support/cleanup.js`).

## [1.0.0] — 2026-09-24

Primeira versão estável. Base Laravel 13 com Livewire 4 (painel do cliente)
e Filament 5 (super admin), testada contra PostgreSQL 18.

### Autenticação e contas
- Cadastro, login, recuperação de senha e verificação de e-mail obrigatória
  (desligável por `.env`).
- Verificação em duas etapas opcional no login, por código enviado por
  e-mail, no painel do cliente e no `/admin`.
- Senha de transação e confirmação por código para ações sensíveis.
- Política de senha configurável por `.env` (padrão: 6 caracteres).
- Conta bloqueada, pendente ou não verificada perde o acesso na próxima
  requisição.

### API
- API v1 com par de chaves (pública + secreta com hash e pepper), escopos,
  vínculo opcional a projetos, rotação com período de graça e expiração por
  inatividade.
- Limite de requisições por chave, limite de falha de autenticação por
  chave e por IP, e envelope de erro padronizado sem vazamento de detalhes.

### Segurança
- Hosts e proxies confiáveis explícitos; `Host` forjado recebe 400.
- Limite de requisições na borda para todo o tráfego.
- Filtro de ataques em modo observar (padrão) ou bloquear, com inspeção de
  query, corpo, cabeçalhos relevantes e caminho.
- Uploads validados pelo conteúdo, reprocessados e servidos por URL
  assinada.
- Cabeçalhos de segurança e CSP por rota; versões de PHP e nginx ocultas.
- Contas demo protegidas no painel, no model e no banco.

### Trilha de auditoria e LGPD
- Registro de cada requisição com identificador de correlação gerado pelo
  servidor, sem gravar o caminho real (tokens na URL não vazam).
- Redação de CPF, CNPJ, e-mail e número de cartão (validado por Luhn) em
  logs e submissões.
- Contenção da gravação em varreduras anônimas.

### Operação
- Imagem de produção enxuta e sem arquivos sensíveis, construída no CI.
- Produção recusa subir sem `APP_KEY`, recusa backup sem criptografia e
  recusa mailer que não entrega (`log`/`array`).
- Payloads de e-mail criptografados na fila; retenção de jobs falhos.
- Backup criptografado do banco para armazenamento compatível com S3.

### Interface
- Painel do cliente com o layout do site, menu lateral e avatar.
- Três dashboards de admin nomeados, alternador tabela/cartões e base de
  componentização para telas novas.
- Template único de e-mail, pré-visualização em desenvolvimento, i18n
  pt-BR/en/es e tema claro/escuro.

### Qualidade
- Suíte Pest rodando em PostgreSQL e em SQLite no CI, testes de ponta a
  ponta com Playwright, build das imagens de produção obrigatório para
  promover código.

[Não publicado]: https://github.com/kelvindk9w/tws-laravel-starter-kit/compare/v2.7.0...desenvolvimento
[2.7.0]: https://github.com/kelvindk9w/tws-laravel-starter-kit/compare/v2.6.0...v2.7.0
[2.6.0]: https://github.com/kelvindk9w/tws-laravel-starter-kit/compare/v2.5.0...v2.6.0
[2.5.0]: https://github.com/kelvindk9w/tws-laravel-starter-kit/compare/v2.4.0...v2.5.0
[2.4.0]: https://github.com/kelvindk9w/tws-laravel-starter-kit/compare/v2.3.0...v2.4.0
[2.3.0]: https://github.com/kelvindk9w/tws-laravel-starter-kit/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/kelvindk9w/tws-laravel-starter-kit/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/kelvindk9w/tws-laravel-starter-kit/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v2.0.0
[2.0.0-beta.23]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v2.0.0-beta.23
[2.0.0-beta.22]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v2.0.0-beta.22
[2.0.0-beta.21]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v2.0.0-beta.21
[2.0.0-beta.20]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v2.0.0-beta.20
[2.0.0-beta.19]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v2.0.0-beta.19
[2.0.0-beta.18]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v2.0.0-beta.18
[2.0.0-beta.17]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v2.0.0-beta.17
[2.0.0-beta.16]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v2.0.0-beta.16
[2.0.0-beta.15]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v2.0.0-beta.15
[2.0.0-beta.14]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v2.0.0-beta.14
[2.0.0-beta.13]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v2.0.0-beta.13
[2.0.0-beta.12]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v2.0.0-beta.12
[2.0.0-beta.11]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v2.0.0-beta.11
[2.0.0-beta.10]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v2.0.0-beta.10
[2.0.0-beta.9]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v2.0.0-beta.9
[2.0.0-beta.8]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v2.0.0-beta.8
[2.0.0-beta.7]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v2.0.0-beta.7
[2.0.0-beta.6]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v2.0.0-beta.6
[2.0.0-beta.5]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v2.0.0-beta.5
[2.0.0-beta.4]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v2.0.0-beta.4
[2.0.0-beta.3]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v2.0.0-beta.3
[2.0.0-beta.2]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v2.0.0-beta.2
[2.0.0-beta.1]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v2.0.0-beta.1
[1.1.1]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v1.1.1
[1.1.0]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v1.1.0
[1.0.0]: https://github.com/kelvindk9w/tws-laravel-starter-kit/releases/tag/v1.0.0
