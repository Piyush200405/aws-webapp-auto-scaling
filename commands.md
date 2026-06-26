# Commands Used – AWS Web Application Hosting with Auto Scaling

## Connect to EC2 Instance

```bash
chmod 400 WebApp-Key.pem

ssh -i WebApp-Key.pem ec2-user@<PUBLIC-IP>
```

---

## Update System

### Amazon Linux 2023

```bash
sudo dnf update -y
```

### Amazon Linux 2

```bash
sudo yum update -y
```

---

## Install Apache HTTP Server

### Amazon Linux 2023

```bash
sudo dnf install httpd -y
```

### Amazon Linux 2

```bash
sudo yum install httpd -y
```

---

## Start and Enable Apache

```bash
sudo systemctl start httpd
sudo systemctl enable httpd
```

---

## Check Apache Status

```bash
sudo systemctl status httpd
```

---

## Create Sample Web Page

```bash
echo "<h1>Welcome to Auto Scaling Project</h1>" | sudo tee /var/www/html/index.html
```

---

## Verify Web Page Locally

```bash
curl http://localhost
```

---

## Check Web Directory

```bash
ls /var/www/html
```

---

## View Web Page Content

```bash
cat /var/www/html/index.html
```

---

## Install Stress Utility

### Amazon Linux 2023

```bash
sudo dnf install stress -y
```

### Amazon Linux 2

```bash
sudo amazon-linux-extras install epel -y
sudo yum install stress -y
```

---

## Verify Stress Installation

```bash
stress --version
```

---

## Generate CPU Load (Scale-Out Test)

```bash
stress --cpu 2 --timeout 600
```

---

## Generate Higher CPU Load (Optional)

```bash
stress --cpu 4 --timeout 600
```

---

## Alternative CPU Load Generation

```bash
yes > /dev/null &
yes > /dev/null &
yes > /dev/null &
yes > /dev/null &
```

Stop the background processes:

```bash
killall yes
```

---

## Stop Stress Test

Press:

```
Ctrl + C
```

---

## Git Commands

Initialize Git repository:

```bash
git init
```

Add all files:

```bash
git add .
```

Commit changes:

```bash
git commit -m "Initial commit - AWS Auto Scaling Web Application"
```

Rename branch:

```bash
git branch -M main
```

Add remote repository:

```bash
git remote add origin https://github.com/Piyush200405/aws-webapp-auto-scaling.git
```

Push project to GitHub:

```bash
git push -u origin main
```
