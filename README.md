# uptime-site-docker

Projeto simples para subir uma instância do **Uptime Kuma** usando **Docker Compose**.

Este repositório faz parte de uma vitrine DevOps no GitHub, com foco em monitoramento de sites, APIs e serviços usando containers.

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

## Tecnologias utilizadas

- Docker
- Docker Compose
- Uptime Kuma

## Estrutura do projeto

```text
uptime-site-docker/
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

## Como executar

1. Clone este repositório.
2. Acesse a pasta do projeto.
3. Suba o container em segundo plano:

```bash
docker compose up -d
```

4. Acesse o painel no navegador:

```text
http://localhost:3001
```

Na primeira execução, o Uptime Kuma solicitará a criação da conta administrativa inicial diretamente pela interface web.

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

## Compatibilidade

Este projeto foi pensado para funcionar bem em dois cenários comuns:

- **Windows com Docker Desktop**: ideal para estudos, laboratório local e demonstrações
- **Linux/VPS com Docker Compose**: ideal para subir uma instância simples de monitoramento em servidor

No Windows, os comandos podem ser executados no PowerShell ou terminal integrado do VS Code.  
No Linux, os mesmos comandos funcionam normalmente em shell compatível com Docker Compose.

## Atualização da imagem

O projeto utiliza uma **tag fixa** da imagem para melhorar previsibilidade e reprodutibilidade:

```yaml
louislam/uptime-kuma:2.3.2
```

Quando quiser atualizar:

1. revise no repositório oficial do Docker Hub qual é a versão estável atual
2. altere a tag no `docker-compose.yml`
3. execute:

```bash
docker compose pull
docker compose up -d
```

Observação: a imagem oficial do Uptime Kuma desencoraja o uso da tag `latest`.

## Possíveis evoluções futuras

Este MVP foi mantido propositalmente simples. Como próximos passos, o projeto pode evoluir com:

- uso de `.env` para parametrizar porta e outras configurações
- integração com reverse proxy como Nginx, Traefik ou Caddy
- exposição com HTTPS e domínio próprio
- rotina de backup e restauração do diretório `data/`
- monitoramento do próprio host/servidor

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
