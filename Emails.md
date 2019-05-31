## TODO - update in light of GSuite changes

We use Google GSuite Groups for our mailing lists. This is way better than free Google Groups, because it gives us an API to automate group membership. It also saves us some hassle setting up redirects. Steps involved in creating a group:

1. Create the group on the GSuite admin panel. See how to [Create a group](https://docs.google.com/document/d/1tFuNMyUcOwsYiGxN8OLG2w41AsLGZpKN-_5GcRGCr2g/edit)
2. Allow non members to post. Disable the spam folder (it's a hassle to moderate this, and we think that people's personal spam filtering is good enough that we don't need a second layer of spam filtering).
3. Update [SyncMailingListsJob](https://github.com/thewca/worldcubeassociation.org/blob/master/WcaOnRails/app/jobs/sync_mailing_lists_job.rb) if you want membership of the group to be automated.

### Steps to creating a new, automated 

### Misc documentation

- Relevant code: [SyncMailingListsJob]
- [Legacy, pre GSuite doc](https://docs.google.com/document/d/17w9Pzfk1kz1vM8dDFHe7XKFRmAdWKlAyxgEV8K6MrSU/)
- [WCA Suite Rollout Plan](https://docs.google.com/document/d/1dx9DsVwD1RUBmT3dmNahARYRKTCiN0Nq9jGRBJsoyHs/edit?ts=5bf0785b#)
- [Automating GSuite group membership](https://docs.google.com/spreadsheets/d/1I2l_ht2NhcXurG9wezludKNb6ZFjpuWS4jrF_h8DaIw/edit?disco=AAAACUXPzDE&ts=5bef0e17#gid=0)

[SyncMailingListsJob]: https://github.com/thewca/worldcubeassociation.org/blob/master/WcaOnRails/app/jobs/sync_mailing_lists_job.rb