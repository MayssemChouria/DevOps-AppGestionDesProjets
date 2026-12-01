pipeline {
  agent any
  tools {
    jdk 'JAVA_HOME'
    maven 'MAVEN_HOME'
  }
  environment {
    MAVEN_OPTS = '-Xmx1024m'
    DOCKER_IMAGE = 'mayssemchouria/devops-appgestiondesprojets-backend'
  }
  triggers {
    githubPush() // déclenché par le webhook GitHub
    // pollSCM('H/2 * * * ') // solution de secours si le webhook n'est pas joignable
  }
  stages {
    stage('Checkout GitHub') {
      steps {
        git branch: 'main',
          url: 'https://github.com/MayssemChouria/DevOps-AppGestionDesProjets.git'
      }
    }
    stage('Build Backend') {
      steps {
        dir('backend') {
          sh 'mvn clean compile'
        }
      }
    }
    stage('Tests unitaires') {
      steps {
        dir('backend') {
          sh 'mvn test'
        }
      }
      post {
        always {
          junit 'backend/target/surefire-reports/*.xml'
        }
      }
    }
    stage('Package') {
      steps {
        dir('backend') {
          sh 'mvn package -DskipTests'
        }
      }
      post {
        success {
          archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true
        }
      }
    }
    stage('Build Docker Image') {
      steps {
        script {
          def customImage = docker.build("${env.DOCKER_IMAGE}:${env.BUILD_NUMBER}", "-f backend/Dockerfile backend/")
                    
                    
                    customImage.tag("latest")
        }
      }
    }
    stage('Push to DockerHub') {
      steps {
        script {
          docker.withRegistry('https://index.docker.io/v1/', 'dockerhub-credentials') {
                        sh "docker push ${env.DOCKER_IMAGE}:${env.BUILD_NUMBER}"
                        sh "docker push ${env.DOCKER_IMAGE}:latest"
                    }
        }
      }
    }
stage('SonarQube') {
  steps {
    dir('backend') {
      withSonarQubeEnv('SonarQube') {
        sh 'mvn verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar'
      }
    }
  }
}
    stage('Quality Gate') {
      steps {
        timeout(time: 5, unit: 'MINUTES') { waitForQualityGate abortPipeline: true }
      }
    }
  }
  post {
    success { echo 'Pipeline réussie : le livrable est dans backend/target.' }
    failure { echo 'La pipeline a échoué.' }
  }
}
