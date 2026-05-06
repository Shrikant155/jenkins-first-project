pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/Shrikant155/jenkins-first-project.git'
            }
        }

        stage('Deploy Website') {
            steps {
                sh '''
                echo "Deploying website..."

                sudo mkdir -p /var/www/html
                sudo cp -r * /var/www/html/

                echo "Deployment completed"
                '''
            }
        }
    }
}
