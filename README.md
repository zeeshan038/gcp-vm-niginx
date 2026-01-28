🚀 Quick Start
To get this project live, follow the steps below on your remote server.

1. System Preparation
Update your package list and install the necessary environment tools:

Bash
sudo apt update
sudo apt install -y nodejs npm nginx git curl
2. Project Setup
Clone the repository and install dependencies:

Bash
cd ~
mkdir -p projects && cd projects
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git knoxx-frontend
cd knoxx-frontend

# Install and Build
npm install
npm run build
The production files will be generated in the dist/ (or build/) directory.

🌐 Web Server Configuration (Nginx)
1. Host the Files
Move the production build to the /var/www directory and set the appropriate permissions for Nginx:

Bash
sudo mkdir -p /var/www/knoxx-frontend
sudo cp -r dist/* /var/www/knoxx-frontend/
sudo chown -R www-data:www-data /var/www/knoxx-frontend
2. Configure the Subdomain
Create a new Nginx site configuration:

Bash
sudo nano /etc/nginx/sites-available/admin
Paste the following:

Nginx
server {
    listen 80;
    server_name admin.knoxpv.com;

    root /var/www/knoxx-frontend;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
3. Enable & Test
Bash
sudo ln -s /etc/nginx/sites-available/admin /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
🔐 Security & SSL
Once your DNS A Record is pointed to 34.60.205.248, secure your site with Let's Encrypt:

Bash
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d admin.knoxpv.com
🛠 Tech Stack
Frontend: React.js

Server: Nginx

Environment: Node.js

SSL: Certbot (Let's Encrypt)

Hosting: Google Cloud / VPS

📝 Notes
Ensure port 80 (HTTP) and 443 (HTTPS) are open in your server's firewall (UFW or Cloud Console).

If you update the code, remember to run npm run build and copy the new files to /var/www/knoxx-frontend.

Live URL: https://admin.knoxpv.com
