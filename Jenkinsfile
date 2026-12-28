pipeline {
    agent any

    stages {
        stage('Instalar dependencias') {
            steps {
                bat 'npm ci'
            }
        }

        stage('Generar SBOM (CycloneDX)') {
            steps {
                bat 'npx --yes @cyclonedx/cyclonedx-npm --output-file sbom.json'
                archiveArtifacts artifacts: 'sbom.json', fingerprint: true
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
