this isn't interesting in terms of WSL, but I'm always setting this stuff up, so I'm including it for reference.

## Guide for configuring Password SSH

    1. Edit /etc/ssh/sshd_config and change the listening port. For this demo I used port 222.

    1. Change UsePrivilegeSeparation to 'no' (because the implementation of the Windows subsystem for Linux doesn't provide chroot)

    1. Change PasswordAuthentication to 'yes'

    1. Add a firewall rule on the Windows side for SSH to your new listening port

    1. sudo ssh-keygen -A

    1. Restart the ssh service: sudo service ssh restart (Ignore the message: "initctl: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused")

    1. Test ssh connection locally with verbose mode enabled (verbose mode optional): ssh localhost -p "your-port-here" -v

    1. Test from another system. (All should be working)

## Guide for configuring Password-less SSH

    Edit /etc/ssh/sshd_config and change the listening port. For this demo I used 222

    Change the UsePrivilegeSeparation to 'no' (because the implementation of the Windows subsystem for Linux doesn't provide chroot)

    Add a firewall rule on the Windows side for ssh to your new listening port

    sudo ssh-keygen -A

    Restart the ssh service: sudo service ssh restart (Ignore the message: "initctl: Unable to connect to Upstart: Failed to connect to socket /com/ubuntu/upstart: Connection refused")

## Do this from client machine (system tunneling to Bash on Ubuntu on Windows)

    cd ~/.ssh

    ssh-keygen -t rsa [Pause to complete step 1 on server side]

    scp -P "port-goes-here" ~/.ssh/id_rsa.pub username@server-ip-address:~/.ssh

Tip – If you have trouble copying the .pub file to your server, you might want to temporarily enable PasswordAuth on the server (using the above instructions) to complete the scp transfer and then disable PasswordAuth promptly after. [Proceed to complete steps 2 – 5 on server side]
## Do this from server machine (system running Bash on Ubuntu on Windows)

    mkdir -p ~/.ssh/ [Pause to complete step 3 on client side]

    cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys

    chmod 700 .ssh

    chmod 600 .ssh/authorized_keys

    rm .ssh/id_rsa.pub

To connect to your system running Bash on Ubuntu on Windows (server) from your client, run the following: ssh username@server-ip-address -p "your-port-here"