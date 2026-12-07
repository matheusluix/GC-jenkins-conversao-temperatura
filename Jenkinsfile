pipeline {
    agent any
    options { timestamps() }

    stages {
        stage('Build (container)') {
            steps {
                sh 'docker compose -f docker-compose.build.yml run --rm -T build'
            }
        }
        stage('Test (container)') {
            steps {
                sh 'docker compose -f docker-compose.test.yml run --rm -T test'
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml'
                }
            }
        }
    }

    post {
        always {
            // devolve a posse dos arquivos ao usuário do Jenkins (os containers rodam como root)
            sh 'docker run --rm -v "$PWD":/w maven:3.9-eclipse-temurin-17 chown -R $(id -u):$(id -g) /w || true'
        }
    }
}