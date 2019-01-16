Check relevant error logs:

```
~ @production> tail -f /var/log/nginx/error.log
```

You might get lucky and see an obvious error such as this:

```
2019/01/16 16:40:08 [error] 19491#0: *28988138 connect() to unix:/var/run/php5-fpm.cubing.sock failed (11: Resource temporarily unavailable)
```

To which we can simply restart php5-fpm:

```
~ @production> sudo service php5-fpm restart
php5-fpm stop/waiting
php5-fpm start/running, process 10458
~ @production> 
```