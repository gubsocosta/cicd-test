# Estudo CI/CD

## Descricao
Projeto para estudo de CI/CD utilizando as seguintes tecnologias:
- Docker Swarm: Configurado para orquestrar os serviços do docker
- Traefik: Configurado para rotear as requisições para os serviços do docker
- Gitlab: Configurado para hospededar o código fonte
- Jenkins: Configurado para rodar os pipelines de CI/CD
- Sonarqube: Configurado para analisar a qualidade do código
- Servidor Ubuntu: Configurado para rodar a API feita em laravel

## Pre-Requisitos
- Docker Engine
- Docker Compose
- openssl
- htpasswd

## Setup

### Docker Swarm
Inicialize o Docker Swarm:
```bash
docker swarm init
```

Crie uma rede overlay compartilhada:
```bash
docker network create --driver overlay --attachable webproxy || true
```

### Traefik
Para que o Traefik possa servir requisições HTTPS, é necessário criar um certificado autoassinado. Execute o seguinte comando para gerar o certificado e a chave:

```bash
cd .docker/traefik
mkdir -p certs
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/local.key -out certs/local.crt \
  -subj "/CN=*.gubs.local"
```
Gere um par de usuário e senha para autenticação básica do Traefik:
```bash
htpasswd -nb admin "secret" | sed -e 's/\$/\$\$/g'
```
