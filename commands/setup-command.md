# Setup Commands

## Connect to Bastion Host

```bash
ssh -i secure-vpc-key.pem ec2-user@<BASTION_PUBLIC_IP>
```

Example:

```bash
ssh -i secure-vpc-key.pem ec2-user@52.66.189.82
```

---

## Copy Key to Bastion Host

```bash
scp -i secure-vpc-key.pem secure-vpc-key.pem ec2-user@52.66.189.82:/home/ec2-user/
```

---

## Connect from Bastion Host to Private Web Server

```bash
chmod 400 secure-vpc-key.pem

ssh -i secure-vpc-key.pem ec2-user@10.0.2.119
```

---

## Verify Private Subnet Connectivity

```bash
ping -c 4 google.com
```

---

## Verify NAT Gateway

```bash
curl ifconfig.me
```

Expected Result:

```text
<Public-IP>
```

---

## Update Packages

```bash
sudo dnf update -y
```

---

## Install Apache Web Server

```bash
sudo dnf install -y httpd
```

---

## Start Apache Service

```bash
sudo systemctl start httpd
```

---

## Enable Apache on Boot

```bash
sudo systemctl enable httpd
```

---

## Verify Apache Status

```bash
sudo systemctl status httpd
```

---

## Create Sample Web Page

```bash
echo "<h1>Private Web Server Running Successfully</h1>" | sudo tee /var/www/html/index.html
```

---

## Verify Web Content

```bash
cat /var/www/html/index.html
```

---

## Check Private IP Address

```bash
hostname -I
```

---

## Check Routing Table

```bash
ip route
```

---

## Check Security Group Connectivity

```bash
nc -zv 10.0.2.119 22
```

---

## Verify Internet Access from Private Subnet

```bash
curl google.com
```

---

## System Information

```bash
uname -a
```

```bash
cat /etc/os-release
```
