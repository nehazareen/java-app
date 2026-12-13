pipeline {
  agent {
    docker {
      image 'java-app:v1'
      args '--user root -v /var/run/docker.sock:/var/run/docker.sock' // mount Docker socket to access the host's Docker daemon
    }
  }
  stages {
    stage('Checkout') {
      steps {
        sh 'echo passed'
        //git branch: 'main', url: 'https://github.com/nehazareen/java-app.git'
      }
    }
    stage('Build and Test') {
      steps {
        sh 'ls -ltr'
        // build the project and create a JAR file
        sh 'cd ultimate-cicd-pipeline && mvn clean package'
      }
    }
  stage('Static Code Analysis') {
   environment {
    SONAR_URL = 'https://sonarcloud.io'
  }
   steps {
    withCredentials([string(credentialsId: 'sonarqube', variable: '4c50d9adb402c8153f4025297651ae6a7abe3ba0')]) {
      dir('ultimate-cicd-pipeline') {
        sh '''
          mvn sonar:sonar \
            -Dsonar.host.url="$https://sonarcloud.io" \
            -Dsonar.organization="nehazareen" \
            -Dsonar.projectKey="nehazareen_java-app" \
            -Dsonar.token="$4c50d9adb402c8153f4025297651ae6a7abe3ba0"
        '''
      }
    }
  }
}
    stage('Build and Push Docker Image') {
      environment {
        DOCKER_IMAGE = "abhishekf5/ultimate-cicd:${BUILD_NUMBER}"
        // DOCKERFILE_LOCATION = "java-maven-sonar-argocd-helm-k8s/spring-boot-app/Dockerfile"
        REGISTRY_CREDENTIALS = credentials('docker-cred')
      }
      steps {
        script {
            sh 'cd java-maven-sonar-argocd-helm-k8s/spring-boot-app && docker build -t ${DOCKER_IMAGE} .'
            def dockerImage = docker.image("${DOCKER_IMAGE}")
            docker.withRegistry('https://index.docker.io/v1/', "docker-cred") {
                dockerImage.push()
            }
        }
      }
    }
    stage('Update Deployment File') {
        environment {
            GIT_REPO_NAME = "https://github.com/nehazareen/java-app.git"
            GIT_USER_NAME = "nehazareen"
        }
        steps {
            withCredentials([string(credentialsId: 'github', variable: 'GITHUB_TOKEN')]) {
                sh '''
                    git config user.email "nehazareen123@gmail.com"
                    git config user.name "nehazareen"
                    BUILD_NUMBER=${BUILD_NUMBER}
                    sed -i "s/replaceImageTag/${BUILD_NUMBER}/g" java-maven-sonar-argocd-helm-k8s/spring-boot-app-manifests/deployment.yml
                    git add java-maven-sonar-argocd-helm-k8s/spring-boot-app-manifests/deployment.yml
                    git commit -m "Update deployment image to version ${BUILD_NUMBER}"
                    git push https://${GITHUB_TOKEN}@github.com/${GIT_USER_NAME}/${GIT_REPO_NAME} HEAD:main
                '''
            }
        }
    }
  }
}
