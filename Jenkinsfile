
node
{
    // Maven installation configured in Jenkins Global Tools
    def mavenHome = tool name: "maven3.6.2"

    echo "GitHub BranchName: ${env.BRANCH_NAME}"
    echo "Jenkins Build Number: ${env.BUILD_NUMBER}"
    echo "Jenkins Node Name: ${env.NODE_NAME}"
    echo "Jenkins Home: ${env.JENKINS_HOME}"
    echo "Jenkins URL: ${env.JENKINS_URL}"
    echo "Job Name: ${env.JOB_NAME}"

    properties([
        [$class: 'JiraProjectProperty'],
        buildDiscarder(logRotator(
            artifactDaysToKeepStr: '',
            artifactNumToKeepStr: '2',
            daysToKeepStr: '',
            numToKeepStr: '2'
        )),
        pipelineTriggers([pollSCM('* * * * *')])
    ])

    // STAGE 1: CHECKOUT SOURCE CODE FROM GITHUB
    stage("CheckOutCodeGit")
    {
        git branch: 'master',
            credentialsId: '65fb834f-a83b-4fe7-8e11-686245c47a65',
            url: 'https://github.com/Chetan-Git-Organization/maven-web-application.git'
    }

    // STAGE 2: MAVEN BUILD
    stage("Build")
    {
        sh "${mavenHome}/bin/mvn clean package"
    }

    // STAGE 3: SONARQUBE CODE ANALYSIS
    stage("ExecuteSonarQubeReport")
    {
        withCredentials([
            string(
                credentialsId: 'SonarUserToken',
                variable: 'SONAR_TOKEN'
            )
        ])
        {
            sh "${mavenHome}/bin/mvn sonar:sonar"
        }
    }

    // STAGE 4: UPLOAD ARTIFACT TO NEXUS
    stage("UploadArtifactsintoNexus")
{
    withCredentials([
        usernamePassword(
            credentialsId: 'NexusCredentials',
            usernameVariable: 'NEXUS_USERNAME',
            passwordVariable: 'NEXUS_PASSWORD'
        )
    ])
    {
        sh """
            ${mavenHome}/bin/mvn \
            -s /opt/apache-maven-3.6.2/conf/settings.xml \
            deploy
        """
    }
}

    /*
    // STAGE 5: TOMCAT DEPLOYMENT
    // We will configure this after Nexus deployment is verified.

    stage("DeployAppTomcat")
    {
        // Tomcat deployment configuration to be added later.
    }

    // STAGE 6: EMAIL NOTIFICATION
    // We will configure this later.
    */
}
