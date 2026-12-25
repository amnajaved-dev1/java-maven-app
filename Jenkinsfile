pipeline {
  agent any
  environment {
    NEW_VERSION = '1.3.0'
  }
  stages {
    stage('Build') {
      steps {
        echo 'building the application...'
        echo "version: ${NEW_VERSION}"
      }
    }
    stage('Test') {
      steps {
        echo 'testing the application...'
      }
    }
    stage('Deploy') {
      steps {
        echo 'deploying the application...'
      }
    }
  }
  post {
    always { echo 'Pipeline finished' }
    success { echo 'Pipeline succeeded' }
    failure { echo 'Pipeline failed' }
  }
}
