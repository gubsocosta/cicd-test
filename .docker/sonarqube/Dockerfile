FROM sonarqube:26.4.0.121862-community

ARG BRANCH_PLUGIN_VERSION=26.4.0

# Download do SonarQube Community Branch Plugin
ADD --chown=sonarqube:sonarqube https://github.com/mc1arke/sonarqube-community-branch-plugin/releases/download/${BRANCH_PLUGIN_VERSION}/sonarqube-community-branch-plugin-${BRANCH_PLUGIN_VERSION}.jar /opt/sonarqube/extensions/plugins/

# Configuração do javaagent no sonar.properties
RUN echo "sonar.web.javaAdditionalOpts=-javaagent:/opt/sonarqube/extensions/plugins/sonarqube-community-branch-plugin-${BRANCH_PLUGIN_VERSION}.jar=web" >> /opt/sonarqube/conf/sonar.properties && \
    echo "sonar.ce.javaAdditionalOpts=-javaagent:/opt/sonarqube/extensions/plugins/sonarqube-community-branch-plugin-${BRANCH_PLUGIN_VERSION}.jar=ce" >> /opt/sonarqube/conf/sonar.properties
