# Changelog da fork

Formato: mais recente primeiro. Datas em AAAA-MM-DD.

## [Não lançado] — branch `feat/public-access`

### Adicionado
- `web.origin` aceita uma lista de origens separada por vírgula. `docker/compose/traccar-sse.xml` e `debug.xml`
  liberam `http://localhost:8000` e `https://ceamazon.com.br`. Ver
  [public-access.md](public-access.md#liberando-outros-fronts-cors).
- Front, tela **Fatores**: seção "Como funciona" com as regras de vigência, dicas em cada campo e por parâmetro
  (o que é, onde achar, onde entra no relatório), aviso de valor fora da escala do padrão e de conflito com
  registro existente, prévia de onde o valor vai valer (antes, durante, depois e categorias com valor próprio),
  valores em vigor por dia e categoria e linha do tempo por parâmetro. Regras de vigência no navegador iguais às do
  servidor. Ver [frontend.md](frontend.md#fatores-de-emissão-settingsemission-factors).
- Relatórios de emissão, consumo e custo calculados no servidor (BFF): `GET /api/v1/reports/emissions/fleet`,
  `/monthly` e `/instant`. O front deixou de baixar todas as posições do ano de cada dispositivo e de calcular no
  navegador; recebe as linhas prontas (mês ou hora), o resumo dos cards, o trajeto afinado (até 2000 pontos) e o
  memorial de cálculo. Distância por hora a partir de `totalDistance`, com trava de salto (150 km/h) em todos os
  relatórios. Ver [emissoes.md](emissoes.md).
- Histórico dos parâmetros do cálculo (fatores de emissão do diesel e da rede, preço do diesel, tarifa de energia,
  rendimento e consumo) por ano, mês ou dia, opcionalmente por categoria, com fonte: tabela `tc_emission_factors`
  (`schema/changelog-sse-1.0.0.xml`) e `GET`/`POST`/`PUT`/`DELETE /api/v1/emission-factors` (alteração só
  administrador, registrada na auditoria). Cada dia do relatório usa o valor mais específico que o cobre; sem
  nenhum, o último anterior; antes de tudo, o padrão do memorial UFPA (os antigos valores fixos do front). Ver
  [emissoes.md](emissoes.md).
- Configuração `emissions.combustionCategories`, `emissions.maxHourlyDistance`, `emissions.instantMaxDays`,
  `emissions.monthlyMaxMonths` e `emissions.routeMaxPoints`.
- Front: tela **Fatores** (`/settings/emission-factors`, administrador) para manter o histórico, e card
  **Memorial de Cálculo** nos Relatórios. Ver [frontend.md](frontend.md#relatórios-settingsreports).
- Buffer de reordenação adaptativo: posições ao vivo (horário do GPS a até `server.buffering.liveTolerance`, padrão
  10 s, do servidor, e em ordem) são liberadas na hora; só históricas ou fora de ordem esperam
  `server.buffering.threshold` (3 s). A posição ao vivo deixou de chegar ~3 s depois da mensagem. `0` volta ao
  comportamento original. Ver [processamento.md](processamento.md).
- `DistanceHandler`: posição fora de ordem tem a distância medida a partir da posição anterior por horário, não da
  mais nova. Contadores de posições ao vivo, retidas e fora de ordem no painel **Desempenho**.
- Medição do tempo de processamento das posições, etapa por etapa (buffer, fila, cada handler, pós-processamento,
  total): `ProcessingTimings`, instrumentação no `ProcessingHandler` e `GET`/`DELETE /api/processing/timings`
  (administrador). Front: painel **Desempenho** na tela Logs e, em cada linha, "aguardando posição…" e depois o
  tempo até a posição chegar ("+3 s"). Resultado: o atraso de ~3 s é o buffer de reordenação
  (`server.buffering.threshold`, padrão do Traccar 3000 ms); os handlers somam milissegundos. Ver
  [processamento.md](processamento.md).
- Front: tela **Logs** em lista (uma linha por mensagem, a mais recente embaixo, clique abre os detalhes), com
  **Seguir** (fica na última mensagem; rolar para cima desliga) e máximo de linhas configurável (100 a 5.000,
  salvo no navegador). Os detalhes de cada mensagem seguem o formato do popup do mapa: dados
  da mensagem (tipo, formato, tamanho, IP, horário do servidor) e o `DeviceDetails` com a posição gerada por
  aquela mensagem. Backend: `LogRecord` ganhou `time` (quando o servidor leu a mensagem), usado para ligar o log à
  posição. Ver [frontend.md](frontend.md#logs-em-tempo-real-settingslogs).
- Front: tela **Logs** (`/settings/logs`) com as mensagens brutas dos rastreadores em tempo real (evento `logs` do
  `/api/sse`): filtro por dispositivo, busca, pausar, limpar, copiar e **Cadastrar** para rastreador não
  cadastrado (abre `/settings/new` com o identificador preenchido). Backend: `ConnectionManager.updateLog` entrega
  logs também aos listeners globais, então o administrador vê os logs de todos os dispositivos (antes, só dos
  vinculados a ele), sem duplicar. Ver [frontend.md](frontend.md#logs-em-tempo-real-settingslogs).
- Administrador vê todos os dispositivos, os já criados e os futuros, inclusive os cadastrados por outros
  usuários. Antes via só os vinculados a ele. Front: `src/api/devices.ts` usa `?all=true` para administrador no
  mapa, em Dispositivos, nos Relatórios e na edição. Backend: o `/api/sse` do administrador usa o listener global
  (posições e status de todos, sem duplicar) e mantém os eventos do próprio usuário. Usuário comum não muda. Ver
  [sse.md](sse.md#administrador-todos-os-dispositivos).
- Front: troca da própria senha em **Conta** (pede a senha atual) e salvamento de nome e e-mail; antes o botão
  só fazia `console.log`. Os painéis sem função ("Preferências", "Localização", "Deletar conta") foram removidos.
- Front: na tela de **Usuários**, o administrador vincula e desvincula dispositivos de usuários comuns (vale na
  hora, inclusive no mapa ao vivo) e redefine a senha de outros usuários.
- Front: detalhes completos do dispositivo no mapa para o administrador (bateria, velocidade, direção, satélites,
  sinal GSM, horários do GPS/aparelho/servidor, identificação e demais atributos), no popup do marcador e ao
  clicar no ônibus da lista. Usuário comum e visitante continuam vendo o resumo.
- `docs/tk915.md`: comandos SMS do rastreador TKSTAR TK915 (manual oficial 2G/4G, gist da comunidade com comentários
  e comandos do fornecedor, separados por fonte),
  passo a passo para apontá-lo a este servidor (protocolo `watch`, porta 5093), resposta de posição, luzes,
  comandos pelo servidor e problemas comuns.
- Front: tela de usuários para o administrador (`/settings/users`): lista, cadastro (nome, e-mail, senha,
  administrador) e exclusão; item "Usuários" no menu só para administrador. O cadastro envia `deviceLimit: -1`
  (padrão do autocadastro), senão o usuário criado não poderia cadastrar dispositivos.
- Front: no relatório, "Análise de Instante" e o mapa do trajeto viraram cards separados, em largura total.
  No celular, o mapa ficava com altura 0 (`h-full` com os cards empilhados) e não aparecia.
- Exportação da imagem Docker: `setup/docker-export.sh` gera a imagem com as tags `<versão>` (padrão
  `<build.gradle>-<commit>[-dirty]`) e `latest` (sempre a última), exporta para `dist/docker/` com checksum e
  inclui o compose `docker/compose/traccar-sse-image.yaml` (roda a partir da imagem, atrás do Caddy).
  `Dockerfile.sse` grava versão e commit em labels. Ver [imagem-docker.md](imagem-docker.md).
- Caddy: `TLS_MODE` no `Caddyfile` e nos composes, com `acme` (domínio, padrão), `ip` (IP público sem domínio,
  certificado Let's Encrypt `shortlived` de ~6 dias) e `internal` (IP privado, CA própria do Caddy).
- Protocolo Watch (GPS dos ônibus, TCP 5093): porta publicada nos composes e no `Dockerfile.sse`;
  `protocols.enable=watch,osmand` nas configs de produção e dev; simulador `tools/watch-device.py`. Na Cloudflare
  o Watch vai direto ao IP do servidor (TCP não passa pelo túnel). Ver [cloudflare.md](cloudflare.md) e
  [osmand-security.md](osmand-security.md#protocolo-watch).
- Publicação via Cloudflare Tunnel: `docker/compose/traccar-sse-cloudflare.yaml` (produção, sem portas
  publicadas) e perfil `tunnel` no compose de dev. Front: `VITE_ALLOWED_HOSTS`. `docker/compose/.env` (token) no
  `.gitignore`. Ver [cloudflare.md](cloudflare.md).
- Modo desenvolvedor via Docker (`docker/compose/traccar-sse-dev.yaml`): front no Vite com hot reload, backend
  compilado do código atual com depurador JDWP na 5005, H2 de desenvolvimento e portas configuráveis
  (`TRACCAR_PORT`, `OSMAND_PORT`, `DEBUG_PORT`, `FRONT_PORT`). `Dockerfile.sse` ganhou o `ARG EXTRA_MODULES`
  (a imagem de produção não muda). Ver [desenvolvimento.md](desenvolvimento.md).
- Validação das requisições às rotas públicas sem login (`PublicAccessGuard`): só a origem do próprio front
  (ou `public.allowedOrigins`/`web.origin`) e apps com chave (`public.apiKeys`); sem origem = `403`; limite por
  IP de requisições (`public.rateLimit`, padrão 600/min) e de streams (`public.maxStreams`, padrão 50).
  Usuários logados não são afetados. Ver [public-access.md](public-access.md#validação-das-requisições).
- Front: parar de seguir um ônibus no mapa. Antes, depois de clicar num ônibus o mapa o seguia para sempre. Agora
  arrastar o mapa, tocar no ✕ do aviso "Seguindo NOME" ou clicar de novo no ônibus para de seguir.
- Front: animação da troca de ponto no mapa. O marcador desliza até a nova posição em 1,4 s (ease-out cúbico),
  com salto acima de 1 km e suporte a `prefers-reduced-motion`. Só no cliente: servidor e posições não mudam.
  Ver [suavizacao.md](suavizacao.md).
- Camada de acesso público configurável (`public.enable`, `public.features`, `public.attribute`,
  `public.cacheTtl`) com a anotação `@PublicFeature`. Ver [public-access.md](public-access.md).
- Endpoints sem login: `GET /api/public/devices`, `GET /api/public/positions` e `GET /api/public/stream` (SSE),
  restritos a dispositivos com `public=true` e com campos mínimos.
- `ConnectionManager.addGlobalListener`/`removeGlobalListener`.
- Testes `PublicAccessServiceTest`.
- Pasta `docs/`.
- `docs/osmand-security.md`: levantamento de segurança do protocolo OsmAnd.
- `docs/sse.md`: teste de carga (300 clientes SSE), prós e contras SSE vs WebSocket e recomendação.
- Deploy em produção: `docker/Dockerfile.sse` (front + backend + `jlink`), `docker/compose/traccar-sse.yaml`
  (nginx opcional via `--profile nginx`), `docker/compose/traccar-sse.xml`, template de nginx
  `docker/nginx/traccar.conf.template` (HTTPS, HTTP/2, SSE sem buffer, WebSocket) e `.dockerignore`. Ver
  [deploy.md](deploy.md).
- Deploy com Caddy e certificado automático (emissão e renovação): `docker/caddy/Caddyfile` e
  `docker/compose/traccar-sse-caddy.yaml`. Passa a ser o caminho recomendado em [deploy.md](deploy.md).

### Alterado
- `docs/desenvolvimento.md` reescrito só com o passo a passo para subir o Traccar básico
  (`setup/build-dist.sh linux-x64` e `dist/traccar-6.16.0-linux-x64/traccar.sh`); a seção do modo desenvolvedor
  via Docker saiu, porque o compose de dev já tinha sido removido.
- Front: botão **Entrar** removido do mapa (barra superior e rodapé da lista). O login é acessado só pelo link
  `/login`, que também é escrito no console do navegador ao abrir o app. As rotas e o login não mudaram.
- `docker/Dockerfile.sse` compila front e backend na arquitetura da máquina de build (`$BUILDPLATFORM`); só o
  `jlink` e a imagem final usam a arquitetura alvo. O build ARM num PC x86 não roda npm e Gradle sob emulação.
  `setup/docker-export.sh` exporta só a plataforma pedida (`docker save --platform`) e mostra a arquitetura da
  imagem. Ver [imagem-docker.md](imagem-docker.md#servidor-arm).
- **Rotas da fork movidas para `/api/v1`**, separadas da API original do Traccar: `/api/sse` → `/api/v1/sse`,
  `/api/public/*` → `/api/v1/public/*`, `/api/processing/timings` → `/api/v1/processing/timings`. As rotas antigas
  respondem 404 (sem alias). Recursos no pacote `org.traccar.api.resource.v1`; front e bloco SSE do nginx
  atualizados. Nenhum endpoint do upstream teve rota ou contrato alterado. Ver [api-v1.md](api-v1.md).
- Relatórios: `gasShip` passa a ser tratado como combustão (antes só `gasBus`; `gasShip` saía como elétrico).
- Front, Relatórios: análise de instante abre com as últimas 24 h (antes início = fim = agora, sem dados), faz uma
  só busca por mudança (antes duas) e mostra o erro do servidor; a chamada não usada a `/api/reports/route` saiu.
- Submódulo `traccar-web` agora aponta para `gps-tracker-front` (branch `main`). Ver [frontend.md](frontend.md).
- Front: login automático com credenciais embutidas removido. Route guard exige login em `/settings/**`. O mapa
  usa os endpoints públicos para visitantes. API configurável via `VITE_API_URL`, com proxy de dev.
- `setup/build-dist.sh` empacota `traccar-web/dist`, e as traduções viraram opcionais.
- Front responsivo: bottom sheet no mapa, abas inferiores em `/settings`, cards em Dispositivos, formulários em
  uma coluna, inputs de 16px no celular, `KeepAlive` no mapa, troca de sessão sem reload, rota inexistente
  redireciona para o mapa. O cadastro ganhou o visual do login. Ver
  [frontend.md](frontend.md#layout-responsivo).
- Front: item da lista de dispositivos redesenhado. Agora tem ícone do ônibus com indicador de status, selo
  Online/Offline, tempo relativo do último sinal ("há 5 min") e aviso "Sem posição" (item desabilitado quando
  não há o que centralizar no mapa).
- Front: `/register` só existe no primeiro acesso (servidor sem usuários, e o primeiro vira administrador) ou
  quando o administrador abre o cadastro (`registration` no servidor), como no traccar-web original. O link
  "Criar conta" segue a mesma regra.

### Corrigido
- Caddy: com `web.sameSiteCookie=None`, o cookie de sessão saía com `Secure` duplicado. O `Caddyfile` remove o
  `Secure` existente antes de acrescentar.
- CORS: o `CorsResponseFilter` liberava qualquer origem contida no texto de `web.origin` (`https://ceamazon.com`
  passava por `https://ceamazon.com.br`, com credenciais). Agora a comparação é exata.
- Front: no celular, com 7 abas (administrador), os nomes das abas da barra inferior ficavam cortados. Agora cada
  aba tem largura mínima, a barra rola na horizontal e centraliza a aba da página aberta.
- Front: erro de login (senha errada, campos vazios, usuário desativado, sem conexão) não aparecia: a página
  chamava um toast sem `<Toast />` montado. Agora a mensagem fica no formulário.
- Caddy: `ERR_SSL_PROTOCOL_ERROR` ao abrir `https://<IP>` com `TLS_MODE=ip`/`internal` no Docker. Sem SNI (que
  navegadores não enviam para IP), o Caddy escolhia o certificado pelo IP do container. Acrescentado
  `default_sni {$SERVER_NAME}` no `Caddyfile`.
- Front: no primeiro clique em um dispositivo (ou em qualquer mudança de zoom) o mapa voltava para o centro
  inicial. O `:center` era um array literal no template, recriado a cada renderização. Agora é a constante
  `INITIAL_CENTER`.
- Front: erro `Cannot read properties of null (reading 'parentNode')` ao trocar de rota, causado pela
  transição `out-in` adicionada junto com o `KeepAlive`. A transição foi removida.
- Front: o cadastro gravava categoria `bus`/`ship`, que os relatórios e a edição não reconhecem. As categorias
  agora ficam centralizadas em `src/data/categories.ts`.
- Front: o mapa mostrava todos os dispositivos como Offline até chegar uma posição ao vivo. Agora o status
  inicial vem do servidor, e a lista mostra o horário do último sinal.
- `ConcurrentModificationException` quando um listener (SSE) se removia durante o broadcast no `ConnectionManager`.
- Front: o handler do evento SSE `devices` quebrava por esperar um array.
- Ordem de imports de `SseResource` e `PositionSseListener` (checkstyle).

## 2026-10-29 — branch `chore/sync-upstream-traccar`
- Merge do `traccar/traccar` master (694 commits, até a 6.16.0).
- `SseFeature` passou para `ApiResourceConfig` após o refactor upstream do `WebServer`.

## 2025-12 — SSE inicial (`master`)
- `b0c8d47` `GET /api/sse` + `PositionSseListener`.
- `a45abb5`, `dd023ef` README da fork.
- `721326b` Registro do `SseFeature` no Jersey.
- `66f0976` Correção: o listener se removia no primeiro envio (`null` de sucesso tratado como falha).
