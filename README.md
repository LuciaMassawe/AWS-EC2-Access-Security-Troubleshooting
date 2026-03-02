# AWS-EC2-Access-Security-Troubleshooting
This project demonstrates deploying a secure AWS EC2 instance with controlled SSH access using IAM users, key pairs, and security groups. It includes simulating and resolving SSH connectivity issues caused by network misconfiguration, showcasing hands-on skills in AWS identity management, network security, and troubleshooting.

**Project Goals**

- Create an IAM user with least privilege permissions for EC2 access.
- Generate and securely manage EC2 key pairs for SSH authentication.
- Configure security groups to restrict SSH access to a specific IP address.
- Launch an EC2 instance with proper access controls.
- Simulate SSH access failure by modifying security group rules.
- Troubleshoot and restore SSH connectivity by correcting security group settings.

**Technologies & Services Used**
- Amazon EC2  
- Security Groups  
- SSH Key Pairs  
- AWS Management Console  
- SSH Client  

**Steps and Implementation**
1. **IAM User Creation**  
   Created a dedicated IAM user with permissions scoped to EC2 instance management and key pair usage.

2. **Key Pair Creation**  
   Generated an EC2 key pair (`Project1-key.pem`) and secured its permissions locally using `chmod 400`.

3. **Security Group Configuration**  
   Created a security group (`Project1-SG`) allowing inbound SSH (port 22) traffic only from my IP address.

4. **EC2 Instance Launch**  
   Launched an Amazon Linux EC2 instance using the created key pair and security group.

5. **SSH Access Verification**  
   Successfully connected to the EC2 instance using SSH and the private key.

6. **Network Issue Simulation**  
   Modified the security group to block SSH access by removing the inbound rule.

7. **Troubleshooting & Resolution**  
   Diagnosed SSH connection failures due to security group misconfiguration, restored the inbound SSH rule, and regained access.

**Outcomes & Learnings**
- Demonstrated understanding of AWS IAM user creation and permission management.
- Practiced secure key pair handling and SSH connection management.
- Gained hands-on experience with EC2 security group configuration.
- Developed troubleshooting skills by simulating and resolving network access issues.
- Reinforced AWS best practices for secure infrastructure deployment.

[Project 1.docx](https://github.com/user-attachments/files/25690995/Project.1.docx)





