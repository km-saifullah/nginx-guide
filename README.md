# NGINX for Deployment

Hello Everyone, This guide will help you understand and use **NGINX** in simple terms.

---

## What is NGINX?

NGINX (pronounced "Engine-X") is a **high performance web server**. It is lightweight, super fast and widely used to:

- Serve websites
- Handle high traffic
- Act as a reverse proxy
- Load balance applications

---

## What Can You Do with NGINX?

1. Serve static websites (HTML, CSS, JS)
2. Connect a domain to your backend app (like Node.js)
3. Use it as a **reverse proxy** to hide ports (like `:3000`)
4. Enable **HTTPS with SSL (Let's Encrypt)**
5. Load balance traffic across multiple backend servers
6. Improve performance with caching and compression

---

## Where Can You Use NGINX?

- Web servers (Ubuntu, CentOS etc.)
- Cloud platforms (AWS, DigitalOcean etc.)
- Docker containers
- As a part of your DevOps setup

---

## How to Install NGINX (Ubuntu)

```bash
sudo apt update
sudo apt install nginx
```

## Check Nginx is runing or not

```bash
systemctl status nginx
```

## Using NGINX with Node.js (Domain + Load Balancing + HTTPS)

Welcome to the ultimate beginner guide.
In this guide, we will learn how to:

- Install NGINX
- Connect your domain to a Node.js app
- Load balance multiple Node.js instances
- Add HTTPS using a free SSL certificate

---

## Prerequisites

Before starting, make sure we have the following things:

- A cloud VPS (like AWS EC2, DigitalOcean etc.)
- A registered domain name (`example.com`)
- Node.js apps running ( on ports 3001, 3002)
- Ubuntu/Debian based server with `sudo` access

---

## Step 1: Install NGINX

Update your server and install NGINX

```bash
sudo apt update
sudo apt install nginx -y
```

Check the status

```bash
sudo systemctl status nginx
```

> If it’s running, we're ready to continue.

---

## Step 2: Connect Your Domain

Go to your domain provider (Namecheap, GoDaddy etc.) and set an **A record**:

```
Type: A
Host: @
Value: <your-server-public-ip>
TTL: 1hr or default
```

Wait a few minutes for DNS to propagate.

---

## Step 3: Start Your Node.js Apps

Run your apps on different ports. Example

```bash
PORT=3001 node app.js
PORT=3002 node app.js
```

Use tools like `pm2` or `screen` to keep them running

```bash
npm install -g pm2
pm2 start app.js --name "app-1" --watch --env production -- PORT=3001
pm2 start app.js --name "app-2" --watch --env production -- PORT=3002
```

---

## Step 4: Configure NGINX for Domain and Load Balancing

Open the default NGINX site config

```bash
sudo nano /etc/nginx/sites-available/default
```

Replace everything with the following

```nginx
# Define the backend servers
upstream node_app {
    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
}

server {
    listen 80;
    server_name example.com www.example.com;

    location / {
        proxy_pass http://node_app;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

> Replace `example.com` with your actual domain

---

## Step 5: Restart and Test NGINX

Check the config syntax:

```bash
sudo nginx -t
```

Restart NGINX:

```bash
sudo systemctl restart nginx
```

Now visit

```
http://example.com
```

Each refresh should hit a different backend Node.js app

---

## Step 6: Add HTTPS (Free SSL)

Install Certbot

```bash
sudo apt install certbot python3-certbot-nginx -y
```

Run the command

```bash
sudo certbot --nginx
```

Follow the steps:

- Select your domain
- Enable automatic redirect to HTTPS

That's it. Now you can access your app via the following url:

```
https://example.com
```

> Our site is now secure with a free SSL certificate.

---

## NGINX Helper Commands

```bash
# Check config
sudo nginx -t

# Restart NGINX
sudo systemctl restart nginx

# Reload without downtime
sudo nginx -s reload

# View logs
sudo tail -f /var/log/nginx/access.log
```

---

## Optional: Auto Renew SSL Certificate

Certbot adds auto renew by default. We can manually test with

```bash
sudo certbot renew --dry-run
```

---

## Final Step

- Use `pm2` to keep our Node.js apps running after reboot
  ```bash
  pm2 startup
  pm2 save
  ```
- Enable firewall rules for HTTP and HTTPS
  ```bash
  sudo ufw allow 'OpenSSH'
  sudo ufw allow 'Nginx Full'
  sudo ufw enable
  ``
  ```

## Connect with Me

Feel free to connect or collaborate with me:

- GitHub: [km-saifullah](https://github.com/km-saifullah)
- LinkedIn: [kmsaifullah](https://www.linkedin.com/in/kmsaifullah)

---

## Conclusion

Now we have:

- Connected a domain to your Node.js app
- Load balanced multiple backend apps
- Secured the site with HTTPS
