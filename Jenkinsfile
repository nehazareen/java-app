pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        timestamps()
    }

    parameters {
        string(name: 'SONAR_HOST_URL', defaultValue: '', description: 'SonarQube server URL')
        string(name: 'HELM_CHART_DIR', defaultValue: 'helm/java-app', description: 'Path to the application Helm chart')
        string(name: 'HELM_RELEASE', defaultValue: 'java-app', description: 'Helm release name for the test environment')
        string(name: 'HELM_TEST_NAMESPACE', defaultValue: 'java-app-test', description: 'Kubernetes namespace for test deployment')
        string(name: 'IMAGE_REPOSITORY', defaultValue: '', description: 'Container image repository used by the Helm chart')
        string(name: 'UAT_URL', defaultValue: '', description: 'Base URL of the deployed application for acceptance testing')
        string(name: 'ARGOCD_SERVER', defaultValue: '', description: 'Argo CD API server address')
        string(name: 'ARGOCD_APP', defaultValue: 'java-app-production', description: 'Argo CD production application name')
    }

    stages {
        stage('Checkout source') {
            steps {
                checkout scm
            }
        }

        stage('Build with Maven') {
            steps {
                sh 'mvn -B -DskipTests compile'
            }
        }

        stage('Run unit tests (JUnit and Mockito)') {
            steps {
                sh 'mvn -B test'
            }
            post {
                always {
                    junit testResults: 'target/surefire-reports/*.xml', allowEmptyResults: true
                }
            }
        }

        stage('SonarQube analysis') {
            steps {
                withCredentials([string(credentialsId: 'sonarqube-token', variable: 'SONAR_TOKEN')]) {
                    sh '''
                        test -n "$SONAR_HOST_URL" || { echo "SONAR_HOST_URL must be configured" >&2; exit 1; }
                        mvn -B sonar:sonar -Dsonar.host.url="$SONAR_HOST_URL" -Dsonar.token="$SONAR_TOKEN"
                    '''
                }
            }
        }

        stage('Package application') {
            steps {
                sh 'mvn -B package -DskipTests'
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }

        stage('Deploy to test with Helm') {
            when {
                branch 'main'
            }
            steps {
                withCredentials([file(credentialsId: 'kubeconfig-test', variable: 'KUBECONFIG')]) {
                    sh '''
                        test -f "$HELM_CHART_DIR/Chart.yaml" || { echo "Helm chart not found: $HELM_CHART_DIR" >&2; exit 1; }
                        test -n "$IMAGE_REPOSITORY" || { echo "IMAGE_REPOSITORY must be configured" >&2; exit 1; }
                        helm upgrade --install "$HELM_RELEASE" "$HELM_CHART_DIR" \\
                          --namespace "$HELM_TEST_NAMESPACE" --create-namespace \\
                          --set image.repository="$IMAGE_REPOSITORY" \\
                          --set image.tag="$BUILD_NUMBER" \\
                          --wait --timeout 5m
                    '''
                }
            }
        }

        stage('Run user acceptance tests') {
            when {
                branch 'main'
            }
            steps {
                sh '''
                    test -n "$UAT_URL" || { echo "UAT_URL must be configured" >&2; exit 1; }
                    curl --fail --silent --show-error --retry 10 --retry-connrefused --retry-delay 5 "$UAT_URL/"
                '''
            }
        }

        stage('Promote to production with Argo CD') {
            when {
                branch 'main'
            }
            steps {
                withCredentials([string(credentialsId: 'argocd-token', variable: 'ARGOCD_AUTH_TOKEN')]) {
                    sh '''
                        test -n "$ARGOCD_SERVER" || { echo "ARGOCD_SERVER must be configured" >&2; exit 1; }
                        argocd app sync "$ARGOCD_APP" --server "$ARGOCD_SERVER" --auth-token "$ARGOCD_AUTH_TOKEN" --grpc-web
                        argocd app wait "$ARGOCD_APP" --server "$ARGOCD_SERVER" --auth-token "$ARGOCD_AUTH_TOKEN" --grpc-web --health --sync --timeout 300
                    '''
                }
            }
        }
    }
}
