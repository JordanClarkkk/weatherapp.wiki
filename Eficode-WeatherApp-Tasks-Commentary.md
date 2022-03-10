# DOCKER

## What I did

1. Updated the API key in the 'appid' constant

2. Updated the 'port' constant in the backend/index.js file as well as updating the port settings in webpack.config.js to be consistent

3. Created a simple Dockerfile for both the backend and frontend (specifying directory, caching packages, specifying and exposing ports and specifying commands)

4. Built the images

5. Ran the images as containers

6. Stopped the containers

7. Created a volume called 'weatherapp' using 
```
docker volume create
```
8. Check that the volume was created using 
```
docker volume list
```

9. Created a docker-compose file which allowed me to run the frontend and backend containers simultaneously, while mounting the weatherapp volume using
```
docker-compose up
```

10. The app works perfectly. Can check by running localhost:8080/api/weather and reading the JSON returned, as well as localhost:8081 to see the returned img and verifying the API call is working

10. Created a new file called 'docker-compose-with-reloading' which should override the service we want to reload, enabling hot reload. I first pulled the service from dockerhub using
```
docker pull apogiatzis/livereloading

```
11. Run the docker-compose files and enable live reload
```
docker-compose -f docker-compose.yml -f docker-compose-with-reloading.yml up
```

## Challenges I encountered

1. Before I used docker-compose, I was trying to manually mount volumes using 
```
--mount
```
It took me a while to figure out the path to the volumes (/var/lib/docker/volumes/nameOfVolume).

2. I knew Docker compose could handle the creation of volumes, however, on my Windows machine, the default config. was not working. So, as a workaround, my README shows that you should create the volume before running docker-compose, but when doing this I had to tell docker-compose to look for an already created volume, using:
```
external: true
```

3. I was unable to get the live reload to actually work. On my browser, when I load the app, I receive a message in the console 'Live Reloading Enabled'. However, when I make changes to the code, nothing happens.

When I checked, I realised that my docker-compose files were not actually mounting the volume to the containers, and so I altered it and managed to get it mounting. I thought this would solve the problem. Unfortunately, it didn't. I have tried several different methods of solving this, but haven't managed to figure it out, yet.

# CLOUD (AWS)

## What I did

1. Set up an AWS account 

2. Installed AWS CLI 

3. Created a new user on AWS IAM Management Console, with programmatic access

4. Configured the user permissions (EC2, ECR and ECS access)

5. Configured AWS
```
aws configure
```
Input Access Key, Secret Access Key, Region etc.

6. Logged into ECR, with my region and account ID
```
docker login -u AWS -p $(aws ecr get-login-password --region eu-north-1) 413895504975.dkr.ecr.eu-north-1.amazonaws.com
```
7. Created a repository in Amazon Container Services called 'weatherapp'

8. Tagging my backend and front end Docker images and specifying the repo that I want to associate them with
```
docker tag weatherapp_backend:latest 413895504975.dkr.ecr.eu-north-1.amazonaws.com/weatherapp:latest
```

9. 
```
docker tag weatherapp_frontend:latest 413895504975.dkr.ecr.eu-north-1.amazonaws.com/weatherapp:latest
```
10. Pushing to the repo
```
docker push 413895504975.dkr.ecr.eu-north-1.amazonaws.com/weatherapp:latest
```
11. Check inside the repo and ensuring both images have been pushed

12. Created a cluster in ECS console with the settings:

* EC2 Linux + Networking
##### Instance Configuration
* Defined cluster name
* Provisioning Model: On-demand instance
* EC2 instance type: t3a.micro
* No. of instances: 1
* ECS Ami ID: Amazon Linux 2 AMI
* Root EBS Volume Size (GiB): 30
* Key Pair: None

##### Networking
* VPC: Default
* Subnet: First default option
* Auto assign public IP: Enabled
* Security group: Default

##### Container instance IAM role
* Create new role

13. Clicked 'Create'

14. The cluster was created successfully with one ECS instance

15. Create a new task definition with settings:

* EC2

##### Configure task and container definitions
* Task Definition Name: test
* Task Role: None
* Network Mode: <default>

##### Task execution IAM role
* Task execution role: You are giving permission to ECS to create and use ecsTaskExecutionRole
* Task memory: 256
* Task CPU (unit): 1 vCPU

##### Container Definitions
Added 2 containers, one for backend and one for frontend:
* Container name: BACKEND
* Image: _Copied relevant URI from repo_
* Enabled private repository authentication
* Mapped the ports to match image

* Container name: FRONTEND
* Image: _Copied relevant URI from repo_
* Enabled private repository authentication
* Mapped the ports to match image

##### Volumes

* Add volume with settings: 

<img width="960" alt="2022-03-09 (8)" src="https://user-images.githubusercontent.com/93591436/157439602-d2d36d23-ab9d-493c-8f76-b919cb3e9325.png">

16. Created Task Definition Successfully

17. Run Task by selecting the appropriate task and running it with the default settings

18. Now, the app loaded in ECR as the Docker image was deployed to the machine successfully

![image](https://user-images.githubusercontent.com/93591436/157440214-2a7bfec0-047f-46a3-99a8-cf84c90e8dd2.png)

19. Edited the inbound security rules to allow public access:

![image](https://user-images.githubusercontent.com/93591436/157440426-fec0a91f-5677-4e51-9751-172592afde66.png)

20. Everything seems to be working:

![image](https://user-images.githubusercontent.com/93591436/157440859-01cedf40-e489-4ff3-81d6-64d6d14284ec.png)

21. However, I am unable to open the app through the Public IPv4, no matter what I try

## Challenges I encountered

1. Being unable to run the app in the cloud, despite all of the configuration above, and the app working locally. When I opened the IP given by AWS, it refused connection 

2. Using the AWS system in general was pretty difficult for the first time and I found their official documentation to be verbose and difficult to understand as a new user

# Ansible

As I use Windows, the easiest way I found to use Ansible was via a virtual Ubuntu machine. Because of this I had to do a few extra steps in order to connect to the virtual machine:

1. Created an SSH key on my windows machine, using:
```
ssh-keygen
```

2. Installed SSH on Ubuntu:
```
sudo apt install openssh-server #Installs SSH
sudo ufw allow ssh              #Enables SSH access on firewall
```

3. Copied the generated public key to Ubuntu
```
.ssh/authorized_keys
```
Now, Ansible could connect to Ubuntu.

## What I did

1. After researching the playbook format etc., I then started with the Docker install playbook.

2. I started by defining the hosts in my etc/ansible/hosts file
```
[docker]
172.23.71.231
```

3. Add variable to the hosts file
```
[docker:vars]
ansible_user=type-username-here
ansible_password=password-here
ansible_become_passowrd=become-password-here
```

4. Now, I could define the hosts in the playbook:
```
- hosts: docker 
  become: true
  tasks:
```

5. I then defined all of my plays in ansible, from install to gpg keys and adding handlers.

6. Once I had written the Ansible playbook, I ran it to check that it worked by using
```
ansible-playbook docker-install.yml kK
```

7. Everything was successful, so I started on the playbook to run the weatherapp.

8. As Docker was installed and the repo was already cloned and setup in a way that allowed docker-compose to do all of the hard work, I simply only needed one Ansible.builtin.command:
```
docker-compose -f docker-compose.yml -f docker-compose-with-reloading.yml up
```

## Challenges I encountered

1. Whilst I found Ansible to be straightforward syntaxwise, I struggled to get it working on my Windows machine, hence the initial Ubuntu steps detailed above. However, I did these steps AFTER I had written the playbooks

2. In order to test my work, I had to send my Ansible playbook to a friend who has a Mac and he said everything worked. Then, he helped me with the set up of Ubuntu, so I could run Ansible myself

2. The indentation/format is so specific that it caused a few simple errors


Overall, I have found these tasks to be very challenging. However, I have thoroughly enjoyed using and learning these new technologies and methods of working. I hope this commentary was not too long! 

Thanks for your time! 👍 😄 