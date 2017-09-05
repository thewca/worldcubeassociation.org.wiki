[`scripts/servers.sh`](https://github.com/thewca/worldcubeassociation.org/blob/master/scripts/servers.sh) is a script that uses the AWS CLI to create new production servers.

Before using `servers.sh`, you need to install and configure the AWS CLI. Instructions for this are on [this Google doc](https://docs.google.com/document/d/1cq-4R0ERnK-dGNlkoG8gwKKjr5WecuXSppbSHQ0FI9s/edit#heading=h.qsrd2h8spn50).

There are 3 main subcommands for `servers.sh`:

- `new` - Create a new production instance **that is not yet live**.
- `passthetorch` - Switchover from the current production instance to the new one created by `new`.
- `reap-servers` - Kill the old production server that is no longer being used after `passthetorch`.

# Note

I intentionally wrote `passthetorch` and `reap-servers` in a way that requires user input. I am open to removing the user input and combining all 3 steps. My thinking was that we should use this `servers.sh` script for a while and learn what sort of issues arise before we fully automate everything.

## new

Create a new server named `temp-new-server-via-cli` and install all our software and dependencies.
```
~/gitting/worldcubeassociation.org @kaladin> time scripts/servers.sh new jfly-kaladin-arch
Allocated new server with instance id: i-0a8478c4ce19aa5e8 and named it temp-new-server-via-cli.
Its public dns name is ec2-34-212-181-254.us-west-2.compute.amazonaws.com.
Waiting for temp-new-server-via-cli to finish initializing... done!
Warning: Permanently added 'ec2-34-212-181-254.us-west-2.compute.amazonaws.com,34.212.181.254' (ECDSA) to the list of known hosts.
Warning: Permanently added 'worldcubeassociation.org,34.208.140.116' (ECDSA) to the list of known hosts.
For debugging purposes, you can ssh to the server via 'ssh -i /home/jeremy/.ssh/jfly-kaladin-arch.pem -o StrictHostKeyChecking=no -A ubuntu@ec2-34-212-181-254.us-west-2.compute.amazonaws.com'
Bootstrapping the newly created server...
--2017-08-31 20:22:04--  https://raw.githubusercontent.com/thewca/worldcubeassociation.org/master/scripts/wca-bootstrap.sh
...
[2017-08-31T20:55:47+00:00] INFO: Chef Run complete in 1420.6019635 seconds
[2017-08-31T20:55:47+00:00] INFO: Skipping removal of unused files from the cache
[2017-08-31T20:55:47+00:00] INFO: Running report handlers
[2017-08-31T20:55:47+00:00] INFO: Report handlers complete
# Host ec2-34-212-181-254.us-west-2.compute.amazonaws.com found: line 122
/home/jeremy/.ssh/known_hosts updated.
Original contents retained as /home/jeremy/.ssh/known_hosts.old

Successfully spun up new server at ec2-34-212-181-254.us-west-2.compute.amazonaws.com
Run 'scripts/servers.sh passthetorch' to test out the new server and possibly switchover to it.

real	38m17.946s
user	0m3.449s
sys	0m1.790s
```

**As you can see above, creating a new server and bootstrapping it takes just under 40 minutes.**

## passthetorch

The `passthetorch` subcommand changes our elastic ip address to point at the new server and updates server descriptions. Currently, this command is interactive: it does some smoke tests of the new server, and if everything looks good, it updates your `/etc/hosts` file and tells you to poke around a bit. Once you've confirmed that things look good, you must type "HOLD ONTO YOUR BUTTS" and press enter. After that, it will change the server descriptions so the new production server is called `www.worldcubeassociation.org`, and the old production server is called `DELETEME_old_www.worldcubeassociation.org`.

```bash
~/gitting/worldcubeassociation.org @kaladin> scripts/servers.sh passthetorch
Found instance 'www.worldcubeassociation.org' with id i-05bad8e5a0609e6ba!
Found instance 'temp-new-server-via-cli' with id i-0a8478c4ce19aa5e8!
Testing out new server at ec2-34-212-181-254.us-west-2.compute.amazonaws.com
The new server at ec2-34-212-181-254.us-west-2.compute.amazonaws.com appears to be working.
We're almost ready to assign it the elastic ip address 34.208.140.116
Found instance 'temp-new-server-via-cli' with id i-0a8478c4ce19aa5e8 at ec2-34-212-181-254.us-west-2.compute.amazonaws.com (34.212.181.254)!
Backed up /etc/hosts to /etc/hosts.old and added entry for worldcubeassociation.org.
NOTE: This server is not live yet! I just added an entry to your hostsfile (www.worldcubeassociation.org should now resolve to 34.212.181.254) so you can test it out manually before we switchover the elastic ip address.
Try visiting https://www.worldcubeassociation.org/server-status in your web browser. At the bottom, you should see ip address 172.31.5.225.
If you do not, then our attempt to edit /etc/hosts probably failed and you're still communicating with the current production server.
If everything looks good, then run 'scripts/servers.sh passthetorch' to switchover to the new server.
Please type "HOLD ONTO YOUR BUTTS" and press enter before proceeding.
> HOLD ONTO YOUR BUTTS
Backed up /etc/hosts to /etc/hosts.old and removed entry for worldcubeassociation.org.
{
    "AssociationId": "eipassoc-ad1c7f91"
}

The new server with id i-0a8478c4ce19aa5e8 is now live with the elastic ip 34.208.140.116!
Renamed server i-05bad8e5a0609e6ba to DELETEME_old_www.worldcubeassociation.org.
Renamed server i-0a8478c4ce19aa5e8 to www.worldcubeassociation.org.
Don't forget to terminate the old server named DELETEME_old_www.worldcubeassociation.org!
You can do this by running 'scripts/servers.sh reap-servers'.
```

## reap-servers

After the new server goes live, you still need to kill the old server (now named `DELETEME_old_www.worldcubeassociation.org`). This command prompts the user before actually doing anything destructive:

```
~/gitting/worldcubeassociation.org @kaladin> scripts/servers.sh reap-servers
Found instance 'DELETEME_old_www.worldcubeassociation.org' with id i-05bad8e5a0609e6ba!
I am going to terminate DELETEME_old_www.worldcubeassociation.org
Please type "HOLD ONTO YOUR BUTTS" and press enter before proceeding.
> HOLD ONTO YOUR BUTTS
{
    "TerminatingInstances": [
        {
            "InstanceId": "i-05bad8e5a0609e6ba",
            "CurrentState": {
                "Code": 32,
                "Name": "shutting-down"
            },
            "PreviousState": {
                "Code": 16,
                "Name": "running"
            }
        }
    ]
}

Successfully terminated DELETEME_old_www.worldcubeassociation.org
```
