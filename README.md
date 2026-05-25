# Estudo CI/CD

## Descricao
Projeto para estudo de CI/CD utilizando as seguintes tecnologias:
- Docker Swarm: Configurado para orquestrar os serviços do docker
- Traefik: Configurado para rotear as requisições para os serviços do docker
- Gitlab: Configurado para hospededar o código fonte
- Jenkins: Configurado para rodar os pipelines de CI/CD
- Sonarqube: Configurado para analisar a qualidade do código (com Branch Plugin)
- PostgreSQL: Banco de dados compartilhado (SonarQube + GitLab)
- Portainer: Dashboard de gerenciamento do Swarm
- Servidor Ubuntu: Configurado para rodar a API feita em Laravel

## Pre-Requisitos
- Docker Engine
- Docker Compose
- openssl
- htpasswd

## Setup

### 1. Configurar /etc/hosts
Adicione as seguintes entradas ao seu `/etc/hosts`:
```
127.0.0.1   traefik.gubs.home
127.0.0.1   portainer.gubs.home
127.0.0.1   sonar.gubs.home
127.0.0.1   jenkins.gubs.home
127.0.0.1   gitlab.gubs.home
127.0.0.1   api.gubs.home
```

### 2. Docker Swarm
Inicialize o Docker Swarm:
```bash
docker swarm init
```

Crie a rede overlay compartilhada:
```bash
docker network create --driver overlay --attachable webproxy
```

### 3. Traefik — Certificado TLS
Para que o Traefik possa servir requisições HTTPS, é necessário criar um certificado autoassinado:
```bash
mkdir -p .docker/traefik/certs
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout .docker/traefik/certs/local.key \
  -out .docker/traefik/certs/local.crt \
  -subj "/CN=*.gubs.home"
```

Gere um par de usuário e senha para autenticação básica do Traefik Dashboard:
```bash
htpasswd -nb admin "secret" | sed -e 's/\$/\$\$/g'
```

### 4. Kernel — vm.max_map_count (obrigatório para SonarQube)
```bash
sudo sysctl -w vm.max_map_count=524288
# Para persistir:
echo "vm.max_map_count=524288" | sudo tee -a /etc/sysctl.conf
```

### 5. Build de Imagens Customizadas
```bash
# Laravel API (Ubuntu + PHP 8.4 + Nginx)
docker build -t laravel-api:local .docker/ubuntu/
```

## Deploy — Ordem dos Stacks

> **IMPORTANTE**: Respeite a ordem de deploy. Serviços dependentes devem subir após suas dependências.

```bash
# 1. Traefik (reverse proxy — sempre primeiro)
docker stack deploy -d -c .docker/traefik/docker-stack.yml traefik

# 2. PostgreSQL (dependência de SonarQube e GitLab)
docker stack deploy -d -c .docker/pgsql/docker-stack.yml pgsql

# 3. SonarQube
docker stack deploy -d -c .docker/sonarqube/docker-stack.yml sonarqube

# 4. Jenkins
docker stack deploy -d -c .docker/jenkins/docker-stack.yml jenkins

# 5. GitLab
docker stack deploy -d -c .docker/gitlab/docker-stack.yml gitlab

# 6. Portainer
docker stack deploy -d -c .docker/portainer/docker-stack.yml portainer

# 7. Laravel API
docker stack deploy -d -c .docker/ubuntu/docker-stack.yml laravel
```

## Verificação

```bash
# Listar stacks
docker stack ls

# Listar todos os serviços
docker service ls

# Logs de um serviço específico
docker service logs -f traefik_traefik
docker service logs -f sonarqube_sonarqube
docker service logs -f jenkins_jenkins

# Testar roteamento (ignorar certificado autoassinado)
curl -k https://traefik.gubs.home
curl -k https://sonar.gubs.home
curl -k https://jenkins.gubs.home
curl -k https://gitlab.gubs.home
curl -k https://portainer.gubs.home
curl -k https://api.gubs.home
```

## Acessos

| Serviço    | URL                              | Credenciais Padrão        |
|------------|----------------------------------|---------------------------|
| Traefik    | https://traefik.gubs.home        | admin / secret            |
| Portainer  | https://portainer.gubs.home      | Definir no primeiro acesso|
| SonarQube  | https://sonar.gubs.home          | admin / admin             |
| Jenkins    | https://jenkins.gubs.home        | Ver senha inicial (*)     |
| GitLab     | https://gitlab.gubs.home         | root / ver senha (**)     |
| Laravel    | https://api.gubs.home            | —                         |

(*) Senha inicial do Jenkins:
```bash
docker exec $(docker ps -q -f name=jenkins_jenkins) cat /var/jenkins_home/secrets/initialAdminPassword
```

(**) Senha inicial do GitLab:
```bash
docker exec $(docker ps -q -f name=gitlab_gitlab) grep 'Password:' /etc/gitlab/initial_root_password
```

## Remover Stacks
```bash
docker stack rm laravel portainer gitlab jenkins sonarqube pgsql traefik
```
