pipeline{
	agent any
	tools{
		maven 'Maven'
		}
	stages{
		stage('checkout'){
			steps{
				git branch:'main',url:'https://github.com/vinaykumargunjalli18/MYGUAVA'
			}
		}
		stage('Build'){
			steps{
				sh 'mvn clean install'
			}
		}
		stage('test'){
			steps{
				sh 'mvn test'
			}
		}
		stage('Run application'){
			steps{
				sh 'mvn exec:java -Dexec.mainClass="com.example.App"'
				}
			}
		}
		post{
			success{
				echo 'Build and Deployment Successful'
				}
			failure{
				echo 'Build failiure'
				}
			}
		}
