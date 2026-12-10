
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Code checked out from GitHub'
            }
        }

        stage('Check Kubernetes') {
            steps {
                sh 'kubectl get deployments -n employee-app'
            }
        }

        stage('Deploy Nginx') {
            steps {
                sh '''
                    kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-github
  namespace: employee-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-github
  template:
    metadata:
      labels:
        app: nginx-github
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
EOF
                '''
            }
        }

        stage('Verify') {
            steps {
                sh '''
                    kubectl rollout status deployment/nginx-github \
                    -n employee-app
                    kubectl get pods -n employee-app
                '''
            }
        }
    }
}

