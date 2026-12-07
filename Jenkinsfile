pipeline {
    agent any

    stages {
        stage('Preparar') {
            steps {
                script {
                    env.UID_GID = sh(returnStdout: true, script: 'echo "$(id -u):$(id -g)"').trim()
                }
                sh 'rm -rf dist reports && mkdir -p dist reports'
            }
        }

        stage('Build (container 1)') {
            steps {
                sh 'docker compose -f docker-compose.build.yml up --abort-on-container-exit --exit-code-from build'
            }
        }

        stage('Testes (container 2)') {
            steps {
                sh 'docker compose -f docker-compose.test.yml up --abort-on-container-exit --exit-code-from test'
            }
        }
    }

    post {
        always {
            sh 'docker compose -f docker-compose.build.yml down || true'
            sh 'docker compose -f docker-compose.test.yml down || true'
            junit allowEmptyResults: true, testResults: 'reports/report.xml'
        }
    }
}