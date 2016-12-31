Log in to Amazon AWS using the link and credentials from the secrets doc.

Click on EC2: ![](http://i.imgur.com/mMsJdEW.png)

Click Launch Instance: ![](http://i.imgur.com/aRJE5VN.png)

Select Ubuntu 14.04: ![](http://i.imgur.com/lLkM8og.png)

Select t2.medium and click Next: Configure Instance Details ![](http://i.imgur.com/qqRV8tY.png)

OLD m3.medium: ![](http://i.imgur.com/wN6vIBd.png)

Click Next: Add Storage: ![](http://i.imgur.com/x7FwV78.png)

Change size to 32 GiB and click Next: Tag Instance: ![](http://i.imgur.com/PDsw7jZ.png)

Click Next: Configure Security Group: ![](http://i.imgur.com/gF09zDE.png)

Select existing security group launch-wizard-1: ![](http://i.imgur.com/GjaVkBM.png)

Click "Review and Launch", and then click "Launch" on the next page. At this point, you'll be prompted to select or create a key pair in order to have ssh access to the new server. It is recommended that you create your own key.

Go back to EC2, then click on "Instances" to see all the running instances.

![List of running instances](http://i.imgur.com/PEG3MLF.png)

Give the new instance a descriptive name. ![Assigning instance name](http://i.imgur.com/UJlQeDS.png)

Right click on the instance and select "Connect". ![Connect to new instance](http://i.imgur.com/03H0JaU.png)

Copy the ssh command on the dialog box that appears. ![ssh command](http://i.imgur.com/iJH55WP.png)

**NOTE: Due to [bug #1066](https://github.com/thewca/worldcubeassociation.org/issues/1066), you should run a database dump on the current production server *before* spinning up a new server.**

Suffix that command with `-A 'sudo wget https://raw.githubusercontent.com/thewca/worldcubeassociation.org/master/scripts/wca-bootstrap.sh -O /tmp/wca-bootstrap.sh && sudo -E bash /tmp/wca-bootstrap.sh production'`. Don't forget the -A, it's important (you need to have ssh keys set up to access the current production server)! For example:

```
time ssh -i "/home/jeremy/.ssh/jfly-kaladin-arch.pem" ubuntu@ec2-54-200-128-252.us-west-2.compute.amazonaws.com -A 'sudo wget https://raw.githubusercontent.com/thewca/worldcubeassociation.org/master/scripts/wca-bootstrap.sh -O /tmp/wca-bootstrap.sh && sudo -E bash /tmp/wca-bootstrap.sh production'
```

If the rsync fails, make sure your ssh key is added to the agent by running `ssh-add -L`. If that returns nothing, do `ssh-add` to add your ssh key to the agent and then try again. 

After about 45 minutes, you should have a new server running. Proceed on to [Spinning up a new server part 2](https://github.com/thewca/worldcubeassociation.org/wiki/Spinning-up-a-new-server-part-2).

**NOTE** Due to [bug #1063](https://github.com/thewca/worldcubeassociation.org/issues/1063), you have to run `/home/cubing/worldcubeassociation.org/scripts/deploy.sh rebuild_regs && RACK_ENV=production bundle exec unicorn -D -c config/unicorn.rb` to start up unicorn.

**NOTE** Due to [bug #687](https://github.com/thewca/worldcubeassociation.org/issues/687), you have to run `/home/cubing/worldcubeassociation.org/scripts/deploy.sh rebuild_rails` once to start up the delayed_job workers.

**NOTE** Due to [bug #693](https://github.com/thewca/worldcubeassociation.org/issues/693), you have to compute auxiliary data at https://www.worldcubeassociation.org/results/admin/compute_auxiliary_data.php.
