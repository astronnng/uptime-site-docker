[![Validate Project](https://github.com/astronnng/uptime-site-docker/actions/workflows/ci.yml/badge.svg)](https://github.com/astronnng/uptime-site-docker/actions/workflows/ci.yml)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Compose-1D63ED?logo=docker&logoColor=white)
![Uptime Kuma](https://img.shields.io/badge/Uptime%20Kuma-5CDD8B)

# uptime-site-docker

Projeto simples para subir uma instância do **Uptime Kuma** usando **Docker Compose**.

Este repositório faz parte da minha vitrine DevOps no GitHub, com foco em monitoramento de sites, APIs e serviços usando containers.

## Status do projeto

- Container validado localmente com execução bem-sucedida
- Persistência de dados ativa via bind mount em `./data`
- Validação automatizada com GitHub Actions para `push` e `pull request`
- Estrutura enxuta, pensada para estudo, laboratório e portfólio

## Sobre o projeto

O **Uptime Kuma** é uma ferramenta open source de monitoramento de disponibilidade.

Com este projeto, é possível monitorar:

- Sites
- APIs
- Serviços HTTP/HTTPS
- Portas TCP
- Ping
- DNS
- Certificados SSL

## O que este projeto demonstra

- Uso de Docker Compose para empacotar um serviço de monitoramento
- Persistência local de dados com bind mount
- Parametrização simples com variáveis de ambiente
- Boas práticas básicas de versionamento para dados e arquivos locais
- Validação contínua do projeto com GitHub Actions

## Tecnologias utilizadas

- Docker
- Docker Compose
- Uptime Kuma
- GitHub Actions

## Estrutura do projeto

```text
uptime-site-docker/
├── .github/
│   └── workflows/
│       └── ci.yml
├── .env.example
├── docker-compose.yml
├── README.md
└── data/
```

## Pré-requisitos

Antes de começar, você precisa ter instalado:

- Docker
- Docker Compose

Para validar a instalação, execute:

```bash
docker --version
docker compose version
```

## Configuração opcional

O projeto funciona sem configuração extra, mas você pode personalizar valores locais criando um arquivo `.env` com base no exemplo:

No Linux/macOS:

```bash
cp .env.example .env
```

No PowerShell:

```powershell
Copy-Item .env.example .env
```

Variáveis disponíveis:

- `UPTIME_KUMA_CONTAINER_NAME`: nome do container
- `UPTIME_KUMA_PORT`: porta publicada localmente

Exemplo:

```env
UPTIME_KUMA_CONTAINER_NAME=uptime-kuma
UPTIME_KUMA_PORT=3001
```

Se nenhum valor for definido, o projeto usa os defaults `uptime-kuma` e `3001`.

## Como executar

1. Clone este repositório.
2. Acesse a pasta do projeto.
3. Opcionalmente crie seu `.env` a partir do `.env.example`.
4. Suba o container em segundo plano:

```bash
docker compose up -d
```

5. Acesse o painel no navegador:

```text
http://localhost:3001
```

Na primeira execução, o Uptime Kuma solicitará a criação da conta administrativa inicial diretamente pela interface web.

## Como validar que está funcionando

Use estes comandos para confirmar que o serviço subiu corretamente:

```bash
docker compose ps
docker compose logs -f
```

Você também pode validar a configuração do Compose antes de subir o projeto:

```bash
docker compose config
```

## Como parar o projeto

Para parar os containers sem remover nada:

```bash
docker compose stop
```

Para parar e remover o container, preservando os dados salvos em `./data`:

```bash
docker compose down
```

## Persistência dos dados

Os dados do Uptime Kuma ficam armazenados no diretório local `./data`, mapeado para `/app/data` dentro do container.

Isso permite:

- manter a configuração entre reinicializações
- preservar monitores e notificações
- facilitar inspeção e backup do ambiente

Arquivos reais gerados pela aplicação não devem ser versionados no Git. Por isso, o repositório mantém apenas o `data/.gitkeep`.

## Atualização segura da imagem

O projeto utiliza uma **tag fixa** da imagem para melhorar previsibilidade e reprodutibilidade:

```yaml
louislam/uptime-kuma:2.3.2
```

Quando quiser atualizar:

1. revise no Docker Hub qual é a versão estável atual
2. altere a tag no `docker-compose.yml`
3. valide a configuração
4. baixe a nova imagem e recrie o container

```bash
docker compose config
docker compose pull
docker compose up -d
```

Observação: a imagem oficial do Uptime Kuma desencoraja o uso da tag `latest`.

## Compatibilidade

Este projeto foi pensado para funcionar bem em dois cenários comuns:

- **Windows com Docker Desktop**: ideal para estudos, laboratório local e demonstrações
- **Linux/VPS com Docker Compose**: ideal para subir uma instância simples de monitoramento em servidor

No Windows, os comandos podem ser executados no PowerShell ou terminal integrado do VS Code.  
No Linux, os mesmos comandos funcionam normalmente em shell compatível com Docker Compose.

## Troubleshooting

Se o painel não abrir em `http://localhost:3001`:

- verifique se o container está em execução com `docker compose ps`
- confira os logs com `docker compose logs -f`
- valide se a porta `3001` não está ocupada por outro serviço
- se necessário, altere `UPTIME_KUMA_PORT` no arquivo `.env`

Se o Docker Compose acusar erro de configuração:

- execute `docker compose config`
- confirme se o arquivo `.env` não contém valores inválidos
- compare sua configuração com o `.env.example`

## Possíveis evoluções futuras

Este projeto foi mantido propositalmente simples. Como próximos passos, ele pode evoluir com:

- integração com reverse proxy como Nginx, Traefik ou Caddy
- exposição com HTTPS e domínio próprio
- rotina de backup e restauração do diretório `data/`
- monitoramento do próprio host/servidor
- testes e validações mais completas no pipeline

## Comandos úteis

```bash
docker compose ps
docker compose logs -f
docker compose restart
docker compose down
```

## Referências

- Docker Hub oficial do Uptime Kuma: <https://hub.docker.com/r/louislam/uptime-kuma>
- Projeto oficial: <https://github.com/louislam/uptime-kuma>
