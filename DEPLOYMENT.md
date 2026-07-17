# Deployment Guide (VM / EC2 / Azure)

This guide covers deploying the app on any Linux VM (AWS EC2, Azure VM, GCP Compute, etc.) using Docker.

## Prerequisites

- A Linux VM (Ubuntu 22.04 recommended)
- Port 8080 open in the VM firewall/security group
- SSH access to the VM

## 1) Connect to the VM

```bash
ssh ubuntu@YOUR_VM_PUBLIC_IP
```

## 2) Install Docker (Ubuntu)

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg

sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo \"$VERSION_CODENAME\") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## 3) Copy the project files

```bash
cd RAG-policy-system-main
```

## 4) Configure environment

```bash
cp .env.example .env
nano .env
```

Set:
- `GEMINI_API_KEY_1`
- `BEARER_TOKEN`

## 5) Build and run

```bash
docker compose up --build -d
```

## 6) Verify

```bash
curl http://localhost:8080/health
```

From your local machine:

```bash
curl http://YOUR_VM_PUBLIC_IP:8080/health
```

## 7) Update / redeploy

```bash
docker compose up --build -d
```

## AWS EC2 Notes

- Security Group: allow inbound TCP `8080` (or use a reverse proxy on 80/443).
- Use an Ubuntu 22.04 AMI.

## Azure VM Notes

- Network Security Group: allow inbound TCP `8080`.
- Use an Ubuntu 22.04 image.

## Optional: Run behind Nginx (HTTPS)

If you want TLS and a friendly domain, put Nginx or Caddy in front and proxy to `localhost:8080`.
