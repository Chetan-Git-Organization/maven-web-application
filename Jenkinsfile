node 
{
def mvnHome = tool 'Maven-3.6.2'

properties([buildDiscarder(logRotator(artifactDaysToKeepStr: '', artifactNumToKeepStr: '9', daysToKeepStr: '', numToKeepStr: '9')), pipelineTriggers([pollSCM('* * * * * ')])])





stage ('CheckoutCode')
{
git credentialsId: 'github-jenkins-ssh', url: 'git@github.com:Chetan-Git-Organization/maven-web-application.git'
}



stage('Build') 
{
withEnv(["PATH+MAVEN=${mvnHome}/bin"])
{
sh "mvn clean package"
}
}




stage ('SonarQube Report') 
{
    withCredentials([string(credentialsId: 'SonarUserToken',variable: 'SONAR_TOKEN')]) 
    {
      withEnv(["PATH+MAVEN=${mvnHome}/bin"]) 
     {
      sh "mvn sonar:sonar"
     }
    }
}

    
 


stage ('Nexus Deployment') 
{

    withCredentials([usernamePassword(credentialsId: 'NexusCredentials',usernameVariable: 'NEXUS_USERNAME',passwordVariable: 'NEXUS_PASSWORD')]) 
    {
     withEnv(["PATH+MAVEN=${mvnHome}/bin"]) 
     {
     sh "mvn -s /opt/apache-maven-3.6.2/conf/settings.xml deploy"               
     }
    }
}
    





stage ('Tomcat Deployment') 
{
    withCredentials([usernamePassword(credentialsId: 'TomcatDeployCredentials', usernameVariable: 'TOMCAT_USERNAME', passwordVariable: 'TOMCAT_PASSWORD')]) 
    {
        sh 'curl --fail --silent --show-error --user "$TOMCAT_USERNAME:$TOMCAT_PASSWORD" --upload-file target/maven-web-app.war "http://localhost:8080/manager/text/deploy?path=/maven-web-application&update=true"'
    }
}
    




stage ('Send Email Notification to StakeHolders') 
{
 emailext body: 'Build is over ', subject: 'Build is over ', to: 'chetan.devops9@gmail.com, chetan.ostuffz@gmail.com, chetan.bstuffz@gmail.com'
}







}


 


