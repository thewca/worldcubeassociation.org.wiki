
![Click EC2](http://i.imgur.com/mMsJdEW.png)

![Click Launch Instance](http://i.imgur.com/aRJE5VN.png)

![Select Ubuntu 14.04](http://i.imgur.com/lLkM8og.png)

![Select m3.medium and click Next: Configure Instance Details](http://i.imgur.com/wN6vIBd.png)

![Click Next: Add Storage](http://i.imgur.com/x7FwV78.png)

![Change size to 32 GiB and click Next: Tag Instace](http://i.imgur.com/PDsw7jZ.png)

![Click Next: Configure Security Group](http://i.imgur.com/gF09zDE.png)

![Select existing security group launch-wizard-1](http://i.imgur.com/GjaVkBM.png)

(from README.md)
```
time ssh -A user@example.com 'sudo wget https://raw.githubusercontent.com/cubing/worldcubeassociation.org/master/scripts/wca-bootstrap.sh -O /tmp/wca-bootstrap.sh && sudo -E bash /tmp/wca-bootstrap.sh production'
```

(from crontab -l)
```
~/worldcubeassociation.org/WcaOnRails @production> /home/cubing/worldcubeassociation.org/scripts/db.sh dump /home/cubing/worldcubeassociation.org/secrets/wca_db
```

(from wca-bootstrap.sh)
```
rsync -az -e "ssh -o StrictHostKeyChecking=no" --info=progress2 cubing@worldcubeassociation.org:/home/cubing/worldcubeassociation.org/secrets/ /home/cubing/worldcubeassociation.org/secrets
```

Import that freshly rsynced database dump
```
~ @production> /home/cubing/worldcubeassociation.org/scripts/db.sh drop_and_import /home/cubing/worldcubeassociation.org/secrets/wca_db/
```


# Edit /etc/nginx/conf.d/worldcubeassociation.org.conf on the production server
TODO - set a higher [proxy_read_timeout](http://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_read_timeout) for [admin scripts](https://github.com/cubing/worldcubeassociation.org/blob/f856ef1b247bce58fc281270619bd14fa257185e/chef/site-cookbooks/wca/templates/worldcubeassociation.org.conf.erb#L146).
```
server {
  server_name www.worldcubeassociation.org localhost;

  listen 443 ssl;
  include wca_https.conf;

  location / {
    proxy_pass https://54.213.214.117;
  }
}
```

- TODO - put old db in read only mode?
- TODO - disable cron jobs on old server (`crontab -e`)