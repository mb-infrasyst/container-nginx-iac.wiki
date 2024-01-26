### Welcome to the container-nginx-iac wiki!

Introduction: <br>
In this project, we are focusing on the deployment of a web application using Terraform for infrastructure as code (IaC). The process is streamlined through an Azure DevOps CI/CD pipeline, targeting deployment to an Azure Container Instance (ACI). This approach combines technical proficiency with practical efficiency, ensuring our application is built and maintained in a cloud environment that prioritizes agility, security, and scalability.

1. Code Preparation in Visual Studio Code
Description: Begin by creating and editing your Terraform configuration files in Visual Studio Code. This phase involves writing and refining the Terraform code that defines your infrastructure.
![image](https://github.com/mb-infrasyst/container-nginx-iac/assets/45152194/71ada77a-298c-4db5-bd6a-ee03d2c19466)

2. Continuous Integration (CI) Verification in Azure DevOps <br>
Description: Ensure the CI pipeline in Azure DevOps functions seamlessly. The code undergoes a thorough check for secrets using GitGuardian.
![image](https://github.com/mb-infrasyst/container-nginx-iac/assets/45152194/4e06bdc9-782a-46af-9b80-f0965a6f7760)

3. Continuous Deployment (CD) Verification and Nginx Server Deployment <br>
Description: Confirm successful execution of the CD pipeline in Azure DevOps and the subsequent deployment of the WebApp to the Nginx server on the Azure Container Instance.
![image](https://github.com/mb-infrasyst/container-nginx-iac/assets/45152194/140a1888-c500-47b9-acce-2d6ca0f2afea)

5. Deployment Validation <br>
Description: Review and confirm the Azure Container Instance configuration, and the Ngnix server is running on the container.
![image](https://github.com/mb-infrasyst/container-nginx-iac/assets/45152194/f4dab4c2-1349-4544-9e0c-d9463a05bef3)
&nbsp;&nbsp;&nbsp;&nbsp;![image](https://github.com/mb-infrasyst/container-nginx-iac/assets/45152194/a57bdd3e-ef6b-421a-be6f-863fb197e54e)

Conclusion: <br>
Successfully deploying our web application using Terraform and Azure DevOps CI/CD pipelines demonstrates our commitment to both technical excellence and operational efficiency. By leveraging Terraform for Infrastructure as Code, we have laid a robust foundation for scalable, repeatable, and manageable infrastructure management. Integrating this with Azure DevOps ensures a seamless, automated process for continuous integration and delivery. This approach not only optimizes our deployment to Azure Container Instances but also aligns perfectly with modern cloud-native practices, ensuring agility, security, and scalability. As we move forward, this framework will enable us to swiftly adapt to changing requirements while maintaining high standards of reliability and performance.

