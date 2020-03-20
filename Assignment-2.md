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

* Push commit to github repository 
* Trigger to jenkins job to build the jenkins file 
* Runs preliminary tests
* If passed, publish to docker hub 
* Build Kubernetes pods from docker hub

***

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

