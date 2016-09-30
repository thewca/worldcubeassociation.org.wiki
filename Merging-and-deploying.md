(This document only applies to software team members)

# Policy for merging code

Everyone (even the software team leader =)) must send in a PR for every change they make. If the PR addresses a critical issue, then you can merge it up immediately, but otherwise, you should wait for someone to comment with a LGTM (or they "approve" the changes through GitHub's new review system) before merging up your own PR. The only time you should merge up someone else's PR is if it's a PR from someone who is not a member of the WCA Software Team.

Don't merge up your code until you're ready to deploy it.

# How to merge and deploy a PR

1. You can click the green merge button, but if you'd rather keep the commit history clean, you can also push via the command line and do a FF if you want.
2. Merge your code to the production branch. `git fetch upstream && git push upstream upstream/master:production`.
3. Deploy your code to the production server: `ssh -A cubing@worldcubeassociation.org worldcubeassociation.org/scripts/deploy.sh pull_latest rebuild_regs rebuild_rails`.
  - Note: This command needs to be run twice in the event `deploy.sh` changes. See https://github.com/thewca/worldcubeassociation.org/issues/651.
4. Run any migrations if necessary.
  - To check if there are any pending migrations: `~/worldcubeassociation.org/WcaOnRails @production> RAILS_ENV=production bin/rake db:migrate:status`
  - To run all pending migrations: `~/worldcubeassociation.org/WcaOnRails @production> RAILS_ENV=production bin/rake db:migrate`
  - Restart the application after migrations: `~/worldcubeassociation.org @production> ./script/deploy.sh restart_app`
5. Run chef if necessary. TODO - explain how (it should be `chef-solo -o 'role[wca]' -l debug -L /tmp/chef-debug.log`. The -l and -L options are for debugging, it might be nice to have a log of what happened in case it didn't do what we expected.)
6. Depending on the nature of this change, send an email to the relevant parties. Always cc software@ when emailing other teams.