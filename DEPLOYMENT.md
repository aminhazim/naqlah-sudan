# Nagla Application Deployment Guide

This guide provides step-by-step instructions for deploying the Nagla application to a Hetzner VPS with GoDaddy domain.

## Prerequisites

- GoDaddy domain purchased and accessible
- Hetzner VPS account and server provisioned
- SSH access to Hetzner server
- Basic knowledge of Linux commands

## Phase 1: Server Setup

### 1.1 Initial Server Configuration

SSH into your Hetzner server and run:

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install essential tools
sudo apt install -y curl wget git ufw fail2ban

# Configure firewall
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

### 1.2 Install Docker & Docker Compose

```bash
# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Add user to docker group
sudo usermod -aG docker $USER
# Log out and back in for changes to take effect
```

### 1.3 Install Node.js & PM2

```bash
# Install Node.js 20.x
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# Verify installation
node --version
npm --version

# Install PM2
sudo npm install -g pm2
```

### 1.4 Install Nginx

```bash
sudo apt install -y nginx
sudo systemctl enable nginx
sudo systemctl start nginx
```

## Phase 2: Application Deployment

### 2.1 Upload Application Files

On your local machine:

```bash
# Create deployment package (exclude node_modules and dist)
tar -czf nagla-deploy.tar.gz \
  --exclude='nagla-backend/node_modules' \
  --exclude='nagla-backend/dist' \
  --exclude='nagla-backend/.env' \
  nagla-backend/ nagla-web/

# Upload to server
scp nagla-deploy.tar.gz user@your-hetzner-ip:/home/user/
```

### 2.2 Extract and Setup on Server

On Hetzner server:

```bash
# Create application directory
sudo mkdir -p /var/www/nagla
sudo chown -R $USER:$USER /var/www/nagla

# Extract files
cd /home/user
tar -xzf nagla-deploy.tar.gz -C /var/www/nagla

# Navigate to backend directory
cd /var/www/nagla/nagla-backend
```

### 2.3 Configure Environment

```bash
# Copy production environment template
cp .env.production .env

# Edit with your secure passwords and domain
nano .env
```

Update the following in `.env`:
- `DB_PASSWORD`: Strong MySQL password
- `MYSQL_ROOT_PASSWORD`: Strong MySQL root password
- `MYSQL_PASSWORD`: Same as DB_PASSWORD
- `CORS_ORIGINS`: Your production domain: `https://naqlah-sudan.com,https://www.naqlah-sudan.com`

### 2.4 Start MySQL Database

```bash
cd /var/www/nagla/nagla-backend

# Start MySQL container
docker-compose -f docker-compose.prod.yml up -d mysql

# Verify MySQL is running
docker ps

# Wait a few seconds for MySQL to initialize, then check logs
docker logs nagla-mysql-prod
```

### 2.5 Deploy Backend

```bash
cd /var/www/nagla/nagla-backend

# Install dependencies
npm install --production

# Build application
npm run build

# Start with PM2
chmod +x deployment/deploy.sh
./deployment/deploy.sh

# Or manually:
pm2 start dist/main.js --name nagla-backend
pm2 save
pm2 startup  # Follow the instructions shown
```

### 2.6 Deploy Frontend

```bash
# Copy frontend files to Nginx directory
sudo cp -r /var/www/nagla/nagla-web/* /var/www/html/
sudo chown -R www-data:www-data /var/www/html

# Verify files are copied
ls -la /var/www/html/
```

## Phase 3: Nginx Configuration

### 3.1 Configure Frontend

```bash
# Copy Nginx configuration
sudo cp /var/www/nagla/nagla-backend/deployment/nginx-frontend.conf /etc/nginx/sites-available/nagla-frontend

# Edit with your domain
sudo nano /etc/nginx/sites-available/nagla-frontend
# Update domain to naqlah-sudan.com

# Enable site
sudo ln -s /etc/nginx/sites-available/nagla-frontend /etc/nginx/sites-enabled/

# Remove default site (optional)
sudo rm /etc/nginx/sites-enabled/default

# Test configuration
sudo nginx -t

# Reload Nginx
sudo systemctl reload nginx
```

### 3.2 Configure Backend (Optional - if using API subdomain)

```bash
# Copy Nginx configuration
sudo cp /var/www/nagla/nagla-backend/deployment/nginx-backend.conf /etc/nginx/sites-available/nagla-backend

# Edit with your API subdomain
sudo nano /etc/nginx/sites-available/nagla-backend
# Update API subdomain to api.naqlah-sudan.com

# Enable site
sudo ln -s /etc/nginx/sites-available/nagla-backend /etc/nginx/sites-enabled/

# Test and reload
sudo nginx -t
sudo systemctl reload nginx
```

## Phase 4: SSL/HTTPS Setup

### 4.1 Install Certbot

```bash
sudo apt install -y certbot python3-certbot-nginx
```

### 4.2 Obtain SSL Certificates

```bash
# For main domain
sudo certbot --nginx -d naqlah-sudan.com -d www.naqlah-sudan.com

# For API subdomain (if using separate subdomain)
sudo certbot --nginx -d api.naqlah-sudan.com
```

Follow the prompts:
- Enter your email
- Agree to terms
- Choose whether to redirect HTTP to HTTPS (recommended: Yes)

### 4.3 Verify Auto-renewal

```bash
# Test renewal process
sudo certbot renew --dry-run
```

Certbot automatically sets up renewal via systemd timer.

## Phase 5: DNS Configuration

### 5.1 Configure GoDaddy DNS

1. Login to GoDaddy
2. Navigate to DNS Management for your domain
3. Add the following A records:
   - **Type**: A
   - **Name**: @ (or leave blank for root domain)
   - **Value**: Your Hetzner server IP address
   - **TTL**: 600 (10 minutes)

   - **Type**: A
   - **Name**: www
   - **Value**: Your Hetzner server IP address
   - **TTL**: 600

   - **Type**: A (Optional - if using API subdomain)
   - **Name**: api
   - **Value**: Your Hetzner server IP address
   - **TTL**: 600

4. Save changes
5. Wait 10-30 minutes for DNS propagation

### 5.2 Verify DNS

```bash
# Check if DNS is resolving
dig naqlah-sudan.com
nslookup naqlah-sudan.com
```

## Phase 6: Setup Monitoring & Backups

### 6.1 Configure PM2 Monitoring

```bash
# Install PM2 log rotation
pm2 install pm2-logrotate

# Configure log rotation
pm2 set pm2-logrotate:max_size 10M
pm2 set pm2-logrotate:retain 7
pm2 set pm2-logrotate:compress true
```

### 6.2 Setup Database Backups

```bash
cd /var/www/nagla/nagla-backend
chmod +x deployment/setup-backup.sh
sudo ./deployment/setup-backup.sh
```

This sets up daily backups at 2 AM. Backups are stored in `/var/www/nagla/mysql-backups/`

## Phase 7: Post-Deployment Verification

### 7.1 Check Services Status

```bash
# Check backend
pm2 status
pm2 logs nagla-backend --lines 50

# Check MySQL
docker ps
docker logs nagla-mysql-prod --tail 50

# Check Nginx
sudo systemctl status nginx
sudo nginx -t
```

### 7.2 Test Application

1. **Frontend**: Visit `https://naqlah-sudan.com` - should load the application
2. **API**: Visit `https://naqlah-sudan.com/api` or `https://api.naqlah-sudan.com` - should return API response
3. **Test Registration**: Create a new user account
4. **Test Login**: Login with admin credentials
5. **Test Admin Panel**: Access admin panel with admin account

### 7.3 Security Checklist

- [ ] All services running
- [ ] SSL certificates active
- [ ] Firewall configured
- [ ] Passwords changed from defaults
- [ ] Backups scheduled
- [ ] Logs rotating
- [ ] CORS configured correctly
- [ ] Database not accessible from outside

## Maintenance Commands

### Application Management

```bash
# View application logs
pm2 logs nagla-backend

# Restart application
pm2 restart nagla-backend

# Stop application
pm2 stop nagla-backend

# View application status
pm2 status

# Monitor resources
pm2 monit
```

### Database Management

```bash
# View MySQL logs
docker logs nagla-mysql-prod

# Access MySQL shell
docker exec -it nagla-mysql-prod mysql -u root -p

# Restart MySQL
docker restart nagla-mysql-prod

# View database size
docker exec nagla-mysql-prod mysql -u root -p -e "SELECT table_schema AS 'Database', ROUND(SUM(data_length + index_length) / 1024 / 1024, 2) AS 'Size (MB)' FROM information_schema.TABLES WHERE table_schema = 'nagla_wallet';"
```

### Backup & Restore

```bash
# Manual backup
/usr/local/bin/nagla-backup.sh

# View backups
ls -lh /var/www/nagla/mysql-backups/

# Restore from backup (example)
gunzip < /var/www/nagla/mysql-backups/nagla_backup_20240112_020000.sql.gz | docker exec -i nagla-mysql-prod mysql -u root -p nagla_wallet
```

## Troubleshooting

### Application Not Starting

```bash
# Check PM2 logs
pm2 logs nagla-backend --err

# Check if port is in use
sudo netstat -tlnp | grep 3000

# Check environment variables
cd /var/www/nagla/nagla-backend
cat .env
```

### Database Connection Issues

```bash
# Check if MySQL container is running
docker ps | grep mysql

# Check MySQL logs
docker logs nagla-mysql-prod

# Test connection
docker exec nagla-mysql-prod mysql -u nagla -p -e "SHOW DATABASES;"
```

### Nginx Issues

```bash
# Check Nginx configuration
sudo nginx -t

# Check Nginx error logs
sudo tail -f /var/log/nginx/error.log

# Reload Nginx
sudo systemctl reload nginx
```

### SSL Certificate Issues

```bash
# Check certificate status
sudo certbot certificates

# Renew certificate manually
sudo certbot renew

# Check certificate expiration
echo | openssl s_client -connect naqlah-sudan.com:443 2>/dev/null | openssl x509 -noout -dates
```

## Updating the Application

### Update Backend

```bash
cd /var/www/nagla/nagla-backend

# Pull latest code (if using git)
git pull

# Or upload new files via SCP

# Rebuild and restart
npm install --production
npm run build
pm2 restart nagla-backend
```

### Update Frontend

```bash
# Upload new frontend files
sudo cp -r /path/to/new/nagla-web/* /var/www/html/
sudo chown -R www-data:www-data /var/www/html
```

## Security Recommendations

1. **Regular Updates**: Keep system and packages updated
   ```bash
   sudo apt update && sudo apt upgrade -y
   ```

2. **Firewall**: Only open necessary ports
   ```bash
   sudo ufw status
   ```

3. **Fail2ban**: Monitor and block suspicious activity
   ```bash
   sudo systemctl status fail2ban
   ```

4. **Regular Backups**: Verify backups are running
   ```bash
   ls -lh /var/www/nagla/mysql-backups/
   ```

5. **Monitor Logs**: Regularly check application and system logs

## Support

For issues or questions:
- Check application logs: `pm2 logs nagla-backend`
- Check system logs: `journalctl -xe`
- Check Nginx logs: `sudo tail -f /var/log/nginx/error.log`

