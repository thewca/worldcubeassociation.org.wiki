Log in to Amazon AWS using the link and credentials from the secrets doc.

Click on EC2: ![](http://i.imgur.com/mMsJdEW.png)

Click Launch Instance: ![](http://i.imgur.com/aRJE5VN.png)

Select Ubuntu 14.04: ![](http://i.imgur.com/lLkM8og.png)

Select m3.medium and click Next: Configure Instance Details ![](http://i.imgur.com/wN6vIBd.png)

Click Next: Add Storage: ![](http://i.imgur.com/x7FwV78.png)

Change size to 32 GiB and click Next: Tag Instance: ![](http://i.imgur.com/PDsw7jZ.png)

Click Next: Configure Security Group: ![](http://i.imgur.com/gF09zDE.png)

Select existing security group launch-wizard-1: ![](http://i.imgur.com/GjaVkBM.png)

Click "Review and Launch", and then click "Launch" on the next page. At this point, you'll be prompted to select or create a key pair in order to have ssh access to the new server.

Go back to EC2, then click on "Instances" to see all the running instances.

![List of running instances](http://i.imgur.com/PEG3MLF.png)

Give the new instance a descriptive name. ![Assigning instance name](http://i.imgur.com/UJlQeDS.png)

Right click on the instance and select "Connect". ![Connect to new instance](http://i.imgur.com/03H0JaU.png)

Copy the ssh command on the dialog box that appears. ![ssh command](http://i.imgur.com/iJH55WP.png)

Combine that command with the [provision command from the README](https://github.com/cubing/worldcubeassociation.org#provision-new-vm). Don't forget the -A, it's important (you need to have ssh keys set up to access the current production server). For example:

```
time ssh -A -i "/home/jeremy/.ssh/jfly-kaladin-arch.pem" ubuntu@ec2-54-200-128-252.us-west-2.compute.amazonaws.com 'sudo wget https://raw.githubusercontent.com/cubing/worldcubeassociation.org/master/scripts/wca-bootstrap.sh -O /tmp/wca-bootstrap.sh && sudo -E bash /tmp/wca-bootstrap.sh production'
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