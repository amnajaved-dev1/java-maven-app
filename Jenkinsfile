pipeline {
  agent any
  parameters {
    string(name: 'VERSION', defaultValue: '', description: 'Version to deploy')
    choice(name: 'ENVIRONMENT', choices: ['1.1.0', '1.2.0', '1.3.0'], description: 'Target environment/version')
    booleanParam(name: 'EXEC_TESTS', defaultValue: true, description: 'Execute tests?')
  }
  tools {
    maven 'Maven'
  }
  stages {
    stage('Build') {
      steps {
        echo "Building the application..."
        sh 'mvn package'
      }
    }
    stage('Test') {
      when {
        expression { params.EXEC_TESTS }
      }
      steps {
        echo 'testing the application...'
      }
    }
    stage('Deploy') {
      steps {
        echo 'deploying the application...'
        echo "Deploying version ${params.VERSION} to ${params.ENVIRONMENT}"
      }
    }
  }
  post {
    always { echo 'Pipeline finished' }
    success { echo 'Pipeline succeeded' }
    failure { echo 'Pipeline failed' }
  }
}
