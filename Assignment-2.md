## Milestones  
* Dockerized all Microservices 
* CI/CD Through Jenkins
* Kubernetes Master-Slave integration
* Load Testing using JMeter
* UI Changes

***

Our first step was to create dockerized versions of each micro-service. After that, we integrated all micro services to be continuously deployed using Jenkins 
Thus, Jenkins provided continuous deployment by pushing every new git commit into docker hub ( docker registry) 
Continuous deployment was achieved via ssh-ing into our kubectl pod through the jenkins pipeline.
Each new build inside docker hub deploys the image into Kubernetes cluster.

## Architecture 
![Architecture](https://github.com/airavata-courses/Brogrammers/blob/master/Figure_A2.png)

***
## Flow
* Push commit to github repository 
* Trigger to jenkins job to build the jenkins file 
* Runs preliminary tests
* If passed, publish to docker hub 
* Build Kubernetes pods from docker hub

***
## Getting Started

Deploy Open Stack API 
First, make sure you have cloned the project are in the Brogrammers directory. Now, we will start the project setup sequentially.
If you'd like to follow the steps through Horizon, please visit  this link  [this link](https://iujetstream.atlassian.net/wiki/spaces/JWT/pages/44826638/Using+the+OpenStack+Horizon+GUI+Interface)for directions. Here's the list of commands to follow for command line : 

1. Create a security group that will enable inbound ping & SSH:  
`openstack security group create --description "ssh & icmp enabled" Brogrammers-group`  
`openstack security group rule create --protocol tcp --dst-port 22:22 --remote-ip 0.0.0.0/0 Brogrammers-group`  
`openstack security group rule create --protocol icmp Brogrammers-group`  
If you have an SSH key upload id_rsa & id_rsa.pub to nova : `cd ~/.ssh`  
`openstack keypair create --public-key id_rsa.pub key_re`  



* Our Website is Deployed at : http://149.165.170.140:30030/
* Gateway: 
* Session Management : 
* User Management :
* Data Retrieval :
* Post Analysis :
* Model Execution:
  
## Test Jenkins Trigger

1. Access our Jenkins 
* http://149.165.170.152:8080/
* Username : brogrammer 
* Passsword : brogrammer 

2. Test deployment on commit. Commit to any of the following branches and monitor deployment on Jenkins dashboard. 
* Dockerized-Gateway-API
* Dockerized-Front-End
* Dockerized-Data-Retrieval
* Dockerized-Session-Management
* Dockerized-User-Management
* Dockerized_Post_Analysis
* Dockerized_Model_execution

