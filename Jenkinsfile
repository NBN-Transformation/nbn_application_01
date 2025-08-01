pipeline {
    agent any
 
    parameters {
        string(name: 'ACTION', defaultValue: 'create', description: 'Set to "destroy" to delete resources')
    }
 
    environment {
        RESOURCE_GROUP = 'jenkinsResourceGroup'
        LOCATION = 'uksouth'
        VM_NAME = 'jenkinsVM'
        ADMIN_USER = 'azureuser'
        ADMIN_PASS = 'Password1234!' // Use secrets in production
        IMAGE = 'Ubuntu2204'
        VM_SIZE = 'Standard_B1s'
    }
 
    stages {
        stage('Azure Login') {
            steps {
                withCredentials([
                    string(credentialsId: 'azure-client-id', variable: 'AZURE_CLIENT_ID'),
                    string(credentialsId: 'azure-client-secret', variable: 'AZURE_CLIENT_SECRET'),
                    string(credentialsId: 'azure-tenant-id', variable: 'AZURE_TENANT_ID'),
                    string(credentialsId: 'azure-subscription-id', variable: 'AZURE_SUBSCRIPTION_ID')
                ]) {
                    sh """
                        az logout || true
                        az login --service-principal \
                            --username $AZURE_CLIENT_ID \
                            --password $AZURE_CLIENT_SECRET \
                            --tenant $AZURE_TENANT_ID
                        az account set --subscription $AZURE_SUBSCRIPTION_ID
                    """
                }
            }
        }
 
        stage('Create Resource Group') {
            when {
                expression { params.ACTION != 'destroy' }
            }
            steps {
                sh """
                    az group create \
                      --name $RESOURCE_GROUP \
                      --location $LOCATION
                """
            }
        }
 
        stage('Create Virtual Machine') {
            when {
                expression { params.ACTION != 'destroy' }
            }
            steps {
                sh """
                    az vm create \
                      --resource-group $RESOURCE_GROUP \
                      --name $VM_NAME \
                      --image $IMAGE \
                      --admin-username $ADMIN_USER \
                      --admin-password "$ADMIN_PASS" \
                      --size $VM_SIZE
                """
            }
        }
 
        stage('VM IP Output') {
            when {
                expression { params.ACTION != 'destroy' }
            }
            steps {
                script {
                    def ip = sh(
                        script: """
                            az vm show \
                              --name $VM_NAME \
                              --resource-group $RESOURCE_GROUP \
                              --show-details \
                              --query publicIps \
                              --output tsv
                        """,
                        returnStdout: true
                    ).trim()
                    echo "✅ VM Public IP: ${ip}"
                }
            }
        }
 
        stage('Destroy Resource Group and VM') {
            when {
                expression { params.ACTION == 'destroy' }
            }
            steps {
                sh """
                    echo "Deleting VM..."
                    az vm delete --resource-group $RESOURCE_GROUP --name $VM_NAME --yes
 
                    echo "Deleting resource group..."
                    az group delete --name $RESOURCE_GROUP --yes --no-wait
 
                    echo "Waiting for resource group deletion to complete..."
                    az group wait --name $RESOURCE_GROUP --deleted
                """
            }
        }
    }
}
