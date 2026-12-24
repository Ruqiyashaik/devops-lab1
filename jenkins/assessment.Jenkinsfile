pipeline {
    agent { label 'linux-lab' }
    parameters {
        string(name: 'OWNER', defaultValue: 'user17')
        string(name: 'APP_PORT', defaultValue: '8089')
    }
    environment {
        LAB_SONAR_URL = 'http://16.112.33.126:9000'
        TARBALL = "sre-lab-${params.OWNER}-${env.BUILD_NUMBER}.tar.gz"
        SHA_FILE = "${TARBALL}.sha256"
    }
    stages {
        stage('Test') {
            steps {
                sh '''
                    python3 -m venv .venv
                    . .venv/bin/activate
                    pip install -r requirements.txt coverage pytest
                    coverage run --source=app -m unittest discover -p "test_*.py"
                    coverage xml -o coverage.xml
                    coverage report
                '''
            }
        }
        stage('Package') {
            steps {
                sh '''
                    tar -czf "$TARBALL" app.py requirements.txt Dockerfile
                    sha256sum "$TARBALL" > "$SHA_FILE"
                    cat "$SHA_FILE"
                '''
            }
        }
        stage('SonarQube Analysis') {
            steps {
                withCredentials([
                    string(credentialsId: 'user19sonar',
                           variable: 'SONAR_TOKEN')
                ]) {
                    sh '''
                        set +x
                        sonar-scanner \
                          -Dsonar.host.url="$LAB_SONAR_URL" \
                          -Dsonar.projectKey="sre-lab-$OWNER" \
                          -Dsonar.sources=. \
                          -Dsonar.inclusions=app.py \
                          -Dsonar.python.coverage.reportPaths=coverage.xml
                    '''
                }
            }
        }
        stage('Quality Gate') {
            steps {
                withCredentials([
                    string(credentialsId: 'user19sonar',
                           variable: 'SONAR_TOKEN')
                ]) {
                    script {
                        def gate = sh(
                            returnStdout: true,
                            script: '''
                                set +x
                                python3 - <<'PY'
import os
import json
import time
import base64
import urllib.request
url = os.environ['LAB_SONAR_URL'].rstrip('/')
token = os.environ['SONAR_TOKEN']
auth = base64.b64encode((token + ':').encode()).decode()
def get(path):
    req = urllib.request.Request(
        url + path,
        headers={'Authorization': 'Basic ' + auth}
    )
    return json.load(urllib.request.urlopen(req, timeout=30))
with open('.scannerwork/report-task.txt') as f:
    data = dict(line.strip().split('=', 1)
                for line in f if '=' in line)
for i in range(60):
    task = get('/api/ce/task?id=' + data['ceTaskId'])['task']
    if task['status'] == 'SUCCESS':
        break
    if task['status'] in ('FAILED', 'CANCELED'):
        raise RuntimeError(task['status'])
    time.sleep(5)
else:
    raise RuntimeError('SonarQube analysis timed out')
result = get('/api/qualitygates/project_status?analysisId='
             + task['analysisId'])
print(result['projectStatus']['status'])
PY
                            '''
                        ).trim()
                        env.GATE_STATUS = gate
                        echo "Quality Gate Status: ${gate}"
                        sh '''
                            set +x
                            curl -fsS -u "$SONAR_TOKEN:" \
                            "$LAB_SONAR_URL/api/measures/component?component=sre-lab-$OWNER&metricKeys=coverage"
                            echo
                        '''
                        if (gate != 'OK') {
                            unstable('Quality gate failed. Build will not be promoted.')
                        } else {
                            echo 'Quality gate passed.'
                        }
                    }
                }
            }
        }
    }
    post {
        always {
            archiveArtifacts(
                artifacts: '*.tar.gz,*.sha256,coverage.xml',
                allowEmptyArchive: true
            )
        }
    }
}