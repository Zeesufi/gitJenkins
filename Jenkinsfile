pipeline{
  agent any
  environment{
    Versal_Token = credentials('Versal_Token')
    Versal_ProjectId = credentials('versal_projectId')
  }
  stages{

    stage('install'){
        steps{
           bat 'npm install'
        }
    }
     stage('Link Vercel Project') {
            steps {
                bat 'npx vercel link --yes --project jenkin-versal-node --token "%VERCEL_TOKEN%"'
            }
            }
    stage('Test'){
        steps{
           echo 'No script available to test'
        }
    }
     stage('Deploy'){
        steps{
           bat 'npx vercel --prod --token "%Versal_Token%" --yes --name jenkin-versal-node'
        }
    }

  }


}