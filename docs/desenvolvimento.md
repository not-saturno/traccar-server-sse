# Desenvolvimento: subir o Traccar básico

Gera um pacote do servidor com Java embutido (pasta `dist/`) e roda localmente, com banco H2 e configuração mínima.

## Pré-requisitos

- JDK 21 com `jlink` no `PATH` (a versão do `jlink` precisa ser 21);
- `curl`, `tar`, `unzip`, `zip` e `sha256sum`;
- Node.js, para gerar o front (`traccar-web`).

## Passo a passo

1. Gere o front. Sem isso o pacote sai sem interface web, e o script avisa
   `Missing traccar-web/dist`:

   ```bash
   cd traccar-web && npm ci && npm run build && cd ..
   ```

2. Gere o pacote para Linux:

   ```bash
   setup/build-dist.sh linux-x64
   ```

   O script compila o servidor (`./gradlew assemble`), baixa o JDK para `setup/jdk-cache/` (só na primeira vez),
   monta o Java embutido com `jlink` e cria `dist/traccar-6.16.0-linux-x64/` e o `.tar.gz` ao lado. O número
   da versão vem de `Implementation-Version` no `build.gradle`.

3. Suba o servidor:

   ```bash
   ./dist/traccar-6.16.0-linux-x64/traccar.sh
   ```

   Ele fica em primeiro plano; `Ctrl+C` para.

4. Abra `http://localhost:8082/login`. Num banco novo, o primeiro acesso leva ao cadastro do administrador. O mapa
   não tem botão "Entrar": o login é só pelo link `/login`, que também aparece no console do navegador.

## Onde fica cada coisa

| Caminho (dentro de `dist/traccar-6.16.0-linux-x64/`) | Conteúdo |
|---|---|
| `conf/traccar.xml` | Configuração (cópia de `setup/traccar.xml`): só o banco H2; web na porta 8082 e todos os protocolos com as portas padrão |
| `data/database.mv.db` | Banco H2 (usuários, dispositivos, posições) |
| `logs/tracker-server.log` | Log do servidor |
| `web/` | Front gerado no passo 1 |

A configuração básica não liga o acesso público (`public.enable` é `false` por padrão): sem login, o mapa fica
vazio. Para mostrar os ônibus marcados como públicos, acrescente em `conf/traccar.xml`
`<entry key='public.enable'>true</entry>` e reinicie (ver [public-access.md](public-access.md)).

> **Atenção:** rodar `setup/build-dist.sh` de novo **apaga e recria** a pasta `dist/traccar-6.16.0-linux-x64/`,
> inclusive `data/` (o banco) e `conf/`. Para manter os dados, copie `data/` antes e devolva depois.

Para testar um rastreador sem aparelho, `tools/watch-device.py --id <identificador>` simula um TK915 (protocolo
`watch`, porta 5093); o dispositivo precisa estar cadastrado com o mesmo identificador.
