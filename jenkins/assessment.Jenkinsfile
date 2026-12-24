pipeline {
   agent any
 
   parameters {
       string(name: 'OWNER', defaultValue: 'user17', description: 'Your lab name, example user17')
       string(name: 'APP_PORT', defaultValue: '8089', description: 'Your app port')
   }
 
   stages {
       stage('Test') {
           steps {
               sh '''
                   python3 -m venv .venv
                   . .venv/bin/activate
                   pip install coverage -r requirements.txt
                   coverage run -m unittest discover -v
                   coverage xml -o coverage.xml
                   coverage report
               '''
           }
       }
 
       stage('Package') {
           steps {
               sh '''
                   tar -czf sre-lab-${OWNER}-${BUILD_NUMBER}.tar.gz app.py requirements.txt Dockerfile
                   sha256sum sre-lab-${OWNER}-${BUILD_NUMBER}.tar.gz > sre-lab-${OWNER}-${BUILD_NUMBER}.tar.gz.sha256
                   ls -lh sre-lab-${OWNER}-${BUILD_NUMBER}.tar.gz*
                   cat sre-lab-${OWNER}-${BUILD_NUMBER}.tar.gz.sha256
               '''
               archiveArtifacts artifacts: "sre-lab-${params.OWNER}-${env.BUILD_NUMBER}.tar.gz*", fingerprint: true
           }
       }
   }
}