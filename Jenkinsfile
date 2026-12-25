pipeline {
    agent { label 'k8s' }
    triggers { githubPush() }
    environment { IMAGE = 'chetana16032002/website' }
    stages {
        stage('Build') {
            steps { sh 'docker build -t $IMAGE:$BUILD_NUMBER .' }
        }
        stage('Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'USER', passwordVariable: 'TOKEN')]) {
                    sh 'echo $TOKEN | docker login -u $USER --password-stdin'
                    sh 'docker push $IMAGE:$BUILD_NUMBER'
                }
            }
        }
        stage('Deploy') {
            steps {
                sh 'sed "s|IMAGE_TAG|$BUILD_NUMBER|" deployment.yaml | kubectl apply -f -'
                sh 'kubectl apply -f service.yaml'
                sh 'kubectl rollout status deployment/website'
            }
        }
    }
}
