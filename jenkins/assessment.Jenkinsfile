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
       stage('SonarQube Analysis') {
            steps {
                withCredentials([string(credentialsId: 'user17-token', variable: 'SONAR_TOKEN')]) {
                    sh '''
                        echo "SONAR_HOST_URL=http://16.112.33.126:9000"
                        sonar-scanner \
                          -Dsonar.projectKey=sre-lab-${OWNER} \
                          -Dsonar.projectName=sre-lab-${OWNER} \
                          -Dsonar.sources=app.py \
                          -Dsonar.tests=test_app.py \
                          -Dsonar.python.coverage.reportPaths=coverage.xml \
                          -Dsonar.host.url=http://16.112.33.126:9000 \
                          -Dsonar.token=$SONAR_TOKEN
                    '''
                }
            }
        }

        stage('Quality Gate') {
            steps {
                script {
                    sleep 15

                    withCredentials([string(credentialsId: 'user17-token', variable: 'SONAR_TOKEN')]) {
                        sh '''
                            curl -s -u $SONAR_TOKEN: "http://16.112.33.126:9000/api/measures/component?component=sre-lab-${OWNER}&metricKeys=coverage" 
                            echo ""
                            curl -s -u $SONAR_TOKEN: "http://16.112.33.126:9000/api/qualitygates/project_status?projectkey=sre-lab-${OWNER}" > gate.json
                            cat gate.json
                            echo ""
                        '''
                    }
                    env.GATE_STATUS = sh(script: "python3 -c \"import json: print(json.load(open('gate.json'))['projectStatus']['status'])\"",returnStdout: true).trim()
                    echo "quality gate status: ${env.GATE_STATUS}"

                    if (env.GATE_STATUS != 'OK') {
                        currentBuild.result = 'UNSTABLE'
                        echo "Quality Gate FAILED. This build will NOT be promoted to release."
                    } else {
                        echo "Quality Gate PASSED. This build can be promoted to release."
                    }
                }
            }
        }
   }
}