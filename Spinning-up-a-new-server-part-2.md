# Passing the torch

**TODO TODO TODO - Please note that as of https://github.com/thewca/worldcubeassociation.org/pull/1371, we're using Amazon RDS for our production database, which means that you don't need to do any sort of database switchover when spinning up a new server. The directions below have not yet been updated to reflect that.**

**TODO TODO TODO - Furthermore, we now have an AWS Elastic IP (34.208.140.116) allocated for our server, so you should not have to change any DNS settings anymore. The directions below have not yet been updated to reflect that.**

Once you've [spun up a new server](https://github.com/thewca/worldcubeassociation.org/wiki/Spinning-up-a-new-server-part-1), there's some work required to switch from the old server to the new one. To avoid confusion, I'm going to call the old server macky and the new server feliks. macky is currently the production server, and we've just spun up feliks. We want to spin down macky and replace it with feliks.

1. Run a database dump on macky.
2. On feliks: rsync the database dump from macky and import it into mysql.
3. Change the nginx config on macky to proxy all requests to feliks.
4. Change the DNS records for worldcubeassociation.org from pointing at macky to pointing at feliks.
5. After DNS has propagated everywhere, terminate macky.

There is a small window of time between steps 1 and 3 where people will be making HTTP requests to macky that may affect the database and those changes will just disappear. Someday we may have an external mysql server, and this race can go away, but for now, this is the most practical solution. TODO - a simple intermediate solution might be to put the old db in read only mode? I (jfly) don't know enough about mysql to know how hard that would be.

**NOTE**: Of course, before doing any of the steps above, you should smoke check the new server (feliks) by editing your `/etc/hosts` file to make worldcubeassociation.org point at feliks's ip. For example:

```
FELIKS_IP worldcubeassociation.org www.worldcubeassociation.org
```

## Step 1 (ON MACKY: database dump)
(from crontab -l)
```
~ @production> /home/cubing/worldcubeassociation.org/scripts/db.sh dump /home/cubing/worldcubeassociation.org/secrets/wca_db
```

## Step 2 (ON FELIKS: rsync and import the database dump)
(from wca-bootstrap.sh)
```
> rsync -az -e "ssh -o StrictHostKeyChecking=no" --info=progress2 cubing@worldcubeassociation.org:/home/cubing/worldcubeassociation.org/secrets/ /home/cubing/worldcubeassociation.org/secrets
> /home/cubing/worldcubeassociation.org/scripts/db.sh drop_and_import /home/cubing/worldcubeassociation.org/secrets/wca_db/
```

## Step 3 (ON MACKY: proxy all requests to macky on to feliks)
Edit `/etc/nginx/conf.d/worldcubeassociation.org.conf` on macky (the current production server)
TODO - set a higher [proxy_read_timeout](http://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_read_timeout) for [admin scripts](https://github.com/thewca/worldcubeassociation.org/blob/f856ef1b247bce58fc281270619bd14fa257185e/chef/site-cookbooks/wca/templates/worldcubeassociation.org.conf.erb#L146).

```
server {
  server_name www.worldcubeassociation.org localhost;

  listen 443 ssl;
  include wca_https.conf;

  location / {
    ##### Useful to make sure the database doesn't change while we're moving the database to the new server.
    add_header Content-Type text/plain;
    return 200 'Hang tight, we are spinning up a new server. Contact the WCA Software Team at software@worldcubeassociation.org if this lasts more than 10 minutes.';

    ##### Uncomment the following when you've finished importing the database into feliks. Do not forget to update FELIKS_IP!
    #proxy_pass https://FELIKS_IP;
    #proxy_set_header Host $host; # See https://github.com/thewca/worldcubeassociation.org/issues/1064
  }
}

server {
  listen 80;
  server_name worldcubeassociation.org localhost;

  return 301 https://$server_name$request_uri;
}
# Redirect naked domain HTTPS traffic to HTTPS on www....
server {
  server_name worldcubeassociation.org;

  listen 443 ssl;
  include wca_https.conf;

  return 301 https://www.$server_name$request_uri;
}
```

Then restart nginx:

```
~ @production> sudo nginx -s reload
```

- TODO - disable cron jobs on old server (`crontab -e`)
- TODO - disable workers on old server (`sudo supervisorctl stop workers:*`)

## Step 4 (change DNS)

Log in to domains.google.com using the credentials from the secret doc.

Click on Configure DNS for worldcubeassociation.org: ![](http://i.imgur.com/NhqPTUM.png).

Change the DNS for the naked domain: ![](http://i.imgur.com/XdQzcPI.png).

## Step 5 (update EC2 descriptions on AWS, track DNS, email software@, and terminate macky)

On the AWS EC2 panel, update the description of macky to "Old worldcubeassociation.org that is proxying" and feliks to "worldcubeassociation.org".

I've been using [whatsmydns.net](https://www.whatsmydns.net/) to track DNS propagation. Send out an email to software@ explaining that you spun up a new server, and include a link to the whatsmydns.net propagation. The url should look like: https://www.whatsmydns.net/#A/worldcubeassociation.org/FELIKS_IP.

Before terminating macky, we must wait for DNS to propagate across the world. Even if whatsmydns.net shows that DNS has fully propagated, wait at least 24 hours before spinning down the old server. I (jfly) have personally experienced pain with my home router aggressively caching DNS entries.

![](http://i.imgur.com/nCbak7e.png)