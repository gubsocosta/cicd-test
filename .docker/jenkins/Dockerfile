FROM jenkins/jenkins:lts-jdk21

# Pular o setup wizard
ENV JAVA_OPTS="-Djenkins.install.runSetupWizard=false"

# Instalar plugins essenciais via CLI (nomes atualizados)
RUN jenkins-plugin-cli --plugins \
    workflow-aggregator \
    git \
    pipeline-stage-view \
    docker-workflow \
    blueocean \
    credentials-binding \
    ssh-agent \
    sonar \
    gitlab-plugin \
    locale \
    antisamy-markup-formatter
