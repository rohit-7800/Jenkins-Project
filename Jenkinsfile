pipeline {
  agent {label 'electronix' }

  stages {
    stage ('Hello'){
      steps {
        echo "Hello Jenkins"
      }
    }
  }

post {
  success {
    echo " Pipeline Pass "
    mail to : "rohits78009@gmail.com",
    subject : "SUCCESS",
    body:"EMAIL WORKING"  
  }
  failure {
    echo " Pipeline Fail "
  }
 }  
}  



