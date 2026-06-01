pipeline {
    agent{ label "SPC"}
    stages {
        stage("git checkout"){
            git url:"https://github.com/Anil135425/anil.git",
            branch: master
        }
        stage('build') {
            steps {
                echo 'Code downloaded automatically! Starting build...'
                sh 'mvn clean package'
            }
        }
    }
}