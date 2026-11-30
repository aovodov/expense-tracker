FROM jenkins/jenkins:2.580.3-lts-jdk21

ARG TESTOPS_PLUGIN_VERSION=4.2.1

USER root
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl git python3 python3-venv \
    && rm -rf /var/lib/apt/lists/* \
    && git clone --depth=1 --no-single-branch --no-tags --branch main \
        https://github.com/aovodov/expense-tracker.git /opt/jenkins-demo/project \
    && chown -R jenkins:jenkins /opt/jenkins-demo/project \
    && python3 -m venv /opt/jenkins-demo/venv \
    && /opt/jenkins-demo/venv/bin/pip install --no-cache-dir pytest==9.2.0 allure-pytest==2.16.2 \
    && curl -fsSL "https://dl.qatools.ru/repository/public/qatools-jenkins-plugin/qatools-jenkins-plugin-${TESTOPS_PLUGIN_VERSION}.hpi" \
        -o /opt/jenkins-demo/testops-jenkins.hpi

USER jenkins
COPY plugins.txt /tmp/demo-plugins.txt
RUN jenkins-plugin-cli --plugin-file /tmp/demo-plugins.txt \
    && cp /opt/jenkins-demo/testops-jenkins.hpi /usr/share/jenkins/ref/plugins/
COPY jenkins.yaml bootstrap.py /opt/jenkins-demo/
ENV CASC_JENKINS_CONFIG=/opt/jenkins-demo/jenkins.yaml \
    JAVA_OPTS=-Djenkins.install.RunSetupWizard=false
ENTRYPOINT ["/usr/bin/tini", "-g", "--", "python3", "/opt/jenkins-demo/bootstrap.py"]
