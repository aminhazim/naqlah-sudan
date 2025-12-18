# Quick Start Deployment Guide

This is a condensed version of the full deployment guide. For detailed instructions, see [DEPLOYMENT.md](DEPLOYMENT.md).

## Prerequisites Checklist

- [ ] Hetzner VPS server provisioned (Ubuntu 22.04 LTS)
- [ ] SSH access to server
- [ ] GoDaddy domain ready

## Quick Deployment Steps

### 1. Server Setup (Run on Hetzner VPS)

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install essentials
sudo apt install -y curl wget git ufw fail2ban

# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER

# Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# Install PM2
sudo npm install -g pm2

# Install Nginx
sudo apt install -y nginx

# Configure firewall
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

### 2. Upload Application (Run on Local Machine)

```bash
# Create deployment package
tar -czf nagla-deploy.tar.gz \
  --exclude='nagla-backend/node_modules' \
  --exclude='nagla-backend/dist' \
  nagla-backend/ nagla-web/

# Upload to server
scp nagla-deploy.tar.gz user@your-hetzner-ip:/home/user/
```

### 3. Setup Application (Run on Server)

```bash
# Extract files
sudo mkdir -p /var/www/nagla
sudo chown -R $USER:$USER /var/www/nagla
cd /home/user
tar -xzf nagla-deploy.tar.gz -C /var/www/nagla

# Configure environment
cd /var/www/nagla/nagla-backend
cp .env.production.template .env
nano .env  # Edit with your domain and secure passwords

# Start MySQL
docker-compose -f docker-compose.prod.yml up -d mysql

# Deploy backend
npm install --production
npm run build
chmod +x deployment/deploy.sh
./deployment/deploy.sh

# Deploy frontend
sudo cp -r /var/www/nagla/nagla-web/* /var/www/html/
sudo chown -R www-data:www-data /var/www/html
```

### 4. Configure Nginx (Run on Server)

```bash
# Copy and edit Nginx config
sudo cp /var/www/nagla/nagla-backend/deployment/nginx-frontend.conf /etc/nginx/sites-available/nagla-frontend
sudo nano /etc/nginx/sites-available/nagla-frontend  # Replace 'naqlah-sudan.com' with your domain
sudo ln -s /etc/nginx/sites-available/nagla-frontend /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

### 5. Setup SSL (Run on Server)

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d naqlah-sudan.com -d www.naqlah-sudan.com
```

### 6. Configure DNS (In GoDaddy)

1. Login to GoDaddy DNS Management
2. Add A record: `@` → Your Hetzner IP
3. Add A record: `www` → Your Hetzner IP
4. Wait 10-30 minutes for propagation

### 7. Setup Backups (Run on Server)

```bash
cd /var/www/nagla/nagla-backend
chmod +x deployment/setup-backup.sh
sudo ./deployment/setup-backup.sh
```

## Verify Deployment

1. Visit `https://naqlah-sudan.com` - Should see application
2. Test user registration
3. Test login with admin account
4. Access admin panel

## Important Notes

- Replace `naqlah-sudan.com` with your actual domain throughout
- Use strong passwords for database credentials
- Keep your `.env` file secure (it's in .gitignore)
- Scripts need to be made executable: `chmod +x script.sh`

## Troubleshooting

- **Application not starting**: Check `pm2 logs nagla-backend`
- **Database issues**: Check `docker logs nagla-mysql-prod`
- **Nginx issues**: Check `sudo nginx -t` and `/var/log/nginx/error.log`
- **SSL issues**: Run `sudo certbot certificates`

For detailed troubleshooting, see [DEPLOYMENT.md](DEPLOYMENT.md).

