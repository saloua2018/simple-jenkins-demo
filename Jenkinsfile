pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        echo 'Démarrage du build…'
        bat 'node -v'
        bat 'node hello.js'
      }
    }
  }
}
