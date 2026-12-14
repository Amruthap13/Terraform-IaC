# Project Documentation

## Infrastructure as Code with Terraform -- Docker Container on AWS EC2

## 1. Introduction

This project implements Infrastructure as Code (IaC) using Terraform.
The objective is to provision a Docker container on an AWS EC2 Ubuntu
instance using Terraform's Docker provider.

Instead of manually creating and managing the container through Docker
commands, the desired configuration is declared in a Terraform file.
Terraform communicates with the Docker Engine and creates the resources
described in that configuration.

The application deployed in this project is Nginx, a lightweight web
server. It is made accessible through port 8080 on the EC2 instance.

## 2. Project Objective

The objectives are to:

-   Understand the concept of Infrastructure as Code.
-   Install and configure Terraform and Docker on an AWS EC2 instance.
-   Use the Docker provider in Terraform.
-   Define Docker image and container resources in a Terraform
    configuration.
-   Execute the Terraform initialization, planning, application, and
    destruction workflow.
-   Inspect Terraform state.
-   Verify the deployed application through a web browser.

## 3. Tools and Technologies

  Technology         Purpose
  ------------------ --------------------------------------------------------
  AWS EC2            Provides the virtual machine on which the project runs
  Ubuntu 24.04 LTS   Operating system for the EC2 instance
  Docker Engine      Container runtime
  Terraform          Infrastructure provisioning and lifecycle management
  Docker provider    Connects Terraform to the Docker Engine
  Nginx              Web server deployed inside the container
  SSH                Secure remote access to the EC2 instance

## 4. Architecture

The implementation uses AWS EC2 as the host environment. Terraform and
Docker Engine are installed on the same Ubuntu instance.

### Architecture flow

``` text
Windows Laptop
     |
     | SSH connection
     v
AWS EC2 Instance
Ubuntu 24.04 LTS
     |
     +---------------------------+
     |                           |
     v                           v
 Terraform                   Docker Engine
     |                           |
     | Docker provider           |
     +-------------------------->|
                                 |
                                 v
                         Nginx Docker Container
                                 |
                         Container Port: 80
                                 |
                         EC2 Host Port: 8080
                                 |
                                 v
                       Web Browser Access
                  http://EC2-PUBLIC-IP:8080
```

### Component explanation

**AWS EC2:** Hosts the Ubuntu environment used for the implementation.

**Terraform:** Reads the configuration in `main.tf`, creates an
execution plan, and manages the declared Docker resources.

**Docker provider:** Enables Terraform to interact with the Docker
Engine through its API.

**Docker Engine:** Downloads images and runs containers on the EC2
instance.

**Nginx container:** Runs the Nginx web server and responds to HTTP
requests on container port 80.

**Port mapping:** Maps EC2 host port 8080 to container port 80. This
allows the Nginx page to be accessed using the EC2 public IPv4 address
and port 8080.

## 5. EC2 Instance Preparation

An Ubuntu 24.04 LTS EC2 instance was launched in AWS.

The instance was configured with: - SSH access on port 22, restricted to
the administrator's IP address. - TCP access on port 8080, restricted to
the required client IP address for browser testing. - Sufficient storage
and compute resources for the Docker and Terraform demonstration.

The instance was accessed from a Windows computer using SSH and the EC2
key pair.

## 6. Docker Installation and Verification

Docker Engine was installed on the Ubuntu instance using Docker's
official Ubuntu package repository.

The Docker service was started and enabled to start automatically when
the instance boots.

The installation was verified using:

``` bash
docker --version
sudo systemctl status docker
```

A test container was executed to confirm that Docker could download an
image and run a container:

``` bash
sudo docker run hello-world
```

The Ubuntu user was added to the Docker group so Docker commands could
be run without `sudo` after reconnecting to the SSH session.

## 7. Terraform Installation and Verification

Terraform was installed using HashiCorp's official Ubuntu package
repository.

The installation was checked with:

``` bash
terraform version
```

Terraform was then used from the project directory on the EC2 instance.

## 8. Project Directory

The project directory was created as follows:

``` text
terraform-docker-project/
└── main.tf
```

The `main.tf` file contains the Terraform configuration that defines the
Docker provider, Docker image, and Docker container.

## 9. Terraform Configuration

The project uses the following configuration:

``` hcl
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "4.7.0"
    }
  }
}

provider "docker" {
  host = "unix:///var/run/docker.sock"
}

resource "docker_image" "nginx" {
  name         = "nginx:alpine"
  keep_locally = true
}

resource "docker_container" "nginx" {
  name  = "terraform-nginx"
  image = docker_image.nginx.image_id

  ports {
    internal = 80
    external = 8080
  }

  restart = "unless-stopped"
}
```

### Configuration explanation

**Terraform block:** Declares the required Docker provider and its
version.

**Provider block:** Configures Terraform to connect to the local Docker
Engine through the Unix socket at `/var/run/docker.sock`.

**Docker image resource:** Downloads the `nginx:alpine` image. The
`keep_locally` setting instructs the provider to retain the image
locally when the Terraform-managed image resource is destroyed.

**Docker container resource:** Creates a container named
`terraform-nginx` using the downloaded image.

**Port configuration:** Maps port 80 inside the container to port 8080
on the EC2 host.

**Restart policy:** Configures the container to restart unless it has
been explicitly stopped.

The image resource is referenced by the container resource through
`docker_image.nginx.image_id`. This establishes a dependency: Terraform
creates the image before creating the container.

## 10. Terraform Implementation Steps

### Step 1: Initialize Terraform

Command:

``` bash
terraform init
```

Purpose:

-   Reads the Terraform configuration.
-   Downloads the required Docker provider.
-   Initializes the working directory.
-   Creates the provider dependency lock file.

Successful initialization confirms that Terraform has prepared the
project directory and installed the required provider.

### Step 2: Format the configuration

Command:

``` bash
terraform fmt
```

Purpose:

Formats the Terraform configuration according to standard Terraform
formatting conventions.

### Step 3: Validate the configuration

Command:

``` bash
terraform validate
```

Purpose:

Checks the Terraform configuration for syntax and configuration errors.

### Step 4: Generate an execution plan

Command:

``` bash
terraform plan
```

Purpose:

Displays the actions Terraform intends to perform without applying them.

For a fresh deployment, the expected plan is to add two resources:

-   One Docker image resource.
-   One Docker container resource.

The exact output depends on the current Terraform state.

### Step 5: Provision the resources

Command:

``` bash
terraform apply
```

Purpose:

Applies the execution plan and creates the declared Docker resources.

After reviewing the plan, the operation is confirmed by entering `yes`.

Terraform downloads the Nginx image if necessary and creates the
`terraform-nginx` container.

### Step 6: Verify the running container

Command:

``` bash
docker ps
```

Purpose:

Lists running Docker containers.

The output should show the `terraform-nginx` container and its port
mapping.

The application can also be tested from the EC2 terminal:

``` bash
curl http://localhost:8080
```

A successful response contains the HTML for the default Nginx welcome
page.

### Step 7: Access the application through a browser

Open the following address in a browser:

``` text
http://EC2-PUBLIC-IP:8080
```

Replace `EC2-PUBLIC-IP` with the public IPv4 address of the EC2
instance.

The default Nginx welcome page confirms that the container is serving
HTTP requests and that the configured port mapping and network access
are working.

### Step 8: Inspect Terraform state

List the resources managed by Terraform:

``` bash
terraform state list
```

Inspect the container resource:

``` bash
terraform state show docker_container.nginx
```

Purpose:

-   Lists the resources tracked by Terraform.
-   Displays details of the managed Docker container.
-   Demonstrates how Terraform maintains information about provisioned
    infrastructure.

Terraform stores local state in `terraform.tfstate` by default. This
file should not be manually edited or committed to a public repository.

### Step 9: Destroy the managed container

Command:

``` bash
terraform destroy
```

Purpose:

Removes the infrastructure managed by the current Terraform
configuration and state.

Review the proposed destruction and enter `yes` when prompted.

The Terraform-managed Nginx container is removed. Because the Docker
image resource uses `keep_locally = true`, the downloaded image is
retained locally by the provider.

### Step 10: Verify cleanup

Check Docker containers:

``` bash
docker ps -a
```

Check Terraform state:

``` bash
terraform state list
```

The destroyed container should no longer appear, and the Terraform state
should no longer list the managed resources.

## 11. Terraform State

Terraform state is used to keep track of the resources managed by
Terraform.

In this project, the local state file records the Docker image and
container resources created through the configuration.

State commands used:

``` bash
terraform state list
terraform state show docker_container.nginx
```

The state file is important because Terraform uses it to compare the
declared configuration with the resources it manages and to determine
the actions required during later operations.

The state file can contain infrastructure details and sensitive
information. It should be protected and excluded from public version
control.

## 12. Resource Dependency

The Docker container depends on the Docker image.

This dependency is established through:

``` hcl
image = docker_image.nginx.image_id
```

Terraform recognizes this reference and creates the image before
creating the container.

During destruction, Terraform reverses the dependency order. In this
configuration, the image is retained locally because `keep_locally` is
enabled.

## 13. Security Considerations

-   SSH access should be restricted to a trusted IP address.
-   Port 8080 should be opened only to the client IP addresses that need
    to access the demonstration.
-   Docker group membership provides highly privileged access to the
    Docker daemon and should be limited to trusted users.
-   Do not commit private SSH keys, credentials, Terraform state files,
    or other secrets to a public repository.
-   Terminate or stop the EC2 instance when it is no longer required.

## 14. Expected Outcome

The project demonstrates that Terraform can manage Docker resources
through a provider.

The Nginx image and container are declared in `main.tf`. Terraform
initializes the provider, plans the resource changes, provisions the
container, and tracks the resources in its state file.

The deployed Nginx welcome page is accessible through the EC2 public
IPv4 address on port 8080. Finally, `terraform destroy` removes the
managed container, demonstrating the infrastructure cleanup lifecycle.

## 15. Learning Outcomes

Through this implementation, the following concepts were practiced:

1.  Infrastructure as Code and declarative infrastructure management.
2.  Terraform providers and resources.
3.  Terraform initialization, formatting, validation, planning, and
    applying.
4.  Docker image and container provisioning using Terraform.
5.  Terraform state inspection and resource tracking.
6.  Resource dependencies in Terraform.
7.  Infrastructure destruction and cleanup.
8.  Running and accessing a containerized web server on AWS EC2.

## 16. Conclusion

This project successfully demonstrates Infrastructure as Code using
Terraform and Docker on an AWS EC2 Ubuntu instance. The Docker provider
enables Terraform to provision and manage the Nginx image and container
through configuration files rather than requiring manual container
creation.

The implementation covers the complete Terraform resource lifecycle,
from initialization and planning to provisioning, state inspection, and
destruction.
