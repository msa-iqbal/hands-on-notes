# Deploy a Node.js Application to AWS

Amazon Web Services (AWS) provides cloud infrastructure for deploying, running, and scaling Node.js applications.

This guide demonstrates how to deploy a Node.js application to an Ubuntu EC2 instance and expose it through Nginx.

The deployment uses:

* **Amazon EC2:** Hosts the Node.js application.
* **AWS IAM:** Controls access to AWS resources.
* **Security Groups:** Restrict network traffic.
* **Ubuntu Server:** Provides the application runtime environment.
* **Node.js and npm:** Run and manage the application.
* **Nginx:** Acts as a reverse proxy.
* **systemd:** Manages the application process.
* **Route 53 or another DNS provider:** Maps a domain to the server.
* **Certbot:** Configures HTTPS with Let's Encrypt.

By the end, the application will be accessible through a public domain or EC2 public IP address.

# 🗁 Deployment Architecture

The application runs on an EC2 instance. Nginx accepts incoming HTTP and HTTPS traffic and forwards application requests to the Node.js process listening on a local port.

```mermaid
flowchart TD
    A[User Browser] --> B[DNS]
    B --> C[AWS Security Group]
    C --> D[Nginx Reverse Proxy]
    D --> E[Node.js Application]
    E --> F[Application Data]
    G[systemd] --> E
    H[AWS IAM Instance Role] --> E
    I[CloudWatch Monitoring] --> J[EC2 Instance]
```

### 🖆 Request Flow

1. A user opens the application domain.
2. DNS resolves the domain to the EC2 public address.
3. The AWS security group allows the required inbound traffic.
4. Nginx receives the HTTP or HTTPS request.
5. Nginx forwards the request to the Node.js application.
6. Node.js processes the request and returns a response.
7. Nginx sends the response to the browser.

# 🗁 Prerequisites

Prepare the following:

* An AWS account.
* An IAM identity with permission to create and manage the required resources.
* AWS CLI installed on your workstation.
* An existing Node.js application.
* A Git repository containing the application.
* Basic knowledge of Linux, SSH, DNS, and HTTP.
* A domain name if you want to configure a custom domain.

Verify your local tools:

```bash
aws --version
git --version
ssh -V
```

Install the AWS CLI using the official AWS installation instructions if it is not already available.

# 🗁 Prepare the Node.js Application

The deployment process assumes an application with a structure similar to:

```text
node-app/
├── src/
│   └── server.js
├── package.json
├── package-lock.json
├── .gitignore
└── README.md
```

Example `package.json`:

```json
{
  "name": "node-app",
  "version": "1.0.0",
  "private": true,
  "main": "src/server.js",
  "scripts": {
    "start": "node src/server.js"
  },
  "dependencies": {
    "express": "^5.0.0"
  }
}
```

The exact dependencies and scripts depend on your application. Commit the lockfile so the server can install reproducible dependency versions.

### 🖆 Create an Express Application

Example `src/server.js`:

```javascript
const express = require("express");

const app = express();

const PORT = process.env.PORT || 3000;

app.use(express.json());

app.get("/", (req, res) => {
  res.send("Node.js application deployed on AWS EC2");
});

app.get("/health", (req, res) => {
  res.status(200).json({
    status: "ok",
    service: "node-app"
  });
});

app.listen(PORT, "127.0.0.1", () => {
  console.log(`Application listening on port ${PORT}`);
});
```

The application listens on the loopback interface because Nginx runs on the same EC2 instance and forwards requests locally.

For applications running behind a reverse proxy, configure Express proxy handling carefully when the application needs the original client IP address or HTTPS protocol information.

### 🖆 Test Locally

Install dependencies:

```bash
npm install
```

Start the application:

```bash
npm start
```

Test the endpoints:

```bash
curl http://127.0.0.1:3000/
curl http://127.0.0.1:3000/health
```

Expected health response:

```json
{
  "status": "ok",
  "service": "node-app"
}
```

Commit and push the application to your Git repository.

```bash
git add .
git commit -m "Prepare application for AWS deployment"
git push origin main
```

# 🗁 Configure AWS CLI

Configure an AWS CLI profile using your organization's approved authentication method.

For IAM Identity Center or other supported federated access, use the appropriate AWS CLI login workflow.

For a basic named profile:

```bash
aws configure --profile deployment
```

The interactive configuration requests:

* Access key ID.
* Secret access key.
* Default AWS Region.
* Default output format.

Prefer short-lived credentials and federated authentication over long-lived IAM user access keys whenever possible.

Never commit AWS credentials to a repository or place them inside application source code.

Set the profile for the current terminal session:

```bash
export AWS_PROFILE=deployment
```

Set the deployment region:

```bash
export AWS_DEFAULT_REGION=ap-southeast-1
```

Replace the example region with the region where you intend to deploy.

Verify the authenticated identity:

```bash
aws sts get-caller-identity
```

The command returns information about the AWS account and the identity used by the CLI.

# 🗁 Choose an AWS Region

AWS resources are created in specific regions.

List available regions:

```bash
aws ec2 describe-regions \
  --query "Regions[].RegionName" \
  --output table
```

Choose a region based on:

* User and application latency.
* Service availability.
* Data residency requirements.
* Pricing.
* Organizational policies.
* Availability of required instance types.

For this example, use:

```bash
export AWS_DEFAULT_REGION=ap-southeast-1
```

The examples below use this region consistently unless explicitly stated otherwise.

# 🗁 Create an EC2 Key Pair

An EC2 key pair can be used for SSH authentication when connecting to a Linux instance.

Create a key pair:

```bash
aws ec2 create-key-pair \
  --key-name node-app-key \
  --query "KeyMaterial" \
  --output text > node-app-key.pem
```

Set restrictive file permissions:

```bash
chmod 400 node-app-key.pem
```

Store the private key securely. Do not commit it to Git or share it with unauthorized users.

Verify that the key pair exists:

```bash
aws ec2 describe-key-pairs \
  --key-names node-app-key
```

If your organization uses AWS Systems Manager Session Manager, you can use it as an alternative to SSH and avoid managing inbound SSH access.

# 🗁 Create a Security Group

A security group acts as a virtual firewall for an EC2 instance.

The example requires:

| Port | Protocol | Purpose | Access |
|---|---|---|---|
| 22 | TCP | SSH administration | Trusted administrator IP only, if SSH is used |
| 80 | TCP | HTTP | Public |
| 443 | TCP | HTTPS | Public |
| 3000 | TCP | Node.js application | Not publicly exposed |

Create a security group:

```bash
aws ec2 create-security-group \
  --group-name node-app-sg \
  --description "Security group for Node.js application"
```

Capture its ID:

```bash
SG_ID=$(aws ec2 describe-security-groups \
  --group-names node-app-sg \
  --query "SecurityGroups[0].GroupId" \
  --output text)

echo "$SG_ID"
```

Allow SSH only from your trusted public IP address:

```bash
aws ec2 authorize-security-group-ingress \
  --group-id "$SG_ID" \
  --protocol tcp \
  --port 22 \
  --cidr YOUR_PUBLIC_IP/32
```

Replace `YOUR_PUBLIC_IP` with your actual public IPv4 address.

Allow HTTP:

```bash
aws ec2 authorize-security-group-ingress \
  --group-id "$SG_ID" \
  --protocol tcp \
  --port 80 \
  --cidr 0.0.0.0/0
```

Allow HTTPS:

```bash
aws ec2 authorize-security-group-ingress \
  --group-id "$SG_ID" \
  --protocol tcp \
  --port 443 \
  --cidr 0.0.0.0/0
```

For IPv6-enabled deployments, configure appropriate IPv6 ingress rules as well.

Do not expose the Node.js application port publicly. Nginx should be the public entry point.

### 🖆 Verify Security Group Rules

```bash
aws ec2 describe-security-groups \
  --group-ids "$SG_ID"
```

Review the inbound rules and confirm that administrative access is restricted.

# 🗁 Create an IAM Instance Role

Applications running on EC2 should use an IAM role instead of embedding AWS access keys in application configuration.

An instance role provides temporary credentials to applications through the EC2 instance metadata service.

For a basic application that does not access other AWS services, additional permissions may not be necessary.

If the application needs access to S3, SQS, Secrets Manager, or another AWS service, create a dedicated least-privilege policy and attach it to the instance role.

The general relationship is:

```mermaid
flowchart TD
    A[IAM Policy] --> B[IAM Role]
    B --> C[EC2 Instance Profile]
    C --> D[EC2 Instance]
    D --> E[Node.js Application]
    E --> F[AWS Service]
```

The instance profile is the mechanism through which the IAM role is associated with the EC2 instance.

Do not attach broad administrator permissions to the application role.

# 🗁 Launch an EC2 Instance

Choose an appropriate Ubuntu Server AMI and instance type.

List available Ubuntu images using AWS Systems Manager public parameters or the official Ubuntu AMI information published by Canonical.

For example, retrieve a current Ubuntu Server 24.04 LTS AMI ID from the public parameter:

```bash
AMI_ID=$(aws ssm get-parameter \
  --name /aws/service/canonical/ubuntu/server/24.04/stable/current/amd64/hvm/ebs-gp3/ami-id \
  --query "Parameter.Value" \
  --output text)

echo "$AMI_ID"
```

The parameter returns the current AMI ID for the selected region and architecture.

Choose an instance type based on application requirements. A small general-purpose instance may be sufficient for testing, but production sizing should be based on measured CPU, memory, and network requirements.

Launch the instance:

```bash
INSTANCE_ID=$(aws ec2 run-instances \
  --image-id "$AMI_ID" \
  --instance-type t3.micro \
  --key-name node-app-key \
  --security-group-ids "$SG_ID" \
  --tag-specifications \
    'ResourceType=instance,Tags=[{Key=Name,Value=node-app-server},{Key=Environment,Value=production}]' \
  --query "Instances[0].InstanceId" \
  --output text)

echo "$INSTANCE_ID"
```

This command assumes the default VPC and subnet configuration are suitable for the deployment. For production, explicitly select a subnet, network configuration, storage configuration, and IAM instance profile.

If the application requires AWS API access, add the instance profile to the launch configuration using the `--iam-instance-profile` option.

### 🖆 Wait for Instance Readiness

Wait until the instance reaches the running state:

```bash
aws ec2 wait instance-running \
  --instance-ids "$INSTANCE_ID"
```

Wait for EC2 status checks:

```bash
aws ec2 wait instance-status-ok \
  --instance-ids "$INSTANCE_ID"
```

Retrieve the public IP address:

```bash
PUBLIC_IP=$(aws ec2 describe-instances \
  --instance-ids "$INSTANCE_ID" \
  --query "Reservations[0].Instances[0].PublicIpAddress" \
  --output text)

echo "$PUBLIC_IP"
```

A public IPv4 address requires an appropriate public subnet and internet connectivity. If no public IP is assigned, use a supported private access method such as Systems Manager Session Manager or a bastion host.

# 🗁 Connect to the EC2 Instance

Connect using SSH:

```bash
ssh -i node-app-key.pem ubuntu@"$PUBLIC_IP"
```

The default username for Ubuntu EC2 images is generally `ubuntu`.

Update the operating system:

```bash
sudo apt update
sudo apt upgrade -y
```

Install common utilities:

```bash
sudo apt install -y \
  curl \
  git \
  unzip \
  ca-certificates
```

# 🗁 Install Node.js

Use an appropriate supported Node.js LTS release.

One approach is to install Node.js from the official NodeSource distribution repository.

For example:

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x \
  | sudo -E bash -

sudo apt install -y nodejs
```

Verify the installation:

```bash
node --version
npm --version
```

For reproducible environments, pin the intended Node.js major version and use a controlled installation process. You can also install Node.js through a version manager when appropriate.

# 🗁 Create a Deployment User

Avoid running the application as the root user.

Create a dedicated system user:

```bash
sudo adduser \
  --system \
  --group \
  --home /opt/node-app \
  --shell /usr/sbin/nologin \
  nodeapp
```

Create the application directory:

```bash
sudo mkdir -p /var/www/node-app
```

Assign ownership:

```bash
sudo chown -R nodeapp:nodeapp /var/www/node-app
```

The deployment user and application service user can be separated further in more advanced environments. For this basic example, the application runs under `nodeapp`.

# 🗁 Deploy the Node.js Application

### 🖆 Clone the Git Repository

Switch to the application directory:

```bash
cd /var/www/node-app
```

Clone the repository:

```bash
sudo -u nodeapp git clone \
  https://github.com/USERNAME/REPOSITORY.git \
  .
```

Replace the repository URL with your own repository.

For a private repository, configure secure authentication using a suitable deployment credential or CI/CD workflow. Avoid embedding personal access tokens in clone URLs or shell history.

### 🖆 Install Production Dependencies

Install dependencies:

```bash
sudo -u nodeapp npm ci --omit=dev
```

`npm ci` installs dependencies from the lockfile and is suitable for repeatable deployments.

If the application requires a build step, install the necessary build dependencies and run the build process before starting the production service.

For example:

```bash
sudo -u nodeapp npm ci
sudo -u nodeapp npm run build
sudo -u nodeapp npm prune --omit=dev
```

The exact commands depend on the application's framework and build scripts.

### 🖆 Configure Environment Variables

Create a production environment file:

```bash
sudo nano /etc/node-app.env
```

Example:

```dotenv
NODE_ENV=production
PORT=3000

DATABASE_URL=replace-with-secure-database-connection
```

Restrict access:

```bash
sudo chown root:nodeapp /etc/node-app.env
sudo chmod 640 /etc/node-app.env
```

Do not store production secrets in Git.

For production workloads, use AWS Secrets Manager or Systems Manager Parameter Store with a dedicated IAM role and controlled secret retrieval.

# 🗁 Configure systemd

systemd manages the application as a Linux service.

Create the service file:

```bash
sudo nano /etc/systemd/system/node-app.service
```

Add:

```ini
[Unit]
Description=Node.js Application
Documentation=https://nodejs.org/
After=network.target

[Service]
Type=simple
User=nodeapp
Group=nodeapp
WorkingDirectory=/var/www/node-app
EnvironmentFile=/etc/node-app.env
ExecStart=/usr/bin/node /var/www/node-app/src/server.js
Restart=always
RestartSec=5
KillSignal=SIGTERM
TimeoutStopSec=30

[Install]
WantedBy=multi-user.target
```

Adjust the `ExecStart` path to match your application entry point.

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Enable the service at boot:

```bash
sudo systemctl enable node-app
```

Start the application:

```bash
sudo systemctl start node-app
```

Check service status:

```bash
sudo systemctl status node-app
```

View application logs:

```bash
sudo journalctl -u node-app -f
```

The application should now be listening on port `3000` on the loopback interface.

Test locally:

```bash
curl http://127.0.0.1:3000/health
```

# 🗁 Install and Configure Nginx

Nginx acts as a reverse proxy between internet users and the Node.js application.

Install Nginx:

```bash
sudo apt install -y nginx
```

Start and enable the service:

```bash
sudo systemctl enable nginx
sudo systemctl start nginx
```

Check the service:

```bash
sudo systemctl status nginx
```

### 🖆 Create an Nginx Server Block

Create a configuration file:

```bash
sudo nano /etc/nginx/sites-available/node-app
```

Add:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name example.com www.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

Replace `example.com` and `www.example.com` with your domain.

If you are testing without a domain, use the EC2 public IP in the server configuration or temporarily use a default server block.

Enable the configuration:

```bash
sudo ln -s \
  /etc/nginx/sites-available/node-app \
  /etc/nginx/sites-enabled/node-app
```

Optionally remove the default site if it conflicts with your intended configuration:

```bash
sudo rm -f /etc/nginx/sites-enabled/default
```

Test the Nginx configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

### 🖆 Verify Reverse Proxy

Test from the EC2 instance:

```bash
curl -I http://127.0.0.1
```

Test from your workstation:

```bash
curl -I http://"$PUBLIC_IP"
```

If the domain is already configured, test:

```bash
curl -I http://example.com
```

The response should come from the Nginx reverse proxy.

# 🗁 Configure Domain DNS

If you own a domain, configure its DNS records to point to the EC2 instance.

An EC2 public IP address can change after an instance is stopped and started. For a stable public IPv4 address, allocate and associate an Elastic IP address.

### 🖆 Allocate an Elastic IP

Allocate an address:

```bash
ALLOCATION_ID=$(aws ec2 allocate-address \
  --domain vpc \
  --query "AllocationId" \
  --output text)

echo "$ALLOCATION_ID"
```

Associate it with the instance:

```bash
aws ec2 associate-address \
  --instance-id "$INSTANCE_ID" \
  --allocation-id "$ALLOCATION_ID"
```

Retrieve the Elastic IP:

```bash
ELASTIC_IP=$(aws ec2 describe-addresses \
  --allocation-ids "$ALLOCATION_ID" \
  --query "Addresses[0].PublicIp" \
  --output text)

echo "$ELASTIC_IP"
```

Elastic IP addresses may incur charges depending on AWS pricing and usage. Release addresses when they are no longer required.

### 🖆 Configure DNS Records

At your DNS provider, create:

| Type | Name | Value |
|---|---|---|
| A | `@` | Elastic IP address |
| A | `www` | Elastic IP address |

DNS propagation can take time depending on TTL values and resolver caching.

Check DNS resolution:

```bash
dig example.com
```

Or:

```bash
nslookup example.com
```

# 🗁 Configure HTTPS with Let's Encrypt

HTTPS protects communication between users and the application.

Install Certbot and the Nginx plugin:

```bash
sudo apt install -y certbot python3-certbot-nginx
```

Request a certificate:

```bash
sudo certbot --nginx \
  -d example.com \
  -d www.example.com
```

Follow the interactive instructions to complete certificate issuance.

Certbot can configure Nginx to redirect HTTP traffic to HTTPS.

Verify the certificate:

```bash
sudo certbot certificates
```

Test automatic renewal:

```bash
sudo certbot renew --dry-run
```

Verify HTTPS:

```bash
curl -I https://example.com
```

A valid HTTPS deployment requires:

* DNS records pointing to the correct server.
* Inbound port 80 and 443 allowed by the security group.
* Nginx configured for the correct domain.
* A valid certificate.
* Working certificate renewal.

# 🗁 Configure AWS CloudWatch Monitoring

Amazon CloudWatch provides monitoring and logging capabilities for AWS resources.

EC2 automatically publishes basic instance metrics such as CPU utilization. More detailed operating-system metrics, application logs, and memory metrics require additional configuration.

### 🖆 Monitor EC2 Metrics

Open the AWS Management Console and navigate to:

```text
CloudWatch → Metrics → EC2
```

Useful metrics include:

* CPUUtilization.
* NetworkIn.
* NetworkOut.
* DiskReadBytes.
* DiskWriteBytes.
* StatusCheckFailed.

Configure alarms for important operational conditions.

Example: create a CPU utilization alarm:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name node-app-high-cpu \
  --alarm-description "Alert when EC2 CPU utilization exceeds 80 percent" \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value="$INSTANCE_ID" \
  --statistic Average \
  --period 300 \
  --evaluation-periods 2 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --treat-missing-data missing
```

To deliver alarm notifications, configure an Amazon SNS topic and associate it with the alarm using the `--alarm-actions` option.

### 🖆 Install the CloudWatch Agent

The CloudWatch Agent can collect additional system metrics and logs.

Its configuration can include:

* Memory utilization.
* Disk utilization.
* Disk I/O.
* Swap usage.
* Application logs.
* System logs.

Install the agent using the official AWS package for the operating system and architecture.

The agent requires an IAM instance role with the necessary CloudWatch permissions.

Configure and start the agent according to the AWS CloudWatch Agent documentation.

# 🗁 Configure Firewall on Ubuntu

AWS security groups control network access at the instance network interface level.

Ubuntu can also use UFW as a host-level firewall.

Check its status:

```bash
sudo ufw status
```

If enabling UFW, allow SSH before activating it when SSH is your access method:

```bash
sudo ufw allow from YOUR_PUBLIC_IP to any port 22 proto tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Enable the firewall:

```bash
sudo ufw enable
```

Verify the rules:

```bash
sudo ufw status verbose
```

Do not add a public rule for port `3000`. The Node.js application should remain accessible only through the local reverse proxy.

Ensure that host firewall rules and AWS security group rules are consistent.

# 🗁 Application Deployment Updates

When application code changes, deploy the new version using a controlled process.

For a simple Git-based deployment:

```bash
cd /var/www/node-app
```

Pull the latest code:

```bash
sudo -u nodeapp git pull origin main
```

Install dependencies:

```bash
sudo -u nodeapp npm ci --omit=dev
```

If the application requires a build:

```bash
sudo -u nodeapp npm ci
sudo -u nodeapp npm run build
sudo -u nodeapp npm prune --omit=dev
```

Restart the application:

```bash
sudo systemctl restart node-app
```

Verify the service:

```bash
sudo systemctl status node-app
```

Test the health endpoint:

```bash
curl http://127.0.0.1:3000/health
```

For production deployments, consider using versioned release directories and an atomic symlink switch instead of updating the live application directory in place.

A CI/CD pipeline can automate testing, artifact creation, deployment, health checks, and rollback.

# 🗁 Deployment Workflow

```mermaid
flowchart TD
    A[Developer Pushes Code] --> B[CI Pipeline]
    B --> C[Run Tests and Build]
    C --> D{Build Successful?}
    D -->|No| E[Report Failure]
    D -->|Yes| F[Prepare Deployment Artifact]
    F --> G[Connect to EC2]
    G --> H[Deploy Application]
    H --> I[Install Production Dependencies]
    I --> J[Restart systemd Service]
    J --> K[Run Health Check]
    K --> L{Healthy?}
    L -->|Yes| M[Deployment Successful]
    L -->|No| N[Rollback Previous Release]
```

# 🗁 Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| SSH connection timeout | Security group or routing issue | Verify inbound SSH access, subnet routing, and public IP |
| SSH permission denied | Incorrect key or username | Verify private key permissions and Ubuntu username |
| EC2 instance unreachable | Instance status or network configuration problem | Check EC2 status checks and network configuration |
| Application service fails | Incorrect entry point or missing dependencies | Inspect systemd logs and application configuration |
| Nginx returns 502 Bad Gateway | Node.js process is stopped or listening on the wrong address or port | Check systemd service and local application endpoint |
| Domain does not resolve | DNS record or propagation issue | Verify DNS records and resolver results |
| HTTPS certificate issuance fails | DNS or port 80 validation issue | Verify domain resolution and inbound HTTP access |
| Application cannot access AWS services | Missing IAM role or insufficient permissions | Verify instance profile and least-privilege policy |
| High CPU utilization | Application workload or inefficient code | Inspect process usage and CloudWatch metrics |
| Disk space exhausted | Logs, artifacts, or application data accumulating | Inspect disk usage and implement log rotation and retention |

### 🖆 Check Application Logs

```bash
sudo journalctl -u node-app -n 100
```

Follow logs:

```bash
sudo journalctl -u node-app -f
```

### 🖆 Check Nginx Logs

```bash
sudo tail -f /var/log/nginx/access.log
```

```bash
sudo tail -f /var/log/nginx/error.log
```

### 🖆 Check Service Status

```bash
sudo systemctl status node-app
sudo systemctl status nginx
```

### 🖆 Check Listening Ports

```bash
sudo ss -tulpn
```

### 🖆 Check Application Health

```bash
curl -v http://127.0.0.1:3000/health
```

### 🖆 Check Disk and Memory

```bash
df -h
free -h
```

# 🗁 Production Best Practices

### 🖆 Security

* Use IAM roles for application access to AWS services.
* Avoid long-lived credentials on EC2 instances.
* Restrict SSH access or use Systems Manager Session Manager.
* Keep security group rules minimal.
* Expose only required public ports.
* Use HTTPS for application traffic.
* Store secrets in AWS Secrets Manager or Systems Manager Parameter Store.
* Apply operating system and application security updates.
* Run Node.js applications as non-root users.
* Review IAM permissions and security group rules regularly.

### 🖆 Reliability

* Use Elastic IP or a load balancer when a stable endpoint is required.
* Configure systemd restart behavior.
* Monitor application health and EC2 status.
* Configure CloudWatch alarms and notifications.
* Back up important data and configuration.
* Test application recovery and rollback procedures.
* Use multiple Availability Zones for highly available architectures.

### 🖆 Scalability

A single EC2 instance is suitable for simple deployments and learning environments.

For production workloads requiring higher availability and scaling, consider:

* Application Load Balancer.
* EC2 Auto Scaling Groups.
* Multiple instances across Availability Zones.
* Amazon RDS for managed relational databases.
* Amazon ElastiCache for caching.
* Amazon S3 for object storage.
* AWS Systems Manager for fleet management.
* AWS CodeDeploy or another CI/CD deployment platform.

A scalable architecture may look like:

```mermaid
flowchart TD
    A[Users] --> B[Route 53]
    B --> C[Application Load Balancer]
    C --> D[EC2 Instance 1]
    C --> E[EC2 Instance 2]
    C --> F[EC2 Instance 3]
    D --> G[Managed Database]
    E --> G
    F --> G
    H[Auto Scaling Group] --> D
    H --> E
    H --> F
    I[CloudWatch] --> H
```

### 🖆 Cost Management

* Select an instance type appropriate for workload requirements.
* Stop unused development instances.
* Review Elastic IP and storage charges.
* Monitor data transfer costs.
* Remove unused snapshots and volumes.
* Set AWS Budgets and billing alerts.
* Review CloudWatch log retention.
* Evaluate Reserved Instances or Savings Plans for predictable long-term workloads.

# 🗁 Clean Up AWS Resources

When the deployment is no longer needed, remove resources to prevent unnecessary charges.

Stop or terminate the EC2 instance:

```bash
aws ec2 terminate-instances \
  --instance-ids "$INSTANCE_ID"
```

Wait for termination:

```bash
aws ec2 wait instance-terminated \
  --instance-ids "$INSTANCE_ID"
```

Disassociate the Elastic IP:

```bash
aws ec2 disassociate-address \
  --association-id ASSOCIATION_ID
```

Release the Elastic IP:

```bash
aws ec2 release-address \
  --allocation-id "$ALLOCATION_ID"
```

Delete the security group after ensuring it is no longer associated with any resources:

```bash
aws ec2 delete-security-group \
  --group-id "$SG_ID"
```

Delete the key pair from AWS:

```bash
aws ec2 delete-key-pair \
  --key-name node-app-key
```

Remove the local private key securely when it is no longer required.

Review associated resources separately, including EBS volumes, snapshots, load balancers, DNS records, CloudWatch alarms, and other resources created during deployment.

# 🗁 Useful AWS CLI Commands

| Command | Description |
|---|---|
| `aws sts get-caller-identity` | Show the current AWS identity |
| `aws ec2 describe-regions` | List AWS regions |
| `aws ec2 describe-instances` | Inspect EC2 instances |
| `aws ec2 describe-security-groups` | Inspect security groups |
| `aws ec2 describe-key-pairs` | List EC2 key pairs |
| `aws ec2 run-instances` | Launch an EC2 instance |
| `aws ec2 start-instances` | Start a stopped instance |
| `aws ec2 stop-instances` | Stop a running instance |
| `aws ec2 terminate-instances` | Terminate an instance |
| `aws ec2 describe-addresses` | Inspect Elastic IP addresses |
| `aws cloudwatch describe-alarms` | List CloudWatch alarms |
| `aws cloudwatch get-metric-statistics` | Retrieve CloudWatch metric data |

# 🗁 Final Deployment Checklist

* [ ] AWS CLI is installed and authenticated.
* [ ] An appropriate AWS region is selected.
* [ ] The Node.js application runs locally.
* [ ] An EC2 key pair or alternative access method is configured.
* [ ] A security group allows only required inbound traffic.
* [ ] An Ubuntu EC2 instance is running.
* [ ] EC2 status checks pass.
* [ ] Node.js and npm are installed.
* [ ] A dedicated application user is created.
* [ ] Application code is deployed.
* [ ] Production dependencies are installed.
* [ ] Environment variables and secrets are configured securely.
* [ ] systemd manages the application process.
* [ ] Nginx reverse proxy is configured.
* [ ] Application health endpoint responds successfully.
* [ ] Domain DNS points to the server, if applicable.
* [ ] HTTPS is configured and renewal is tested.
* [ ] CloudWatch monitoring and alarms are configured.
* [ ] Backups and recovery procedures are reviewed.
* [ ] Security and cost controls are in place.

A successful AWS deployment is more than making an application accessible over the internet. A reliable deployment also requires controlled access, process management, HTTPS, monitoring, backups, and a repeatable update procedure.
