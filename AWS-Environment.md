# **AWS Environment**

## **AWS setup**

### **AWS Certificate Manager**
1. Choose the same region the environment is created
2. Request
#### **Request certificate**
1. Certificate type = Request a public certificate
#### **Request public certificate**
1. Domains names:
    * Fully qualified domain name = *.casto.tech
#### **Validation method***
1. [x] DNS validation - recommended
#### **Key algorithm ***
1. [x] RSA 2048



### **Elastic Beanstalk** ![Elastic Beanstalk](https://img.shields.io/badge/AWS-Elastic%20Beanstalk-success?logo=amazon-aws)

_This is the initial setup_

#### **Create application:**
*  `Create application`
#### **Configure Environment:**
*  <ins>Environment tier:</ins> 
    * Web server environment
*  <ins>Application information:</ins>
    * Application name = qog-test-flask-6
*  <ins>Environment information:</ins>
    * Environment name = Qog-test-flask-6-env
    * Domain = prod-{{co}}-{{app}}-test (LEAVE BLANK) 1st run is leaving blank
*  <ins>Platform:</ins>
    * Platform type = Managed platform
    * Platform = Python
    * Platform branch = Python 3.11 running on 64bit Amazon Linux 2023
    * Platform version = 4.3.0 (Recommended)
*  <ins>Application code:</ins>
    * Sample Application
<BR>
    * Upload your code
    * Version label = "Ver-"
    * Public S3 URL = https://{{bucket_name}}.s3.amazonaws.com/{{applicationname}}.zip 
*  <ins>Presets</ins>
    * Custom configuration (NO)
    * Single instance (free tier eligible)

#### **Configure Service Access:**
*  <ins>Service access:</ins>
    * Service role = Use an existing service role
    * Existing service roles = aws-elasticbeanstalk-service-role
    * EC2 key pair = ec2_key_pair
    * EC2 instance profile = ebs3

#### **Set up networking, database, and tags**
*  <ins>Virtual Private Cloud (VPC):</ins> = vpc-@@@@@@@@@@@ | (111.11.0.0/16) 1st run is going to use the default VPC
*  <ins>Instance settings:</ins>
    * Public IP address:
        * [x] Activated
    * Instance subnets: Maybe N/A
        1. [x] Availability Zone = us-west-2a
           [x] Availability Zone = us-west-2b
#### **Database**
*  <ins>skip to Next section</ins>
#### **Configure instance traffic and scaling**
*  <ins>Instances:</ins>
    * Root volume (boot device)
        1. Root volume type = (Container default)
        2. Amazon CloudWatch monitoring = 5 minute
        3. Instance metadata service (IMDS):
            * [x] Deactivated 
        4. EC2 security groups
             * EC2 security groups
                 1. [x] default sg-@@@@@@@@@@@@@@@@
                 2. [x] awseb-e-@@@@@@@@@@-stack-AWSEBSSecurityGroup sg-@@@@@@@@@@@@@@@@
*  <ins>Capacity:</ins>
    * Auto scaling group:
        1. Environment type = Load balanced
        2. Instances = 
            * 1 = min
            * 1 = max
        3. Fleet composition = On-Demand instances
        4. Maximum spot price = Default
        5. Architecture = x86_64
        6. Instance types = t3.small
        7. AMI ID = ami-@@@@@@@@@@@@@@@
        8. Availability Zones = Any
        9. Scaling cooldown = 360 seconds
        10. Scaling triggers:
            - Metric: NetworkOut
            - Statistic: Average
            - Unit: Bytes
            - Period: 5 Min
            - Breach duration: 5 min
            - Upper threshold: 6000000
            - Scale up increment: 1
            - Lower threshold: 2000000
            - Scale down increment: -1
*  <ins>Load balancer network settings:</ins>
    * Visibility = Public
    * Load balancer subnets
        1. [x] Availability Zone = us-west-2c
        1. [x] Availability Zone = us-west-2b
*  <ins>Load Balancer Type:</ins>
    * Application load balancer
    * Dedicated
*  <ins>Listeners:</ins>
    * Add Listener
        - Add listener
            1. Listener port = 443
            2. Listener protocol = HTTPS
            3. SSL certificate = *.{{co}}.tech - @@@@@@@-@@@@@-@@@@@-@@@@@@-@@@@@@@@@@@@@@@
            4. SSL policy = ELBSSecurityPolicy-TLS13-1-2-2021-06
            5. Default process = default
            6. Listener port = 80
            7. Listener protocol = HTTP
            8. Default process = default
*  <ins>Processes:</ins>
    * Add process
        - Add process
            1. Name: default
            2. Port: 80
            3. Protocol: HTTP
            4. Health check
                1. HTTP code: 200
                2. Path: /
                3. Timeout: 5 seconds
                4. Interval: 15 seconds
                5. HTTP code: 200
                6. Unhealthy threshold: 5 requests
                7. Healthy threshold: 3 requests
                8. Deregistration delay: 20 seconds 
        - Add process
            1. Name: secure
            2. Port: 443
            3. Protocol: HTTPS
            4. Health check
                1. HTTP code: 200
                2. Path: /
                3. Timeout: 5 seconds
                4. Interval: 15 seconds
                5. HTTP code: 200
                6. Unhealthy threshold: 5 requests
                7. Healthy threshold: 3 requests
                8. Deregistration delay: 20 seconds
*  <ins>Log files access:</ins>
    * Store logs:
        - [x] Enabled
    * S3 Bucket = elasticbeanstalk-us-west-2-@@@@@@@@@@@@
*  <ins>Monitoring:</ins>
    * Health reporting: Enhanced
    * CloudWatch Custom Metrics - Instance: InstanceHealth
    * CloudWatch Custom Metrics - Environment: InstancesWarning
*  <ins>Managed platform updates:</ins>
    * Managed updates: 
        - [x] Activated
    * Weekly update window:
        - Sunday at 10:00 UTC <!-- Sunday at 10:00pm Pacific Time -->
    * Update level: Minor and patch
    * Instance replacement: 
        - [x] Activated
*  <ins>Rolling updates and deployments:</ins>
    * Deployment policy: All at once
    * Batch size type: Percentage
    * Rolling update type: Deactivated 
    * Ignore health check: False
    * Health threshold: OK 
    * Command timeout: 600 seconds
*  <ins>Platform software:</ins>
    * Proxy server: Nginx
    * Environment properties
        - Name: PYTHONPATH
        - Value: /var/app/venv/staging-LQM1lest/bin