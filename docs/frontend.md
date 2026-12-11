# Frontend: `traccar-web` (gps-tracker-front)

O submódulo `traccar-web` aponta para
[not-saturno/gps-tracker-front](https://github.com/not-saturno/gps-tracker-front) (branch `main`), não mais para
o `traccar/traccar-web` upstream. Stack: Vue 3, Vite, PrimeVue, Leaflet e Pinia.

```ini
# .gitmodules
[submodule "traccar-web"]
	path = traccar-web
	url = ../gps-tracker-front.git   # relativo ao origin: SSH local, HTTPS na CI
	branch = main
```

Clonar com o submódulo:

```bash
git clone --recurse-submodules git@github.com:not-saturno/traccar-server-sse.git
# ou, num clone existente:
git submodule update --init --remote traccar-web
```

## Acesso

| Rota | Sem login | Logado |
|---|---|---|
| `/` (mapa + lista de ônibus) | Só dispositivos públicos, via `/api/v1/public/*` | Dispositivos da conta, via `/api/devices` + `/api/v1/sse`. Administrador: todos (ver abaixo) |
| `/login` | Sim (vai para `/register` se o servidor não tem usuários) | Redireciona para `/` |
| `/register` | Só no primeiro acesso ou com cadastro aberto (ver abaixo) | Idem |
| `/settings/**` (relatórios, novo, dispositivos, editar, conta) | Redireciona para `/login?redirect=...` | Sim |
| `/settings/users` (usuários) | Redireciona para `/login` | **Só administrador**: cadastrar, excluir, vincular dispositivos a usuários comuns e redefinir senhas. Os demais voltam para `/settings/reports` |
| `/settings/emission-factors` (fatores) | Redireciona para `/login` | **Só administrador**: histórico dos parâmetros do cálculo de emissões e custos (ver [emissoes.md](emissoes.md)) |
| `/settings/logs` (logs) | Redireciona para `/login` | Mensagens brutas dos rastreadores em tempo real (ver [abaixo](#logs-em-tempo-real-settingslogs)) |
| `/settings/account` (conta) | Redireciona para `/login` | Nome, e-mail e troca da própria senha (pede a senha atual) |

- Sem botão **Entrar** no mapa: o login é acessado só pelo link `/login`, passado a quem precisa. O link também
  aparece no console do navegador (F12) ao abrir o app (`src/main.ts`). O visitante só vê o mapa e a lista. O
  usuário logado vê **RELATÓRIOS**, **CONFIGURAR**, **CONTA** e **SAIR** (no celular, configurações e sair na barra
  superior). Isso só esconde o caminho: a proteção continua sendo login e senha no servidor.
- A sessão é o cookie `JSESSIONID` do Traccar (`POST /api/session`). O store `src/stores/session.ts` restaura a
  sessão uma vez por carregamento (`GET /api/session`).
- Um `401` em rota protegida limpa a sessão e manda para o login.
- Erro de login aparece no próprio formulário, com os campos em vermelho: campos vazios, "E-mail ou senha
  incorretos" (`401`), usuário desativado ou conta expirada (`400` com o texto da exceção do Traccar) e sem conexão.
  Antes o login chamava um toast, mas a página não monta `<Toast />`, e nada aparecia.
- O backend continua sendo a barreira real: o guard do front só melhora a UX.

### Administrador vê todos os dispositivos

No Traccar, `GET /api/devices` só devolve os dispositivos vinculados ao usuário, mesmo para administrador (quem
cria um dispositivo é vinculado a ele). Por isso o administrador não via os ônibus cadastrados por outros usuários.
Agora:

- o front usa `src/api/devices.ts`: para administrador, `GET /devices?all=true` no mapa, em Dispositivos, nos
  Relatórios e na edição (`/settings/<uniqueId>`, que procura na lista completa, porque a busca por `uniqueId` da
  API ignora o `all`);
- o `/api/v1/sse` do administrador recebe posições e status de todos os dispositivos, inclusive dos criados depois
  que ele abriu o mapa (ver [sse.md](sse.md#administrador-todos-os-dispositivos)).

Usuário comum continua vendo só os dispositivos vinculados. Para dar acesso a um ônibus, vincule em **Usuários**.

### Cadastro (`/register`)

Segue o traccar-web original e usa `GET /api/server` (store `src/stores/server.ts`):

| Estado do servidor | `/register` | Link "Criar conta" no login |
|---|---|---|
| `newServer: true` (nenhum usuário) | Liberado. `/login` redireciona para cá, com o texto "Configuração inicial": o primeiro usuário vira **administrador** | Oculto (não há com quem logar) |
| Já tem usuário e `registration: false` | Redireciona para `/login` | Oculto |
| Já tem usuário e `registration: true` (aberto pelo administrador) | Liberado | Visível |

- A regra que vale de verdade é a do backend. Com o cadastro fechado, `POST /api/users` responde `400` com
  `Registration disabled`. O front mostra "Cadastro desabilitado" e volta para o login.
- Depois do cadastro inicial o front recarrega `/api/server`, então `/register` fica bloqueado na hora, sem
  precisar recarregar a página.
- Para abrir ou fechar o cadastro, altere `registration` do servidor (`PUT /api/server`, como administrador).

### Layout responsivo

Ponto de quebra: `md` (768px).

| Tela | Celular | Desktop |
|---|---|---|
| Mapa (`/`) | Mapa em tela cheia. A lista abre como bottom sheet (60% da altura) pelo botão **Ônibus (n)** ou pelo menu, e fecha no X ou ao tocar no mapa. Configurações e sair (logado) ficam na barra superior | Painel lateral com a lista e atalhos |
| `/settings/*` | Barra superior (voltar ao mapa + seção atual) e abas fixas embaixo: Relatórios, Novo, Dispositivos, Logs, Conta (administrador: também Usuários e Fatores); com muitos itens a barra rola na horizontal (largura mínima por item) e centraliza o item da página aberta | Menu lateral (`w-64`) |
| Dispositivos | Cards com editar/excluir | Tabela paginada |
| Formulários | Uma coluna, botões em largura total e empilhados | Duas colunas onde couber |

Ajustes gerais:
- Inputs com 16px no celular, para o iOS não dar zoom ao focar (`src/style.css`).
- `touch-action: manipulation`: o toque responde sem esperar o duplo toque.
- Alturas em `dvh`, que respeitam as barras do navegador mobile, e `safe-area-inset-bottom` (iPhone).
- O mapa fica em cache (`KeepAlive` em `App.vue`). Voltar das configurações não recria o mapa nem reconecta o stream.
- Login e logout trocam a fonte de dados do mapa (conta ↔ pública) sem recarregar a página.
- Sem transição animada entre rotas: `<Transition mode="out-in">` junto com `KeepAlive` e os redirecionamentos
  do guard gerava `Cannot read properties of null (reading 'parentNode')` ao trocar de rota.
- Rota inexistente redireciona para o mapa.

### Status online no mapa (`src/pages/index.vue`)

| Momento | Regra |
|---|---|
| Carregamento | Online se o servidor informa `status: online` **e** o `lastUpdate` tem até 2 min. Senão, Offline com "último sinal hh:mm" |
| Despejo inicial do stream | Só posiciona o marcador e não altera o status |
| Posição ao vivo | Online, com último sinal = agora |
| Evento `devices` com status ≠ `online` | Offline na hora (o rastreador desconectou ou estourou o `status.timeout` do servidor) |
| Sem posição há mais de 2 min | Offline (checagem a cada 10s) |

Na lista, cada item mostra o selo Online/Offline e o tempo desde o último sinal ("agora", "há 5 min",
"há 2 h" ou a data). O tempo é atualizado a cada 10s. Dispositivo sem posição aparece como "Sem posição" e não é
clicável.

### Detalhes do dispositivo (administrador)

Logado como **administrador**, o popup do ônibus no mapa mostra os dados completos (componente
`traccar-web/src/components/DeviceDetails.vue`). Clicar no ônibus da lista também abre esse popup, depois que o mapa
termina de centralizar.

| Grupo | Dados |
|---|---|
| Posição | Velocidade (km/h), direção (graus e ponto cardeal), origem (GPS ou sem GPS), coordenadas, altitude, precisão, satélites, em movimento, distância total, endereço |
| Aparelho | Bateria (%), sinal GSM, ignição, alarme, passos (só se maior que zero) |
| Horários | Hora do GPS, hora do aparelho, recebida pelo servidor, último contato (com "há N min") |
| Identificação | Identificador, status no servidor, protocolo, categoria, modelo, telefone, contato |
| Outros dados | Qualquer outro atributo que o protocolo enviar |

Só aparece o que o rastreador envia. Com o TK915 (protocolo `watch`) vêm bateria, sinal GSM, satélites,
velocidade, direção, altitude e GPS válido; o Traccar acrescenta os horários, a distância e o movimento. Os dados
vêm do stream autenticado (`/api/v1/sse`) e de `GET /api/devices`. **Usuário comum e visitante** continuam vendo só o
resumo (nome e horário do último sinal), e o stream público não envia esses dados.

### Logs em tempo real (`/settings/logs`)

Tela **Logs** do menu de configurações (`traccar-web/src/pages/settings/logs.vue`). Mostra cada mensagem que um
rastreador manda ao servidor, como chegou (texto do protocolo ou hexadecimal), útil para conferir se um aparelho
novo está falando com o servidor, com qual identificador e o que o servidor entendeu da mensagem.

- Fonte: eventos `logs`, `positions` e `devices` do `/api/v1/sse` (a tela abre a própria conexão e fecha ao sair). Não
  há endpoint REST: só aparece o que chegar com a tela aberta, e nada fica salvo.
- Alcance: usuário comum vê os logs dos dispositivos vinculados a ele; administrador, os de **todos** (ver
  [sse.md](sse.md#administrador-todos-os-dispositivos)).
- Lista: uma linha por mensagem, nas cores das outras telas. A mais recente entra embaixo e a lista sobe, como num
  terminal, sem imitar um. Cada linha: hora, nome do dispositivo, identificador, protocolo, tipo da mensagem, IP e,
  à direita, as coordenadas da posição gerada (quando houver); a mensagem bruta embaixo. A linha nova pisca em
  verde-claro (desligado com `prefers-reduced-motion`). Clicar numa linha abre os detalhes num diálogo.
- Posição na linha: enquanto a posição da mensagem não chega, aparece "aguardando posição…"; quando chega, as
  coordenadas e quanto ela demorou depois da mensagem, medido no relógio do navegador entre a chegada do log e a da
  posição. Com o buffer adaptativo, a posição ao vivo sai junto ou até antes do log e a linha mostra "na hora";
  posição histórica ou fora de ordem mostra o tempo do buffer ("+3 s"). Depois de 15 s sem posição, "sem posição"
  (mensagem que não gera posição, posição filtrada, posição mais antiga que a última do aparelho, que é gravada mas
  não vai ao mapa, ou mensagem anterior à tela). O diálogo de detalhes mostra o mesmo tempo em "Posição chegou".
- **Desempenho** (botão, só administrador): painel com o tempo de cada etapa do processamento de posições no
  servidor (`GET /api/v1/processing/timings`, ver [processamento.md](processamento.md)), atualizado a cada 5 s, com
  média recente, p95, máximo, número de execuções, uma barra por etapa e **Zerar**. Mostra a etapa mais lenta e,
  quando é o buffer de reordenação, explica a opção `server.buffering.threshold`. Componente
  `traccar-web/src/components/ProcessingTimings.vue`.
- **Seguir** (botão com cadeado, ligado por padrão, verde quando ligado): mantém a lista cravada na última
  mensagem. Rolar para cima desliga sozinho, para você ler sem a lista pular; aparece então o botão "N NOVAS" (ou
  "IR PARA A ÚLTIMA"), que volta ao fim e religa. Rolar de volta até o fim também religa.
- **Máximo de linhas**: seletor com 100, 250, 500, 1.000 (padrão), 2.000 ou 5.000, salvo no navegador
  (`localStorage` `logs.maxLines`). Acima do limite, as linhas mais antigas saem; diminuir o limite corta na hora.
  O cabeçalho da lista mostra "N de M linhas".
- Detalhes (`traccar-web/src/components/LogDetails.vue`), no mesmo formato do popup do administrador no mapa:
  - **Mensagem**: a mensagem bruta (com copiar), hora em que o servidor a leu (com milissegundos), protocolo, tipo
    (no `watch`: `LK` heartbeat, `UD` posição, `AL` alarme etc.), IP de origem, identificador, formato (texto ou
    hexadecimal) e tamanho em bytes;
  - abaixo, o **`DeviceDetails`** do dispositivo (Posição, Aparelho, Horários, Identificação, Outros dados) com a
    **posição gerada por aquela mensagem**, não a última do dispositivo. Mensagem que não gerou posição mostra o
    aviso. Aqui os detalhes aparecem para qualquer usuário logado, porque ele só recebe logs dos próprios
    dispositivos.
- Associação mensagem → posição: a ordem de chegada não serve, porque a posição pode sair antes do log (ao vivo,
  buffer adaptativo) ou segundos depois (retida no buffer). O `LogRecord` desta fork traz `time` (quando o servidor
  leu a mensagem), e a posição decodificada dela recebe `serverTime` logo em seguida, na mesma leitura (medido: 0 a
  2 ms, até ~20 ms na primeira mensagem da conexão). A tela liga cada posição à última mensagem do dispositivo com
  `time <= serverTime` até 100 ms antes. Posição que chega antes do log espera por ele até 5 s. A janela fica bem
  abaixo do intervalo entre mensagens, senão a posição de uma mensagem cairia na anterior. Mensagem com várias
  posições fica com a primeira.
- Rastreador **não cadastrado** aparece com o selo "NÃO CADASTRADO" e o botão
  **Cadastrar**, que abre `/settings/new` com o identificador preenchido (`?uniqueId=`). Só aparece se o servidor
  tiver `web.showUnknownDevices=true`, e o Traccar envia só a primeira mensagem dessa conexão.
- Filtro por dispositivo (todos, não cadastrados ou um específico) e busca no conteúdo, identificador, IP ou nome.
- **Pausar** congela a lista e acumula o que chegar (o botão mostra quantos, até o máximo de linhas); **Continuar**
  junta tudo. **Limpar** apaga a lista.
- O indicador mostra "Ao vivo", "Reconectando" ou "Pausado". O `EventSource` reconecta sozinho, mas o que chegar
  no intervalo se perde.

### Seguir um ônibus

Clicar num ônibus da lista centraliza o mapa nele e passa a **segui-lo**: cada posição nova recentraliza o
mapa. Um aviso "Seguindo NOME ✕" aparece no topo. Para parar de seguir:
- **arraste o mapa** (o gesto indica que você quer olhar outro lugar);
- toque no **✕** do aviso;
- ou clique de novo no mesmo ônibus da lista.

### Animação da troca de ponto

A cada posição ao vivo, o marcador desliza da posição atual até a nova em 1,4 s (ease-out cúbico), em linha
reta. O ônibus anda livre no mapa, sem trajeto. O primeiro lote do stream posiciona direto, distâncias acima de
1 km saltam, e `prefers-reduced-motion` desliga a animação. Código em `traccar-web/src/utils/markerAnimator.ts`.
Detalhes em [suavizacao.md](suavizacao.md#implementação-nesta-fork-traccar-server-sse).

As posições chegam ao front cerca de **3 s** depois de o rastreador enviar. É o `server.buffering.threshold`
padrão do Traccar (3000 ms), que segura cada posição para reordenar as que chegam fora de ordem. Com `0` o atraso
some, mas posições fora de ordem deixam de ser corrigidas.

### Categorias de dispositivo

Definidas em `src/data/categories.ts` e usadas pelo cadastro, pela edição e pelos relatórios:
`electricBus` (padrão), `gasBus`, `electricShip` e `gasShip`. Quem decide se a categoria é a combustão ou elétrica
nos relatórios é o servidor (`emissions.combustionCategories`, padrão `gasBus,gasShip`; ver
[emissoes.md](emissoes.md)). Um valor antigo (ex.: `bus`, `ship`) aparece na edição como "Outra (valor)", em vez de
campo vazio.

### Relatórios (`/settings/reports`)

A tela não baixa posições nem calcula nada: chama o BFF `/api/v1/reports/emissions/*` (cliente em
`src/api/emissions.ts`) e só desenha. Antes, o comparativo anual baixava **todas as posições do ano de cada
dispositivo** (`GET /api/positions`), e a visão individual baixava posições, rota e resumo, para calcular no
navegador com constantes fixas no código.

| Parte da tela | Endpoint |
|---|---|
| Comparativo de frota (anual) | `GET /api/v1/reports/emissions/fleet` |
| Cards, análise histórica mensal e **Memorial de Cálculo** | `GET /api/v1/reports/emissions/monthly` |
| Análise de instante (barras por hora) e trajeto no mapa | `GET /api/v1/reports/emissions/instant` |

- O fuso do navegador vai no parâmetro `timezone`, então meses e horas batem com o que o usuário vê.
- **Memorial de Cálculo** (novo): tabela com o valor de cada parâmetro no período, a vigência e a origem (valor do
  histórico com a fonte, ou padrão do memorial UFPA).
- Análise de instante: o intervalo padrão passou a ser as últimas 24 h (antes, início = fim = agora, sem dados) e
  a tela faz uma busca por mudança (antes, dois `watch` disparavam a mesma busca duas vezes). Erro do servidor
  (intervalo maior que `emissions.instantMaxDays`, fim antes do início) aparece em um aviso.
- Exportação CSV/Excel: colunas `periodo, km, consumo, custo, emissao, custoDiesel, custoEletrico, emissaoDiesel,
  emissaoEletrica` (emissões em tCO2e).

### Fatores de emissão (`/settings/emission-factors`)

Tela do administrador para o histórico dos parâmetros (ver [emissoes.md](emissoes.md)): cadastrar um valor por
ano, mês ou dia, opcionalmente só para uma categoria, com a fonte; editar e excluir. Seções, de cima para baixo:

- **Como funciona** (botão no topo; aberta por padrão, a escolha fica salva em `localStorage` `factors.helpOpen`):
  as cinco regras de vigência com exemplos. O valor continua depois do período. O período mais específico ganha. O
  valor de categoria ganha do de "todas" e continua valendo para ela mesmo depois de um valor novo de "todas". Antes
  do primeiro registro vale o padrão. A mudança vale na hora, inclusive para o passado.
- **Formulário** (Novo valor, Editar ou **Incluir** na linha do tempo de um parâmetro, que já vem com o parâmetro
  escolhido):
  - dica abaixo de cada campo;
  - ao escolher o parâmetro, um quadro com o que ele é, onde achar o valor, onde entra no relatório e o padrão
    (`src/data/emissionHelp.ts`);
  - aviso quando o valor fica mais de 5 vezes acima ou abaixo do padrão (provável erro de unidade ou vírgula);
  - aviso de conflito com um registro do mesmo parâmetro, período e categoria, com link para editá-lo (o botão
    salvar fica desabilitado);
  - **prévia "Onde este valor vai valer"**: as datas exatas em que o valor será usado, o que valia antes, o que
    volta a valer depois e as categorias com valor próprio que não usam o valor de "todas" (ou só usam em parte).
- **Ver valores para / Em vigor no dia**: escolha da categoria e da data das duas seções seguintes.
- **Em vigor**: o valor de cada parâmetro naquele dia e naquela categoria, com origem (registro e fonte, ou
  padrão).
- **Linha do tempo**: por parâmetro, os intervalos e o valor usado em cada um, já com as regras aplicadas (um mês
  dentro de um ano aparece como trecho próprio), mais recente em cima.
- **Registros cadastrados** (todas as categorias, com editar e excluir) e **valores padrão**.

As regras de vigência rodam no navegador (`src/utils/emissionFactors.ts`) para a linha do tempo e a prévia, iguais
às do servidor (`EmissionFactorResolver`). Conferido em 2026-11-18: 432 combinações de data, categoria e
parâmetro comparadas com `GET /api/v1/emission-factors/effective`, nenhuma diferença. Se as regras mudarem no
servidor, mude também esse arquivo. O cálculo dos relatórios continua só no servidor.

### Removido: login automático com credenciais embutidas

Antes, `src/api/auth.ts` fazia login automático com e-mail e senha fixos no código, que iam para o bundle JS
público. Isso foi removido. **A senha dessa conta deve ser trocada**, porque continua no histórico do git e em
qualquer build já publicado.

## Configuração (`.env.local`)

Veja `traccar-web/.env.example`.

| Variável | Padrão | Uso |
|---|---|---|
| `VITE_API_URL` | `/api` | Base da API. Use uma URL absoluta só se o front ficar em outro domínio, e então configure `web.origin` no servidor |
| `VITE_PROXY_TARGET` | `http://localhost:8082` | Traccar usado pelo proxy do `npm run dev` |

## Rodando localmente

Pacote pronto (servidor + front, sem hot reload): ver [desenvolvimento.md](desenvolvimento.md). Com hot reload no
front:

```bash
# 1. servidor (na raiz deste repo). O debug.xml já tem public.enable=true e web.path=./traccar-web/dist
./gradlew assemble
java -jar target/tracker-server.jar debug.xml

# 2. front com hot reload (proxy /api -> localhost:8082)
cd traccar-web
npm ci
npm run dev        # http://localhost:5173
```

## Build e empacotamento

`npm run build` gera `traccar-web/dist`. O Traccar serve o front a partir de `web.path` (`./web`) e já faz o
fallback de SPA (rotas sem extensão com `Accept: text/html` retornam `index.html`). Então o history mode do
vue-router funciona sem configuração extra.

`setup/build-dist.sh` copia `traccar-web/dist` para `web/` no pacote.

> As traduções de notificação (`templates/translations`) vinham do `traccar-web` upstream e não existem no novo
> front. Sem elas, os textos de notificação (e-mail/SMS) ficam sem os rótulos traduzidos. Se as notificações forem
> usadas, copie `src/resources/l10n` do `traccar/traccar-web` para `templates/translations`.

## Documentação do próprio front

O repositório do front tem a documentação de desenvolvimento em `traccar-web/docs/`:

- `desenvolvimento.md`: estrutura, rotas, sessão, API, mapa, relatórios, convenções e armadilhas;
- `configuracao.md`: variáveis de ambiente, configuração do servidor e constantes do código;
- `dependencias.md`: dependências, política de licenças (PrimeVue fixado na 4.x, MIT) e restrições de versão.

## Pendências conhecidas do front

- Pendências estão em `traccar-web/docs/desenvolvimento.md`.
