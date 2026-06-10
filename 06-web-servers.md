# Web Servers

## Apache2

Apache is a web server used to host websites.

Start Apache:

sudo service apache2 start

Stop Apache:

sudo service apache2 stop

Check status:

sudo service apache2 status

Default web root:

/var/www/html

Example:

echo "Hello Kavin" > /var/www/html/index.html

Access:

http://localhost

Apache typically listens on TCP Port 80.

---

## Python HTTP Server

Create a quick web server using Python.

python3 -m http.server 80

Uses:

- Hosting files
- Lab environments
- CTFs
- Local file sharing

Access:

http://localhost
