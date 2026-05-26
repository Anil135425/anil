pipeline{
    agent{label "SPC"}
    triggers{
        pollSCM("* * * * *")
    }
    stages{
        stage("git checkout") {
            steps {
                git url:'https://github.com/Anil135425/anil.git',
                branch:master
             }
        }
        stage('build'){
            steps{
                sh 'mvn package'
            }
        }
     }
        
}