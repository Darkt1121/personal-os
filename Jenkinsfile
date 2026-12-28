pipeline {
    agent any

    stages {
        stage('Descargar codigo') {
            steps {
                checkout scm
            }
        }

        stage('Ver archivos del repo') {
            steps {
                bat 'dir'
            }
        }

        stage('Prueba basica') {
            steps {
                bat 'echo Pipeline funcionando correctamente'
            }
        }
    }
}
