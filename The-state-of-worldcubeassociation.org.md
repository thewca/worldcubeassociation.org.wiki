## Our software

- [New Rails codebase](https://github.com/cubing/worldcubeassociation.org/tree/master/WcaOnRails)
  - User account system (with OAuth!)
  - Homepage with posts.
  - Basic [API](https://www.worldcubeassociation.org/api/) for TNoodle.
- [`/results/`](https://www.worldcubeassociation.org/results) - [Legacy PHP codebase](https://github.com/cubing/wca-website-php) which hosts the [results administration panels](https://www.worldcubeassociation.org/results/admin/). Access is enforced by Nginx through our [Rails api](https://github.com/cubing/worldcubeassociation.org/blob/7ad2cc53a14e0da10a39f215aabecc98c5bcd85a/chef/site-cookbooks/wca/templates/worldcubeassociation.org.conf.erb#L53).
  - [`/results/admin`](https://www.worldcubeassociation.org/admin)
    - [`/results/admin/phpMyAdmin`](https://www.worldcubeassociation.org/results/admin/phpMyAdmin/)
  - [`/results`](https://www.worldcubeassociation.org/results)
  - [`/results/events.php`](https://www.worldcubeassociation.org/results/events.php) ("Rankings")
  - [`/results/regions.php`](https://www.worldcubeassociation.org/results/regions.php) ("Records")
  - [`/results/competitions.php`](https://www.worldcubeassociation.org/results/competitions.php)
  - [`/results/persons.php`](https://www.worldcubeassociation.org/results/persons.php)
    - [`/results/person_set.php`](https://www.worldcubeassociation.org/results/person_set.php) (Image Submission)
  - [`/results/media.php`](https://www.worldcubeassociation.org/results/media.php)
    - [`/results/media_insertion.php`](https://www.worldcubeassociation.org/results/media_insertion.php)
  - [`/results/statistics.php`](https://www.worldcubeassociation.org/results/statistics.php)
  - [`/results/misc.php`](https://www.worldcubeassociation.org/results/misc.php)
    - Various long-form statistics.
    - [`/results/misc/export.html`](https://www.worldcubeassociation.org/results/misc/export.html)
- [`/forum`](https://www.worldcubeassociation.org/forum) - [phpBB forum](https://www.worldcubeassociation.org/forum/)
  - Access determined and primarily maintained by Gael.
- [`/regulations`](https://www.worldcubeassociation.org/regulations) - [Regulations](https://www.worldcubeassociation.org/regulations/), [build script](https://github.com/cubing/wca-documents-extra) and [content](https://github.com/cubing/wca-documents) ([translations](https://github.com/cubing/wca-documents-translations)) are maintained separately.
  - [`/regulations`](https://www.worldcubeassociation.org/regulations)
  - [`/regulations/wca-regulations-and-guidelines.pdf`](https://www.worldcubeassociation.org/regulations/wca-regulations-and-guidelines.pdf) (PDF)
  - [`/regulations/guidelines.html`](https://www.worldcubeassociation.org/regulations/guidelines.html)
  - [`/regulations/scrambles/`](https://www.worldcubeassociation.org/regulations/scrambles/)
  - [`/regulations/history/`](https://www.worldcubeassociation.org/regulations/history/)
    - Old Regulations
    - Old changelogs
  - [`/regulations/translations/`](https://www.worldcubeassociation.org/regulations/translations/)
    - Translations within subdirectories (contains Regulations, Guidelines, PDF, and CSS+logo)

## Backups

- Lucas backs up to his personal computer every week or so (which is then saved to additional backups on his external hard drive and the cloud). Includes database dumps.

Code:

    BACKUP_MAIN_DIR="${HOME}/Backups/rsync/"
    MYSQL_BACKUP_PASSWORD=$(security find-generic-password -ga backup_wca 2>&1 >/dev/null | ruby -e 'print $1 if STDIN.gets =~ /^password: "(.*)"$/') # OSX Keychain
    ssh cubing@james-smith.dreamhost.com "mysqldump -u backup_wca -h mysql.worldcubeassociation.org -p$MYSQL_BACKUP_PASSWORD -P 3306 cubing_results | gzip -c" > "${BACKUP_MAIN_DIR}/db/wca/cubing_results.gz"
    ssh cubing@james-smith.dreamhost.com "mysqldump -u backup_wca -h mysql.worldcubeassociation.org -p$MYSQL_BACKUP_PASSWORD -P 3306 cubing_cms | gzip -c" > "${BACKUP_MAIN_DIR}/db/wca/cubing_cms.gz"
    ssh cubing@james-smith.dreamhost.com "mysqldump -u backup_wca -h mysql.worldcubeassociation.org -p$MYSQL_BACKUP_PASSWORD -P 3306 cubing_phpbb | gzip -c" > "${BACKUP_MAIN_DIR}/db/wca/cubing_phpbb.gz"
- Dreamhost also does something with files. Maybe. Don't rely on it. Daily MySQL backups are available from the past week.

## Payments

- See [worldcubeassociation.org secrets](https://docs.google.com/document/d/1x2on0licYZPI2WoYFSgFi0pb59gA1YToh1PFcOLb4lY)