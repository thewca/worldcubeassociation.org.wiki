## Our software

- [New Rails codebase](https://github.com/cubing/worldcubeassociation.org/tree/master/WcaOnRails)
  - User account system (with OAuth!)
  - Homepage with posts.
  - Basic [API](https://www.worldcubeassociation.org/api/) for TNoodle.
- [Legacy PHP codebase](https://github.com/cubing/wca-website-php) which hosts the [results administration panels](https://www.worldcubeassociation.org/results/admin/). Access is enforced by Nginx through our [Rails api].(https://github.com/cubing/worldcubeassociation.org/blob/7ad2cc53a14e0da10a39f215aabecc98c5bcd85a/chef/site-cookbooks/wca/templates/worldcubeassociation.org.conf.erb#L53)
  - [phpMyAdmin](https://www.worldcubeassociation.org/results/admin/phpMyAdmin/).
- [phpBB forum](https://www.worldcubeassociation.org/forum/)
  - Access determined and primarily maintained by Gael.
- [Regulations](https://www.worldcubeassociation.org/regulations/), [build script](https://github.com/cubing/wca-documents-extra) and [content](https://github.com/cubing/wca-documents) ([translations](https://github.com/cubing/wca-documents-translations)) are maintained separately.


Most of these have their own accounts.  We will remove some of these, and implement a single sign on for the remaining ones.

Additional services used:
 - [Google Analytics](https://www.google.com/analytics/web/?hl=en#report/visitors-overview/a41256017w70656346p72848245/)
 - [Webmaster tools](https://www.google.com/webmasters/tools/dashboard?hl=en&pli=1&siteUrl=http%3A%2F%2Fwww.worldcubeassociation.org%2F)


## Dreamhost Panel Configuration

- [Hosting](https://panel.dreamhost.com/index.cgi?tree=domain.manage&) (inc. HTTPS)
- [Mailing Lists](https://panel.dreamhost.com/index.cgi?tree=mail.addresses&)
- [MySQL Databases](https://panel.dreamhost.com/index.cgi?tree=goodies.mysql&)

### Accounts configured in Dreamhost

- ssh access (ssh worldcubeassociation.org; cd /home/cubing/)
  - [People with accounts](https://panel.dreamhost.com/index.cgi?tree=users.users&)
- Dreamhost panel accounts
  - [People with permissions] (https://panel.dreamhost.com/index.cgi?tree=users.access&)
- MySQL accounts
  - [People with access](https://panel.dreamhost.com/index.cgi?tree=goodies.mysql&)

## Backups

- Lucas backs up to his personal computer every week or so (which is then saved to additional backups on his external hard drive and the cloud). Includes database dumps.

Code:

    BACKUP_MAIN_DIR="${HOME}/Backups/rsync/"
    MYSQL_BACKUP_PASSWORD=$(security find-generic-password -ga backup_wca 2>&1 >/dev/null | ruby -e 'print $1 if STDIN.gets =~ /^password: "(.*)"$/') # OSX Keychain
    ssh cubing@james-smith.dreamhost.com "mysqldump -u backup_wca -h mysql.worldcubeassociation.org -p$MYSQL_BACKUP_PASSWORD -P 3306 cubing_results | gzip -c" > "${BACKUP_MAIN_DIR}/db/wca/cubing_results.gz"
    ssh cubing@james-smith.dreamhost.com "mysqldump -u backup_wca -h mysql.worldcubeassociation.org -p$MYSQL_BACKUP_PASSWORD -P 3306 cubing_cms | gzip -c" > "${BACKUP_MAIN_DIR}/db/wca/cubing_cms.gz"
    ssh cubing@james-smith.dreamhost.com "mysqldump -u backup_wca -h mysql.worldcubeassociation.org -p$MYSQL_BACKUP_PASSWORD -P 3306 cubing_phpbb | gzip -c" > "${BACKUP_MAIN_DIR}/db/wca/cubing_phpbb.gz"
- Dreamhost also does something with files. Maybe. Don't rely on it. Daily MySQL backups are available from the past week.

## Cron jobs

- https://panel.dreamhost.com/index.cgi?tree=goodies.cron Right now, I see 4 cron jobs:
  1. "Drupal cron"
  2. "Update Missing Averages"
  4. "Update Evolution of Records"
  5. "cronned results scripts"

These can and will all go away.

## Payments

- DNS and hosting are both done by Dreamhost. See relevant [panel page](https://panel.dreamhost.com/index.cgi?tree=domain.manage&).
- HTTPS certificate: Lucas buys and uploads to Dreamhost.

## Misc

- Redirects https://panel.dreamhost.com/index.cgi?tree=domain.mapsubdir