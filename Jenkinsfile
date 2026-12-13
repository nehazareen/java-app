pipeline {
  agent {
    docker {
      image 'java-app:v1'
      args '--user root -v /var/run/docker.sock:/var/run/docker.sock'
    }
  }
  environment {
    DOCKER_IMAGE = "nehazareen/java-app:${BUILD_NUMBER}"
  }
  stages {
    stage('Checkout') {
      steps {
        checkout scm
        script {
          env.SKIP_CI = sh(
            script: "git log -1 --pretty=%s",
            returnStdout: true
          ).trim().startsWith('[skip ci]') ? 'true' : 'false'
        }
      }
    }
    stage('Build and Test') {
      when {
        expression { env.SKIP_CI != 'true' }
      }
      steps {
        sh 'mvn -B clean verify'
      }
    }
    stage('Static Code Analysis') {
      when {
        expression { env.SKIP_CI != 'true' }
      }
      steps {
        withCredentials([string(credentialsId: 'sonarcloud-token', variable: 'SONAR_TOKEN')]) {
          sh '''
            mvn sonar:sonar \
              -Dsonar.host.url=https://sonarcloud.io \
              -Dsonar.organization=nehazareen \
              -Dsonar.projectKey=nehazareen_java-app \
              -Dsonar.token="$SONAR_TOKEN"
          '''
        }
      }
    }
    stage('Build and Push Docker Image') {
      when {
        expression { env.SKIP_CI != 'true' }
      }
      steps {
        script {
          def dockerImage = docker.build(env.DOCKER_IMAGE)
          docker.withRegistry('https://index.docker.io/v1/', 'dockerhub-login') {
            dockerImage.push()
          }
        }
      }
    }
    stage('Update Deployment File') {
      when {
        expression { env.SKIP_CI != 'true' }
      }
      steps {
        withCredentials([string(credentialsId: 'github', variable: 'GITHUB_TOKEN')]) {
          sh '''
            set -e
            git config user.email "nehazareen123@gmail.com"
            git config user.name "nehazareen"
            sed -i "s|^[[:space:]]*image:.*|          image: ${DOCKER_IMAGE}|" argocd/manifests/deployment.yml
            git add argocd/manifests/deployment.yml

            if ! git diff --cached --quiet; then
              git commit -m "[skip ci] Update deployment image to ${DOCKER_IMAGE}"

              askpass=$(mktemp)
              trap 'rm -f "$askpass"' EXIT
              cat > "$askpass" <<'EOF'
#!/bin/sh
case "$1" in
  *Username*) printf '%s\n' 'x-access-token' ;;
  *) printf '%s\n' "$GITHUB_TOKEN" ;;
esac
EOF
              chmod 700 "$askpass"
              GIT_ASKPASS="$askpass" GIT_TERMINAL_PROMPT=0 git push origin HEAD:main
            fi
          '''
        }
      }
    }
  }
}
