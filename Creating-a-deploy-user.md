A goal for Spot is to have a thorough Capistrano integration allowing us to run tasks and deploy from outside the staging/production environments. In doing this, we'll set up a deploy user, so that the code on the server isn't owned by a human user. 

These are my notes after fiddling with this for a half-hour.

create the user account
=======================

```
sudo useradd -m --system -G deployers deploy
```

### notes

- `-m` creates the user's home directory
- `--system` creates the user as a system user (without a password)
- `-G deployers` adds the user to the group `deployers`

create the user's .ssh folder
=============================

These instructions are being done supposing you've run `sudo su deploy` and are acting as the deploy user. See notes below for another way.

```
mkdir /home/deploy/.ssh
vim ~/.ssh/authorized_keys
```

At this point, paste the contents of the id_rsa.pub key + save.

```
chmod -R 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

### notes

An alternate way to do this is to run all of the above commands as your own user (prefixed with `sudo`) and, instead of pasting the contents of id_rsa.pub, running `sudo cp ~/.ssh/authorized_keys /home/deploy/authorized_keys`. This ensures that your authorized_key matches that of the deploy user, but might not be a great idea if you have more than one entry in the file.

attempt to ssh as deploy user
=============================

exit the vm and try running:

```
ssh deploy@<server>
```

It should successfully log you into the server as the deploy user.
