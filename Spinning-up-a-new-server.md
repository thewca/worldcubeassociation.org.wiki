[`scripts/servers.sh`](https://github.com/thewca/worldcubeassociation.org/blob/master/scripts/servers.sh) is a script that uses the AWS CLI to create new production servers.

Before using `servers.sh`, you need to install and configure the AWS CLI. Instructions for this are on [this Google doc](https://docs.google.com/document/d/1WYYUg5RukgCSA7Mt6xfQ1ZCpYzax8ksekcp8PMMBSOg/edit#heading=h.wghugr3560m4).

There are 3 main subcommands for `servers.sh`:

- `new` - Create a new production instance **that is not yet live**. You should also pass an instance type and a keypair (eg. `./scripts/servers.sh new weak some-key-pair` or `./scripts/servers.sh new --staging weak some-key-pair`)
- `passthetorch` - Switchover from the current production instance to the new one created by `new`.
- `reap-servers` - Kill the old production server that is no longer being used after `passthetorch`.

**NOTE**: All the above commands take an optional `--staging` argument if you want to spin up a new staging server.

Right now, we use elastic IP address to ensure that our new server has the same IP address as the old one. If we ever change that IP, we will need to [change the IP restriction](https://github.com/thewca/worldcubeassociation.org/wiki/Spinning-up-a-new-server#changing-our-google-api-key) of our Google API key!

# Note

I intentionally wrote `passthetorch` and `reap-servers` in a way that requires user input. I am open to removing the user input and combining all 3 steps. My thinking was that we should use this `servers.sh` script for a while and learn what sort of issues arise before we fully automate everything.

## new

Create a new server named `temp-new-server-via-cli` and install all our software and dependencies.
```
$ time scripts/servers.sh new jfly-kaladin-arch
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

**If you want to test this new server out before making it live, check out the `hostfile` subcommand.**

## passthetorch

The `passthetorch` subcommand changes our elastic ip address to point at the new server and updates server descriptions. It does some smoke tests of the new server, and if everything looks good it will change the server IPs and descriptions so the new production server is called `www.worldcubeassociation.org`, and the old production server is called `DELETEME_old_www.worldcubeassociation.org`.

```bash
$ scripts/servers.sh passthetorch
Found instance 'www.worldcubeassociation.org' with id i-049d6e2238fbfa3c7!
Found instance 'temp-new-server-via-cli' with id i-0ca8076c4f8111809!
Warning: Permanently added 'worldcubeassociation.org,34.208.140.116' (ECDSA) to the list of known hosts.
Testing out new server at ec2-54-201-138-111.us-west-2.compute.amazonaws.com
The new server at ec2-54-201-138-111.us-west-2.compute.amazonaws.com appears to be working.
We're almost ready to assign it the elastic ip address 34.208.140.116
              0   0%    0.00kB/s    0:00:00 (xfr#0, to-chk=0/46333)
{
    "AssociationId": "eipassoc-01d00b3e"
}

The new server with id i-0ca8076c4f8111809 is now live with the elastic ip 34.208.140.116!
Renamed server i-049d6e2238fbfa3c7 to DELETEME_old_www.worldcubeassociation.org.
Renamed server i-0ca8076c4f8111809 to www.worldcubeassociation.org.
Don't forget to terminate the old server named DELETEME_old_www.worldcubeassociation.org!
You can do this by running 'scripts/servers.sh reap-servers'.
fatboyxpc ➜  worldcubeassociation.org git:(dont-clobber-authorized-keys)
```

## reap-servers

After the new server goes live, you still need to kill the old server (now named `DELETEME_old_www.worldcubeassociation.org`). This command prompts the user before actually doing anything destructive:

```
$ scripts/servers.sh reap-servers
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

## Changing our Google API KEY

You should go to the [developer console](https://console.developers.google.com/apis/credentials?project=wca-website&pli=1) (login with the wca.software google account which is in our credentials document), select the "WCA production key", and add the new server's IP (you should also remove the old server's IP).