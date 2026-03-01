pipeline {
  agent any

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }

    stage('Build & Test') {
      steps { sh 'mvn -U -B clean test' }
    }

    stage('Package') {
      steps {
        sh 'mvn -U -B package -DskipTests=true'
        sh 'ls -lah target/*.jar'
        archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
      }
    }

    stage('Deploy') {
      steps {
        sh '''
          set -e
          mkdir -p /opt/test-cicd2
          cp target/Test-CICD2-1.0.0.jar /opt/test-cicd2/app.jar
          sudo -n /bin/systemctl restart test-cicd2
        '''
      }
    }

    stage('Health Check') {
      steps {
        sh '''
          set -e
          sleep 3
          curl -fsS http://127.0.0.1:8686/health
          echo
        '''
      }
    }
  }

     
    post {
  always {
    junit testResults: 'target/surefire-reports/*.xml', allowEmptyResults: true
  }
}





}





