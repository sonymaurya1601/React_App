pipeline {
    agent any

    stages {
        stage('Checkout SCM') {
            steps {
                dir('React-Jenkins-App')
                {
                checkout scm
                echo "Code checked out successfully"
                }
            }
        }
        stage('Install Tools') {
            steps {
                dir('React-Jenkins-App')
                {
                sh "sudo apt update"
                sh "sudo apt install nodejs npm nginx -y"
                echo "Nodejs, npm and nginx installed successfully"
                }
            }
        }
        stage('Install Dependencies') {
            steps {
                dir('React-Jenkins-App')
                {
                    sh "npm install"
                    echo "Dependencies installed successfully"
                }
            }
        }
        stage('Build') {
            steps {
                dir('React-Jenkins-App')
                {
                sh 'npm run build'
                sh "npm run build"
                echo "Build completed successfully"
                }
            }
        }
        stage('Deploy') {
            
            steps {
                dir('React-Jenkins-App')
                {
                sh 'npm run build'
                sh "sudo cp -r dist/* /var/www/html/"
                sh "sudo systemctl restart nginx"
                echo "Application deployed successfully"
                }
            }
        }
    }
}