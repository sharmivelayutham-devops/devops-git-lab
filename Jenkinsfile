
pipeline{
    agent any
    stages {
       stage('Build') {
           steps {
               echo 'Starting Build Stage'
           }
        }
       stage('Test') {
           steps {
               echo 'Starting Test Stage'
               sh 'git --version'
               sh 'ls -la'
           }
        }
      stage('Deploy') {
          steps {
              echo 'Deployment Stage completed'
          }
       }
   }
   post {
       success {
           echo 'Pipeline executed successfull'
             }
       failure {
           echo 'Pipeline execution failed'
             }
       }
}
