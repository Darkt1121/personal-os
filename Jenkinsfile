pipeline {
    agent any

    stages {
        stage('Instalar dependencias') {
            steps {
                bat 'npm ci'
            }
        }

        stage('Seguridad - SCA (npm audit)') {
            steps {
                bat 'npm audit --audit-level=critical'
            }
        }

        stage('Revisar codigo (Lint)') {
            steps {
                bat 'npm run lint'
            }
        }

        stage('Compilar proyecto (Build)') {
            steps {
                bat 'npm run build'
            }
        }
    }
}
