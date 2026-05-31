# CodeAlpha DevOps Internship — Task 2
## Jenkins Remoting Project on AWS EC2

### Architecture
- Jenkins Master: AWS EC2 (54.159.251.202:8080)
- Jenkins Agent: AWS EC2 (52.204.225.53)

### What was built
1. Launched Jenkins Master EC2 via AWS CLI
2. Installed Java 21 and Jenkins 2.555.2
3. Launched Agent EC2 (reused Task 4 instance)
4. Generated SSH key pair on Master
5. Connected Agent to Master via SSH Remoting
6. Created and ran a job remotely on the Agent
7. Verified distributed build working

### Tools Used
- Jenkins 2.555.2
- Java 21
- AWS EC2 x2
- AWS CLI
- SSH Remoting
- Ubuntu 22.04
