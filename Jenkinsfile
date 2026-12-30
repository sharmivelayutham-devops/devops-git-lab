
pipeline{
    agent any
    stages {
       stage('Build') {
           steps {
               echo 'Starting Build Stage'
               sh 'echo "Build completed successfully" >build-info.txt'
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
       always {
           archiveArtifacts artifacts:'build-info-txt', fingerprint: true
             }
       success {
           echo 'Pipeline executed successfull'
             }
       failure {
           echo 'Pipeline execution failed'
             }
       }
}
