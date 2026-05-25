# Jenkins

## Build da Imagem

```bash
docker build -t jenkins-custom:local .
```

## Deploy

```bash
docker stack deploy -d -c docker-stack.yml jenkins
```

## Plugins Pré-Instalados

| Plugin | Descrição |
|--------|-----------|
| workflow-aggregator | Pipeline (Jenkinsfile) |
| git | Integração com Git |
| pipeline-stage-view | Visualização de stages |
| docker-workflow | Build com Docker dentro do pipeline |
| blueocean | Interface moderna |
| credentials-binding | Gerenciamento de credenciais |
| ssh-agent | Autenticação SSH |
| sonar | Integração com SonarQube |
| gitlab-plugin | Integração com GitLab |
| locale | Configuração de idioma |
| antisamy-markup-formatter | Formatação segura de HTML |

## Adicionar Novos Plugins

Edite o `Dockerfile` e adicione o nome do plugin na lista do `jenkins-plugin-cli`:

```dockerfile
RUN jenkins-plugin-cli --plugins \
    workflow-aggregator \
    novo-plugin-aqui
```

Depois rebuilde a imagem:

```bash
docker stack rm jenkins
docker build -t jenkins-custom:local .
docker stack deploy -d -c docker-stack.yml jenkins
```

## Acesso

- **URL**: https://jenkins.gubs.home
- **Senha inicial**: O setup wizard é desabilitado no Dockerfile.
  Para definir um admin, acesse **Manage Jenkins > Security > Users**.
