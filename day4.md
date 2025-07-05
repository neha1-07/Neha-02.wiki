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



docker service create --name redis --network vote redis 

docker service ls