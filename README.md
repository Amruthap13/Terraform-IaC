# Terraform Docker Container Deployment on AWS EC2

## Project Overview

This project demonstrates Infrastructure as Code (IaC) using Terraform
to provision and manage a Docker container on an AWS EC2 Ubuntu
instance.

Terraform uses the Docker provider to download the Nginx image and
create a container. The Nginx service is exposed on port 8080 of the EC2
instance and can be accessed through its public IPv4 address.

## Objective

To understand how Terraform provisions infrastructure declaratively, how
Terraform state tracks managed resources, and how infrastructure can be
created and destroyed using Terraform commands.

## Technologies Used

-   **AWS EC2:** Hosts the Ubuntu virtual machine.
-   **Ubuntu 24.04 LTS:** Operating system on the EC2 instance.
-   **Docker Engine:** Runs the application container.
-   **Terraform:** Defines and manages the Docker resources.
-   **Docker provider for Terraform:** Allows Terraform to communicate
    with the Docker Engine.
-   **Nginx:** Web server running inside the Docker container.

## Architecture

``` text
User's Windows Computer
        |
        | SSH
        v
AWS EC2 Instance (Ubuntu 24.04)
        |
        +-----------------------------+
        |                             |
        v                             v
    Terraform                    Docker Engine
        |                             |
        | Docker provider             |
        +---------------------------->|
                                      |
                                      v
                              Nginx Docker Container
                                      |
                              Container port 80
                                      |
                              EC2 host port 8080
                                      |
                                      v
                         http://EC2-PUBLIC-IP:8080
```

## Implementation Summary

1.  Launched an Ubuntu EC2 instance in AWS.
2.  Connected to the instance using SSH.
3.  Installed and configured Docker Engine.
4.  Installed Terraform.
5.  Created a Terraform configuration file named `main.tf`.
6.  Configured the Docker provider.
7.  Defined a Docker image resource for `nginx:alpine`.
8.  Defined a Docker container resource named `terraform-nginx`.
9.  Initialized and validated the Terraform configuration.
10. Reviewed the proposed changes using `terraform plan`.
11. Created the Docker image and container using `terraform apply`.
12. Verified the running container and accessed the Nginx welcome page.
13. Inspected the resources tracked in Terraform state.
14. Removed the container using `terraform destroy`.

## Project Files

``` text
terraform-docker-project/
├── main.tf
├── README.md
├── DOCUMENTATION.md
└── screenshots/
    ├── 01-ec2-instance.png
    ├── 02-docker-installation.png
    ├── 03-terraform-installation.png
    ├── 04-terraform-init.png
    ├── 05-terraform-validation.png
    ├── 06-terraform-plan.png
    ├── 07-terraform-apply.png
    ├── 08-docker-container-running.png
    ├── 09-nginx-browser.png
    ├── 10-terraform-state.png
    ├── 11-terraform-destroy.png
    └── 12-final-verification.png
```

The screenshots folder contains execution evidence from the
implementation. The filenames above describe the evidence captured at
each stage.

## Terraform Commands Used

``` bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform state list
terraform state show docker_container.nginx
terraform destroy
```

## Expected Result

The Nginx Docker container is provisioned through Terraform and serves
the default Nginx welcome page on port 8080 of the EC2 instance.
Terraform state records the managed Docker resources. The container is
subsequently removed using `terraform destroy`.

## Cleanup

After completing the demonstration:

-   Run `terraform destroy` to remove the Terraform-managed container.
-   Verify that the container is no longer present.
-   Stop or terminate the EC2 instance when it is no longer required to
    avoid unnecessary AWS charges.

## Learning Outcomes

-   Understanding Infrastructure as Code.
-   Understanding Terraform providers and resources.
-   Writing a Terraform configuration.
-   Initializing, validating, planning, applying, and destroying
    infrastructure.
-   Understanding Terraform state.
-   Provisioning and managing Docker containers through Terraform.
