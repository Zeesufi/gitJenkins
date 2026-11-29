pipeline{
  agent any
  environment{
    Versal_Token = credentials('Versal_Token')
  }
  stages{

    stage('install'){
        steps{
           bat 'npm install'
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