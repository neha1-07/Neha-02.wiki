Git is a distributed version control system used to track changes in source code during software development. it allows multiple developers to work on a project simultaneously, manage code history, and collaborate efficiently.

GitHub is a cloud-based platform that hosts Git respositeries and provides tools for collaboration, version control, and project management. It supports features like pull requests, and GitHub Actions for CI/CD.

DOCKER.
Docker is a platform that enables developers to package applications into containers-lightweight, portable, and self-sufficient units that everything needed to run the application(code, runtime, libraries, etc...)

VERTUALIZATION
Vertualization is the process of creating virtual instance of computing resource, such as operating systems, servers, or storage, on a single physical hardware system using a hyper version.

CONTAINER
A container is a lightweight, portable, and isolated environments. Unlike virtual machines, containers share the host OS kernal, making them faster and more resource efficient.

HYPERVISOR
A hypervisor (also called a virtual machine monitor or VMM) is a software layer that enables the creation and management of virtual machines (VMs) by allocating physical resource to each VM. 

Day 4 After creating Swarm:

docker network create --driver overlay vote 

docker network ls

docker node ls

docker service create --network vote --name voteapp --replicas 6 -p 8080:80 docker/example-voting-app-vote


docker service ls 

docker service ps voteapp 



docker run --name supergrok -d jpetazzo/supergrok 


docker logs supergrok

Docker --> Docker is an operating system for containers

mkdir myapp --> Make the directory of myapp cd myapp touch Dockerfile--->To create Dockerfile

FROM alpine RUN apk add --no-cache curl CMD ["echo", "Hello from Docker!"]

cat Dockerfile

docker build -t my-alpine-app. -->Convert to image docker run my-alpine-app

Afternoon Session rm-->To remove the file

mkdir myapp && cd myapp touch dockerfile --> To create a app.py file

FROM python:3 WORKDIR /app COPY . /app RUN pip install flask CMD ["python", "app.py"]

touch app.py past in file to created app.py from flask import Flask app = Flask(name)

@app.route("/") def index(): return "Hello, Web from Docker!"

if name == "main": app.run(host="0.0.0.0")

docker build -t flask-app . -->build the application (convert to image) docker run -p 5000:5000 flask-app --> run in port 5000

 Add a custom footer
Pages 1
Find a page…
Home
Day 2
 Add a custom sidebar
Clone this wiki locally

Day 4
*Git

Git is a distributed version control system used to track changes in source code during software development. It allows multiple developers to work on a project simultaneously, manage code history, and collaborate efficiently.

*  GitHub
It is a cloud-based platform the hosts Git repositories and provides tools for collaboration, version control, and project management. It supports features like pull requests, issues , and GitHub Action for CI/CD

*Docker

Docker is a platform that enables developers to package applications into containers-lightweight, portable, and self-sufficient units that include everything needed to run the application (code, runtime, libraries, etc.).

* Virtualization

Virtualization is the process of creating virtual instances of computing resources, such as operating systems, servers, or storage, on a single physical hardware system using a hypervisor. 
Container

* Container

A container is a lightweight, portable, and isolated environment that runs a piece of software and all its dependencies. Unlike virtual machines, containers share the host OS kernel, making them faster and more resource-efficient.

* Hypervisor

It is (also called Virtual Machine Monitor or VMM) is a software layer that enables the creation and management of virtual machines (VMs) by allocating physical resources to each VM.

* Afternoon session

docker container rundname nginx-1 p 80:80 nginx
docker container 1s
docker swarm init-advertise-addr=192.168.0.60

docker swarm join-token
SWMTKN-1-621hdy7u66x81s8nnvq45ce7hv665sdntyr5mhv6apsw7t
b2tt-626ezmw641rg04hr67cgoqjk0 192.168.0.13:2377

ssh-keygen


After lunch

*  /

The top-level directory is the root filesystem and contains all of the files required to boot the operating system before other filesystems are mounted, as well as the files required to boot the other filesystems. After boot, all of the other filesystems are mounted at standard mount points as subdirectories of the root.

* /bin
Contains essential command binaries.

* /boot
Consists of the static bootloader, kernel executable, and files required to boot the Linux OS.

* /dev
Contains device files to facilitate access to every hardware device attached to the system.

* /etc
Local system configuration files. Configuration files for installed applications may be saved here as well.

* /home
Each user on the system has a subdirectory here for storage.

* /lib
Chored library files that are required for custom boot.

* /mnt
Temporary mount point for regular filesystems.

* /opt
Optional files such as third-party tools can be saved here.

* /root
The home directory for the root user.

* /sbin
This directory contains executables used for system administration (bi system files).

* /tmp
The operating system and many programs use this directory to store temporary files. This directory is generally cleared upon system boot and may be deleted at other times without any warning.

Day 5

After creating Swarm:

docker network create --driver overlay vote 

docker network ls

docker node ls

docker service create --network vote --name voteapp --replicas 6 -p 8080:80 docker/example-voting-app-vote

docker service ls 

docker service ps voteapp 

docker run --name supergrok -d jpetazzo/supergrok 

docker logs supergrok

docker service create --name redis --network vote redis 

docker service ls



docker service create --name redis --network vote redis 

docker service ls