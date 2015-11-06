## Our software

- [New Rails codebase](https://github.com/cubing/worldcubeassociation.org/tree/master/WcaOnRails)
  - User account system (with OAuth!)
  - Homepage with posts.
  - Basic [API](https://www.worldcubeassociation.org/api/) for TNoodle and CCM.
- [`/results/`](https://www.worldcubeassociation.org/results/) - [Legacy PHP codebase](https://github.com/cubing/worldcubeassociation.org/tree/master/webroot/results)
  - [`/results/admin/`](https://www.worldcubeassociation.org/results/admin/) - Results administration panels. Access is enforced by Nginx through our [Rails api](https://github.com/cubing/worldcubeassociation.org/blob/7ad2cc53a14e0da10a39f215aabecc98c5bcd85a/chef/site-cookbooks/wca/templates/worldcubeassociation.org.conf.erb#L53).
    - [`/results/admin/phpMyAdmin`](https://www.worldcubeassociation.org/results/admin/phpMyAdmin/)
  - [`/results/`](https://www.worldcubeassociation.org/results/)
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

We use the excellent Tarsnap for backups. See [Chef recipe](https://github.com/cubing/worldcubeassociation.org/blob/master/chef/site-cookbooks/wca/recipes/backup.rb)

## Payments

- See [worldcubeassociation.org secrets](https://docs.google.com/document/d/1x2on0licYZPI2WoYFSgFi0pb59gA1YToh1PFcOLb4lY)