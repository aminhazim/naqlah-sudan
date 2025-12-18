# ✅ Deployment Ready - naqlah-sudan.com

All configuration files have been updated with your domain: **naqlah-sudan.com**

## 📋 Configuration Summary

### Domain Configuration
- **Main Domain**: naqlah-sudan.com
- **WWW**: www.naqlah-sudan.com
- **API Subdomain** (optional): api.naqlah-sudan.com

### Files Updated

✅ **Nginx Configuration**
- `nagla-backend/deployment/nginx-frontend.conf` - Configured with naqlah-sudan.com
- `nagla-backend/deployment/nginx-backend.conf` - Configured with api.naqlah-sudan.com

✅ **Environment Template**
- `nagla-backend/.env.production.example` - CORS configured for naqlah-sudan.com

✅ **Documentation**
- `DEPLOYMENT.md` - All references updated to naqlah-sudan.com
- `QUICK_START_DEPLOYMENT.md` - Domain references updated
- `nagla-backend/DOMAIN_SETUP.md` - Domain-specific setup guide

## 🚀 Next Steps

### 1. On Your Local Machine - Prepare Deployment

```bash
# Create deployment package (exclude node_modules and dist)
cd C:\Users\C2107\Nagla
tar -czf nagla-deploy.tar.gz --exclude='nagla-backend/node_modules' --exclude='nagla-backend/dist' nagla-backend/ nagla-web/

# Or use PowerShell if tar not available:
# Compress-Archive -Path nagla-backend,nagla-web -DestinationPath nagla-deploy.zip -Force
```

### 2. On Hetzner Server - After Upload

When you create your `.env` file on the server:

```bash
cd /var/www/nagla/nagla-backend
cp .env.production.example .env
nano .env
```

Make sure to set:
```env
CORS_ORIGINS=https://naqlah-sudan.com,https://www.naqlah-sudan.com
DB_PASSWORD=<your-secure-password>
MYSQL_ROOT_PASSWORD=<your-secure-root-password>
MYSQL_PASSWORD=<your-secure-password>
```

### 3. DNS Configuration in GoDaddy

Add these DNS A records:

| Type | Host | Points To | TTL |
|------|------|-----------|-----|
| A | @ | [Your Hetzner Server IP] | 600 |
| A | www | [Your Hetzner Server IP] | 600 |
| A | api | [Your Hetzner Server IP] | 600 |

### 4. SSL Certificate

After DNS propagates (10-30 minutes), run on server:

```bash
sudo certbot --nginx -d naqlah-sudan.com -d www.naqlah-sudan.com
```

## 📝 Important Notes

1. **Replace placeholders**: When creating `.env` file, replace `<SECURE_PASSWORD>` with actual strong passwords
2. **Server IP**: You'll need your Hetzner server IP address for DNS configuration
3. **DNS Propagation**: Wait 10-30 minutes after DNS changes before requesting SSL certificate
4. **Test URLs**:
   - Frontend: https://naqlah-sudan.com
   - API: https://naqlah-sudan.com/api

## 📚 Documentation

- **Full Guide**: See `DEPLOYMENT.md` for complete step-by-step instructions
- **Quick Start**: See `QUICK_START_DEPLOYMENT.md` for condensed version
- **Domain Setup**: See `nagla-backend/DOMAIN_SETUP.md` for domain-specific notes

---

**Status**: ✅ Ready for deployment with domain naqlah-sudan.com configured!

