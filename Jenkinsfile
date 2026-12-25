pipeline {
  agent any
  environment {
    NEW_VERSION = '1.3.0'
    Dockerhub_Credentials = credentials('Dockerhub-Credentials')
  }
  stages {
    stage('Build') {
      steps {
        echo 'building the application...'
        echo "version: ${NEW_VERSION}"
        echo "Docker Hub credentials ${Dockerhub_Credentials_USR}"
        echo "Docker Hub credentials ${Dockerhub_Credentials_PSW}"
      }
    }
    stage('Test') {
      steps { echo 'testing the application...' }
    }
    stage('Deploy') {
      steps { echo 'deploying the application...' }
    }
  }
  post {
    always { echo 'Pipeline finished' }
    success { echo 'Pipeline succeeded' }
    failure { echo 'Pipeline failed' }
  }
}
