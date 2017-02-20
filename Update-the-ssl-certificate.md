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

```
~ @staging> letsencrypt/letsencrypt-auto 
Updating letsencrypt and virtual environment dependencies...
...
```