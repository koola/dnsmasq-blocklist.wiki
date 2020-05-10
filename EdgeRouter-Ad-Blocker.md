Ubiquiti EdgeRouter can block ads for your local network using the dnsmasq blocklist.

## Installation
### Copy the script
SSH into the router, switch to root user using `sudo -i` and then download the dnsmasq-blocklist script:

```shell
curl -o /config/user-data/dnsmasq-blocklist.sh \
  https://raw.githubusercontent.com/wiki/koola/dnsmasq-blocklist/scripts/dnsmasq-blocklist.sh
```

Verify that the file you downloaded contains:

```shell
#!/bin/sh

BLOCKLIST_URL=https://raw.githubusercontent.com/koola/dnsmasq-blocklist/master/dnsmasq-blocklist.txt
BLOCKLIST_PATH=/etc/dnsmasq.d/dnsmasq-blocklist.conf

# Download the checksum on the remote release
CHECKSUM=$(curl -sk "$BLOCKLIST_URL.checksum")

# Compare the remote checksum to the existing local file
echo "${CHECKSUM}  $BLOCKLIST_PATH" | sha1sum -c -

if [[ $? != 0 ]] ; then
  curl -sko $BLOCKLIST_PATH "$BLOCKLIST_URL" && /etc/init.d/dnsmasq restart
fi
```

## Configuration
### Persistence
Please note, everything you touch on the filesystem directly, will be lost after an OS update or a config restore.
To ensure the changes are persistent, update the EdgeRouter config per the following steps:

1. SSH into the EdgeRouter
1. Enter the config mode by executing `configure`
1. Add the commands described below
1. Commit and save them by executing `commit`, followed by `save` and `exit`

This ensures that dnsmasq and cron settings persist, even after an OS update or config restore.

### Task scheduler configuration
To keep the blocklist up-to-date, you should add a cronjob which runs the script every day at 00:30:

```shell
set system task-scheduler task update-blocklist crontab-spec "30 0 * * *"
set system task-scheduler task update-blocklist executable path /config/user-data/dnsmasq-blocklist.sh 
```