pipeline {
    agent any

    environment {
        VM_USER = 'devops'
        VM_IP   = '192.168.56.101'
        WEB_DIR = '/usr/share/nginx/html' // Change to /var/www/html if using Ubuntu
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Deploy to VM') {
            steps {
                sshagent(['vm-ssh-key']) {
                    bat """
                        ssh -o StrictHostKeyChecking=no %VM_USER%@%VM_IP% "mkdir -p %WEB_DIR%"
                        scp -o StrictHostKeyChecking=no *.html %VM_USER%@%VM_IP%:%WEB_DIR%/
                    """
                }
            }
        }
    }
}
