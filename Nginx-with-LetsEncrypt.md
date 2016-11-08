# Setting Up Lets Encrypt
1. ssh into your server as root.
2. run: `git clone https://github.com/letsencrypt/letsencrypt /opt/letsencrypt`
3. stop nginx by running: `monit stop all`
4. cd into `/opt/letsencrypt`
5. run: `./letsencrypt-auto certonly --standalone` (note: that's dash-dash-standalone)
6. You should see a blue screen/form.  Fill in the requested information.  (note: you can enter the naked domain and use www, i.e. sbox.com and www.sbox.com; follow the instructions for multiple domains)
7. If everything was successful, you will see a success message.  If not, a likely culprit is that nginx is still running, or you typed the wrong domain name (or haven't set the domain name up yet)
8. Update your nginx config to point to he new SSL certs.  The config file can be found at `/etc/nginx/sites-enabled/your-app-name`.  
  Example:
  ```
  ssl on;
    ssl_certificate /etc/letsencrypt/live/api.raq-staging.sbox.es/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.raq-staging.sbox.es/privkey.pem;
  ```
9. Restart monit:  `monit restart all`.
10. Let's Encrypt certificates are good for three months.  We'll set up a cron job on the sever to automatically renew them for us.  Run: `crontab -e`, which will open a cron tab.
11. Choose vim, and then insert:
  `30 2 * * 1 monit stop all`
  `31 2 * * 1 /opt/letsencrypt/letsencrypt-auto renew >> /var/log/le-renew.log`
  `32 2 * * 1 monit start all`
12.  Save and exit.
13.  Next, you need to add a custom tape role to your project.  Navigate to the [Daimler Quote Machine github repo](https://github.com/smashingboxes/daimler_quote_machine/tree/development/taperole/roles). This link takes you straight to the taperole/roles folder.  You will need to clone the project and copy the entire `nginx` folder into your project.
14.  There should already be an nginx role referenced in your project in `omnibox.yml`.  If not, add it.
15.  Then, in your project, open the nginx_unicorn.j2 file that you just copied (located: `taperole/roles/nginx/templates/nginx_unicorn.j2`).  
16.  Update the location of your new Let's Encrypt certs.  

  For example:
  ```
    ssl on;
  {% if 'staging' in group_names %}
    ssl_certificate /etc/letsencrypt/live/api.raq-staging.sbox.es/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.raq-staging.sbox.es/privkey.pem;
  {% elif 'preproduction' in group_names %}
    ssl_certificate /etc/letsencrypt/live/api.raq-preproduction.sbox.es/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.raq-preproduction.sbox.es/privkey.pem;
  {% elif 'production' in group_names %}
    ssl_certificate /etc/nginx/ssl/cert_chain.crt;
    ssl_certificate_key /etc/nginx/ssl/api.aspquickquote.com.key;
  {% endif %}
    ssl_dhparam /etc/nginx/ssl/dhparam.pem;
  ```
That's it!  Refresh your browser and make sure you have the green lock.  If not, you probably haven't set up nginx correctly.

More information:
Digitial ocean / Let's Encrypt [video tutorial](https://www.youtube.com/watch?v=m9aa7xqX67c)
Digital ocean [article](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-14-04) regarding setting up Let's Encrypt