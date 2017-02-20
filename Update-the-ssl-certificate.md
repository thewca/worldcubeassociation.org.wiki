## Production

* Choose between changing the private key or not
 * If you want to generate a new one, use `openssl genrsa -out /path/to/new/private.key 4096`
* Generate a Certificate Signing Request (CSR) : `openssl req -new -sha256 -key /path/to/private.key -out /path/to/new.csr`
* Register on your favorite SSL cert provider (I have chosen WoSign)
* Ask for a new cert : 
 * Validate you own the domain (I have chosen to validate that by email : they sent an email to admin@worldcubeassociation.org)
 * Use the generated CSR to get the new cert
* Download the new cert directly to the server (using wget) or make sure nobody could access it if it's download to your own computer (encrypted drives...)
* Make sure you have the correct chain : the "bundle" or "chained" file must start with *our* cert, then the one ours is signed by (called intermediate or something), then the root certificate. Sometimes there are more than 3, follow your certificate provider instructions
* Create a folder called "X-until-date-Provider" into the /home/cubing/worldcubeassociation.org/secrets/old-stuff folder and move the old cert (and private key if you generated a new one) there
* Make sure the new cert is in secrets/ and is called "www.worldcubeassociation.org.chained.crt"
* (Make sure the new key is in secrets/ and is called "www.worldcubeassociation.org.key"
* Reload nginx : `service nginx reload` and be carefull of error messages ;)
* Go to https://www.worldcubeassociation.org and check that the new cert is working!

One day we'll use letsencrypt and all that sh*t will be done automagically.

## Staging

### One time setup of acme.sh
```
~ @staging> curl https://get.acme.sh | sh
```

Changes required to /etc/nginx/conf.d/worldcubeassociation.org:
```
...
  # Deny access to dotfiles and dotfolders.
  location ~ /\. {
    deny all;
  }

  # Override above rule for HTTPS certificate renewal.
  location ^~ /.well-known/ {
    allow all;
  }
...
```

### Running acme.sh
```
~ @staging> acme.sh --issue -d staging.worldcubeassociation.org -w /home/cubing/worldcubeassociation.org/WcaOnRails/public
...
[Mon Feb 20 18:22:34 UTC 2017] Your cert is in  /home/cubing/.acme.sh/staging.worldcubeassociation.org/staging.worldcubeassociation.org.cer 
[Mon Feb 20 18:22:34 UTC 2017] Your cert key is in  /home/cubing/.acme.sh/staging.worldcubeassociation.org/staging.worldcubeassociation.org.key 
[Mon Feb 20 18:22:34 UTC 2017] The intermediate CA cert is in  /home/cubing/.acme.sh/staging.worldcubeassociation.org/ca.cer 
[Mon Feb 20 18:22:34 UTC 2017] And the full chain certs is there:  /home/cubing/.acme.sh/staging.worldcubeassociation.org/fullchain.cer


~/worldcubeassociation.org/secrets @staging> mv staging.worldcubeassociation.org.key staging.worldcubeassociation.org.key.expired
~/worldcubeassociation.org/secrets @staging> mv staging.worldcubeassociation.org.chained.crt staging.worldcubeassociation.org.chained.crt.expired
~/worldcubeassociation.org/secrets @staging> ln -s /home/cubing/.acme.sh/staging.worldcubeassociation.org/fullchain.cer staging.worldcubeassociation.org.chained.crt
~/worldcubeassociation.org/secrets @staging> ln -s /home/cubing/.acme.sh/staging.worldcubeassociation.org/staging.worldcubeassociation.org.key staging.worldcubeassociation.org.key
~/worldcubeassociation.org/secrets @staging> sudo nginx -s reload

```

TODO: chef-ify allowing the `.well-known` directory.
TODO: figure out how to get acme.sh to write into our secrets directory.