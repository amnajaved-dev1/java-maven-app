pipeline {
  agent any
  stages {
    stage('Build') {
      steps { echo 'building the application...' }
    }
    stage('Test') {
      when {
        expression {
          env.BRANCH_NAME == 'dev'
        }
      }
      steps {
        echo 'testing the application...'
      }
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
